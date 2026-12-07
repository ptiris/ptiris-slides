<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

export interface SwizzleMode {
  id: string
  label: string
  pattern: 'sw1m' | 'sw1n' | 'sw4n' | 'sw8n' | 'rect3x2' | 'snake1n'
}

const props = withDefaults(defineProps<{
  rows: number
  cols: number
  displayCols?: number
  perWave: number
  aBandMiB: number
  bBandMiB: number
  aLabel?: string
  bLabel?: string
  modes: SwizzleMode[]
  autoplay?: boolean
  intervalMs?: number
}>(), {
  aLabel: 'A',
  bLabel: 'B',
  autoplay: true,
  intervalMs: 1400,
})

const modeIdx = ref(0)
const waveIdx = ref(0)
const playing = ref(props.autoplay)
let timer: ReturnType<typeof setInterval> | null = null

const visCols = computed(() => props.displayCols ?? props.cols)
const currentMode = computed(() => props.modes[modeIdx.value] ?? props.modes[0])

interface TileVisit {
  r: number
  c: number
  dummy: boolean
}

const visitOrder = computed<TileVisit[]>(() => {
  const R = props.rows
  const C = visCols.value
  const pat = currentMode.value.pattern
  const out: TileVisit[] = []
  if (pat === 'sw1m' || pat === 'sw4n') {
    for (let c = 0; c < C; c++) {
      for (let r = 0; r < R; r++) out.push({ r, c, dummy: false })
    }
  } else if (pat === 'sw1n') {
    for (let r = 0; r < R; r++) {
      for (let c = 0; c < C; c++) out.push({ r, c, dummy: false })
    }
  } else if (pat === 'snake1n') {
    for (let r = 0; r < R; r++) {
      if (r % 2 === 0) {
        for (let c = 0; c < C; c++) out.push({ r, c, dummy: false })
      } else {
        for (let c = C - 1; c >= 0; c--) out.push({ r, c, dummy: false })
      }
    }
  } else if (pat === 'rect3x2') {
    for (let c0 = 0; c0 < C; c0 += 2) {
      const strip = Math.floor(c0 / 2)
      const rStarts = strip % 2 === 0 ? [0, 3] : [3, 0]
      for (const r0 of rStarts) {
        for (let c = c0; c < Math.min(C, c0 + 2); c++) {
          for (let r = r0; r < Math.min(R, r0 + 3); r++) out.push({ r, c, dummy: false })
        }
      }
    }
  } else if (pat === 'sw8n') {
    for (let c = 0; c < C; c++) {
      for (let r = 0; r < 8; r++) out.push({ r: r < R ? r : -1, c, dummy: r >= R })
    }
  }
  return out
})

const totalWaves = computed(() => Math.max(1, Math.ceil(visitOrder.value.length / props.perWave)))
const safeWave = computed(() => ((waveIdx.value % totalWaves.value) + totalWaves.value) % totalWaves.value)

const activeTiles = computed(() => {
  const start = safeWave.value * props.perWave
  return visitOrder.value.slice(start, start + props.perWave)
})

const doneKeySet = computed(() => {
  const start = safeWave.value * props.perWave
  const set = new Set<string>()
  for (let i = 0; i < start; i++) {
    const t = visitOrder.value[i]
    if (!t.dummy) set.add(`${t.r},${t.c}`)
  }
  return set
})

const activeOrderMap = computed(() => {
  const map = new Map<string, number>()
  let idx = 1
  for (const t of activeTiles.value) {
    if (!t.dummy) map.set(`${t.r},${t.c}`, idx++)
  }
  return map
})

const activeRows = computed(() => new Set(activeTiles.value.filter(t => !t.dummy).map(t => t.r)))
const activeCols = computed(() => new Set(activeTiles.value.filter(t => !t.dummy).map(t => t.c)))
const dummyCount = computed(() => activeTiles.value.filter(t => t.dummy).length)

const aMiB = computed(() => activeRows.value.size * props.aBandMiB)
const bMiB = computed(() => activeCols.value.size * props.bBandMiB)
const waveTotalMiB = computed(() => aMiB.value + bMiB.value)
const isOverflow = computed(() => waveTotalMiB.value > 32)
const isBThrash = computed(() =>
  currentMode.value.pattern === 'sw1n' &&
  props.bBandMiB * props.cols > 32 &&
  safeWave.value >= Math.ceil(visCols.value / props.perWave),
)

// Clean thin polyline overlay (1.8px non-scaling stroke, zero distorted circles)
const pathPoints = computed(() => {
  return activeTiles.value
    .filter(t => !t.dummy)
    .map(t => `${(((t.c + 0.5) / visCols.value) * 1000).toFixed(1)},${(((t.r + 0.5) / props.rows) * 1000).toFixed(1)}`)
    .join(' ')
})

// L2 bar percentages
const maxBarMiB = computed(() => Math.max(32, waveTotalMiB.value * 1.12))
const aPct = computed(() => (aMiB.value / maxBarMiB.value) * 100)
const bPct = computed(() => (bMiB.value / maxBarMiB.value) * 100)
const capPct = computed(() => (32 / maxBarMiB.value) * 100)

function selectMode(idx: number) {
  modeIdx.value = idx
  waveIdx.value = 0
}
function step(delta: number) {
  playing.value = false
  waveIdx.value = (safeWave.value + delta + totalWaves.value) % totalWaves.value
}
function togglePlay() {
  playing.value = !playing.value
}

watch(modeIdx, () => { waveIdx.value = 0 })

onMounted(() => {
  timer = setInterval(() => {
    if (playing.value) waveIdx.value = (waveIdx.value + 1) % totalWaves.value
  }, props.intervalMs)
})
onBeforeUnmount(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="gemm-sim">
    <!-- Top control bar -->
    <div class="gemm-sim-bar">
      <div class="gemm-sim-modes">
        <button
          v-for="(m, idx) in modes"
          :key="m.id"
          type="button"
          class="gemm-btn"
          :class="{ 'is-active': idx === modeIdx }"
          @click="selectMode(idx)"
        >
          {{ m.label }}
        </button>
      </div>
      <div class="gemm-sim-stepper">
        <button type="button" class="gemm-step-btn" @click="step(-1)">◀</button>
        <span class="gemm-wave-text">Wave {{ safeWave + 1 }}/{{ totalWaves }}</span>
        <button type="button" class="gemm-step-btn" @click="step(1)">▶</button>
        <button type="button" class="gemm-step-btn" @click="togglePlay">{{ playing ? '⏸' : '▶' }}</button>
      </div>
    </div>

    <!-- Minimal Matrix Layout -->
    <div class="gemm-board">
      <div class="gemm-corner">
        <span class="gemm-axis-tag">{{ aLabel }}</span>
      </div>

      <div class="gemm-b-area">
        <div class="gemm-axis-tag">{{ bLabel }}</div>
        <div class="gemm-b-grid" :style="{ gridTemplateColumns: `repeat(${visCols}, minmax(0, 1fr))` }">
          <div
            v-for="c in visCols"
            :key="'b-' + c"
            class="gemm-b-cell"
            :class="{
              'is-active': activeCols.has(c - 1) && !isBThrash,
              'is-alert': activeCols.has(c - 1) && isBThrash,
            }"
          />
        </div>
      </div>

      <div class="gemm-a-grid" :style="{ gridTemplateRows: `repeat(${rows}, minmax(0, 1fr))` }">
        <div
          v-for="r in rows"
          :key="'a-' + r"
          class="gemm-a-cell"
          :class="{
            'is-active': activeRows.has(r - 1) && !isOverflow,
            'is-alert': activeRows.has(r - 1) && isOverflow,
          }"
        >
          <span>A{{ r - 1 }}</span>
        </div>
      </div>

      <div class="gemm-c-wrap">
        <div
          class="gemm-c-grid"
          :style="{
            gridTemplateColumns: `repeat(${visCols}, minmax(0, 1fr))`,
            gridTemplateRows: `repeat(${rows}, minmax(0, 1fr))`,
          }"
        >
          <template v-for="r in rows" :key="'cr-' + r">
            <div
              v-for="c in visCols"
              :key="'c-' + r + '-' + c"
              class="gemm-c-cell"
              :class="{
                'is-active': activeOrderMap.has(`${r-1},${c-1}`) && !isOverflow && !isBThrash,
                'is-alert': activeOrderMap.has(`${r-1},${c-1}`) && (isOverflow || isBThrash),
                'is-done': doneKeySet.has(`${r-1},${c-1}`) && !activeOrderMap.has(`${r-1},${c-1}`),
              }"
            >
              <span v-if="activeOrderMap.has(`${r-1},${c-1}`) && visCols <= 20" class="gemm-order-num">
                {{ activeOrderMap.get(`${r-1},${c-1}`) }}
              </span>
            </div>
          </template>
        </div>
        <!-- Sleek 1.8px path line -->
        <svg class="gemm-path-svg" viewBox="0 0 1000 1000" preserveAspectRatio="none" aria-hidden="true">
          <polyline
            v-if="pathPoints"
            :points="pathPoints"
            fill="none"
            :stroke="isOverflow || isBThrash ? '#a83228' : '#315e9b'"
            stroke-opacity="0.55"
            stroke-width="1.8"
            stroke-dasharray="4 3"
            vector-effect="non-scaling-stroke"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </div>
    </div>

    <!-- Compact L2 Residency Bar -->
    <div class="gemm-l2-wrap">
      <div class="gemm-l2-meta">
        <span :class="{ 'is-alert-text': isOverflow }">
          A {{ aMiB.toFixed(2) }} + B {{ bMiB.toFixed(2) }} = {{ waveTotalMiB.toFixed(2) }} / 32 MiB
          <template v-if="isOverflow">（超 L2）</template>
          <template v-if="dummyCount > 0"> · 空转 {{ dummyCount }}</template>
        </span>
        <span class="gemm-l2-cap-label">32 MiB L2</span>
      </div>
      <div class="gemm-l2-track" :class="{ 'is-overflow': isOverflow }">
        <div class="gemm-l2-a" :class="{ 'is-alert': isOverflow }" :style="{ width: `${aPct}%` }" />
        <div class="gemm-l2-b" :class="{ 'is-alert': isOverflow }" :style="{ width: `${bPct}%` }" />
        <div class="gemm-l2-cap" :class="{ 'is-alert': isOverflow }" :style="{ left: `${capPct}%` }" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.gemm-sim {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.gemm-sim-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  flex-wrap: wrap;
}
.gemm-sim-modes {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}
.gemm-btn {
  padding: 3px 10px;
  font-family: var(--deck-font);
  font-size: 15px;
  border: 1px solid var(--deck-line);
  border-radius: 4px;
  background: var(--deck-surface);
  color: var(--deck-ink);
  cursor: pointer;
}
.gemm-btn.is-active {
  background: var(--deck-accent);
  color: var(--deck-paper);
  border-color: var(--deck-accent);
}
.gemm-sim-stepper {
  display: flex;
  align-items: center;
  gap: 5px;
}
.gemm-step-btn {
  padding: 2px 7px;
  font-size: 14px;
  border: 1px solid var(--deck-line);
  border-radius: 4px;
  background: var(--deck-paper);
  color: var(--deck-ink);
  cursor: pointer;
}
.gemm-wave-text {
  font-family: var(--deck-mono);
  font-size: 14px;
  color: var(--deck-accent);
  min-width: 78px;
  text-align: center;
}

.gemm-board {
  display: grid;
  grid-template-columns: 64px minmax(0, 1fr);
  grid-template-rows: 48px 180px;
  gap: 8px 10px;
}
.gemm-corner {
  display: flex;
  align-items: flex-end;
  padding-bottom: 2px;
}
.gemm-axis-tag {
  font-size: 14px;
  color: var(--deck-muted);
  line-height: 1.2;
}
.gemm-b-area {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
}
.gemm-b-grid {
  flex: 1;
  display: grid;
  gap: 2px;
}
.gemm-b-cell {
  background: var(--deck-surface);
  border: 1px solid var(--deck-line);
  border-radius: 3px;
}
.gemm-b-cell.is-active {
  background: var(--deck-warm-light);
  border-color: var(--deck-warm);
}
.gemm-b-cell.is-alert {
  background: var(--deck-alert-light);
  border-color: var(--deck-alert);
}

.gemm-a-grid {
  display: grid;
  gap: 3px;
}
.gemm-a-cell {
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--deck-mono);
  font-size: 12px;
  color: var(--deck-muted);
  background: var(--deck-surface);
  border: 1px solid var(--deck-line);
  border-radius: 3px;
}
.gemm-a-cell.is-active {
  background: var(--deck-accent-light);
  border-color: var(--deck-accent);
  color: var(--deck-accent);
  font-weight: 600;
}
.gemm-a-cell.is-alert {
  background: var(--deck-alert-light);
  border-color: var(--deck-alert);
  color: var(--deck-alert);
  font-weight: 600;
}

.gemm-c-wrap {
  position: relative;
  width: 100%;
  height: 100%;
}
.gemm-c-grid {
  width: 100%;
  height: 100%;
  display: grid;
  gap: 2px;
}
.gemm-c-cell {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #ffffff;
  border: 1px solid var(--deck-line);
  border-radius: 2px;
}
.gemm-c-cell.is-done {
  background: #eef2f7;
}
.gemm-c-cell.is-active {
  background: #d5e4f7;
  border-color: var(--deck-accent);
}
.gemm-c-cell.is-alert {
  background: var(--deck-alert-light);
  border-color: var(--deck-alert);
}
.gemm-order-num {
  font-family: var(--deck-mono);
  font-size: 11px;
  font-weight: 600;
  color: var(--deck-accent);
  line-height: 1;
}
.gemm-c-cell.is-alert .gemm-order-num {
  color: var(--deck-alert);
}
.gemm-path-svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.gemm-l2-wrap {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.gemm-l2-meta {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  font-size: 14px;
  color: var(--deck-ink);
  gap: 8px;
}
.is-alert-text {
  color: var(--deck-alert);
  font-weight: 500;
}
.gemm-l2-cap-label {
  font-size: 13px;
  color: var(--deck-muted);
  white-space: nowrap;
}
.gemm-l2-track {
  position: relative;
  height: 18px;
  background: var(--deck-surface);
  border: 1px solid var(--deck-line);
  border-radius: 4px;
  display: flex;
  overflow: visible;
}
.gemm-l2-track.is-overflow {
  border-color: var(--deck-alert);
}
.gemm-l2-a {
  height: 100%;
  background: #cfe0f5;
  border-radius: 3px 0 0 3px;
  transition: width 0.25s ease;
}
.gemm-l2-a.is-alert { background: #f4c7c3; }
.gemm-l2-b {
  height: 100%;
  background: #fce7be;
  transition: width 0.25s ease;
}
.gemm-l2-b.is-alert { background: #f9d8b6; }
.gemm-l2-cap {
  position: absolute;
  top: -3px;
  bottom: -3px;
  width: 0;
  border-left: 2px dashed var(--deck-ok);
}
.gemm-l2-cap.is-alert {
  border-left-color: var(--deck-alert);
}
</style>
