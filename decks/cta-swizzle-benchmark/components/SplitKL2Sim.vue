<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const mode = ref<'sp1' | 'sp8'>('sp8')
const stepIdx = ref(0)
const playing = ref(true)
let timer: ReturnType<typeof setInterval> | null = null

const isSp8 = computed(() => mode.value === 'sp8')
const totalSteps = computed(() => (isSp8.value ? 8 : 4))
const safeStep = computed(() => stepIdx.value % totalSteps.value)

// Exact L2 composition in MiB (Prefix Down: 968 x 2048 x 16384, BF16)
const l2Items = computed(() => {
  if (!isSp8.value) {
    // Split-K = 1: full A (30.25M) + active wave B (20M) + C (3.78M) = 54.03M >> 32M
    return {
      a: 30.25,
      b: 20.0,
      c: 3.78,
      cLabel: 'C 3.8M',
      total: 54.03,
      overflow: true,
      maxScale: 58,
      status: '54.0 / 32 MiB（超 L2，挤出重读）',
    }
  }
  // Split-K = 8: single K-slice A (3.78M) + B (8.00M) + FP32 partial C (7.56M) = 19.34M < 32M
  return {
    a: 3.78,
    b: 8.0,
    c: 7.56,
    cLabel: '部分和 7.6M',
    total: 19.34,
    overflow: false,
    maxScale: 32,
    status: '19.3 / 32 MiB（余量 12.7M）',
  }
})

const pct = (v: number) => `${(v / l2Items.value.maxScale) * 100}%`
const capPct = computed(() => `${(32 / l2Items.value.maxScale) * 100}%`)

function setMode(m: 'sp1' | 'sp8') {
  mode.value = m
  stepIdx.value = 0
}
function step(d: number) {
  playing.value = false
  stepIdx.value = (safeStep.value + d + totalSteps.value) % totalSteps.value
}

onMounted(() => {
  timer = setInterval(() => {
    if (playing.value) stepIdx.value = (stepIdx.value + 1) % totalSteps.value
  }, 1350)
})
onBeforeUnmount(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="sk-wrap">
    <!-- Controls -->
    <div class="sk-bar">
      <div class="sk-tabs">
        <button type="button" class="sk-btn" :class="{ 'is-active': !isSp8 }" @click="setMode('sp1')">
          Split-K = 1（723.8 µs）
        </button>
        <button type="button" class="sk-btn" :class="{ 'is-active': isSp8 }" @click="setMode('sp8')">
          Split-K = 8（521.1 µs）
        </button>
      </div>
      <div class="sk-stepper">
        <button type="button" class="sk-step" @click="step(-1)">◀</button>
        <span class="sk-step-lbl">{{ isSp8 ? `K 段 ${safeStep + 1}/8` : `Wave ${safeStep + 1}/4` }}</span>
        <button type="button" class="sk-step" @click="step(1)">▶</button>
        <button type="button" class="sk-step" @click="playing = !playing">{{ playing ? '⏸' : '▶' }}</button>
      </div>
    </div>

    <!-- Top visual: A x B -> C (with K-slicing) -->
    <div class="sk-flow">
      <!-- Matrix A -->
      <div class="sk-mat-box">
        <div class="sk-mat-title">A（{{ isSp8 ? '8 × 3.78M' : '30.25M' }}）</div>
        <div class="sk-a-grid" :style="{ gridTemplateColumns: `repeat(${isSp8 ? 8 : 1}, minmax(0, 1fr))` }">
          <div
            v-for="i in (isSp8 ? 8 : 1)"
            :key="'a' + i"
            class="sk-slice"
            :class="{
              'is-a-act': isSp8 ? (i - 1 === safeStep) : true,
              'is-alert': !isSp8,
              'is-done': isSp8 && i - 1 < safeStep,
            }"
          >
            <span>{{ isSp8 ? `K${i}` : '全 K' }}</span>
          </div>
        </div>
      </div>

      <div class="sk-op">×</div>

      <!-- Matrix B -->
      <div class="sk-mat-box">
        <div class="sk-mat-title">B（{{ isSp8 ? '8 × 8.0M' : '64.0M' }}）</div>
        <div class="sk-b-grid" :style="{ gridTemplateRows: `repeat(${isSp8 ? 8 : 1}, minmax(0, 1fr))` }">
          <div
            v-for="i in (isSp8 ? 8 : 1)"
            :key="'b' + i"
            class="sk-slice"
            :class="{
              'is-b-act': isSp8 ? (i - 1 === safeStep) : true,
              'is-alert': !isSp8,
              'is-done': isSp8 && i - 1 < safeStep,
            }"
          >
            <span>{{ isSp8 ? `K${i}` : '全 K' }}</span>
          </div>
        </div>
      </div>

      <div class="sk-op">→</div>

      <!-- Output / Reduction -->
      <div class="sk-mat-box sk-c-box">
        <div class="sk-mat-title">{{ isSp8 ? 'FP32 部分和 → C' : '输出 C' }}</div>
        <div class="sk-c-body" :class="{ 'is-sp8': isSp8 }">
          <div class="sk-c-tile" :class="{ 'is-partial': isSp8 }">
            <span>{{ isSp8 ? `Σ K1..K${safeStep + 1}` : 'C (3.78M)' }}</span>
          </div>
          <div v-if="isSp8" class="sk-c-sub">归约写回 C (3.78M)</div>
        </div>
      </div>
    </div>

    <!-- Bottom Hero Visual: 32 MiB L2 Cache Composition Tank -->
    <div class="sk-l2">
      <div class="sk-l2-head">
        <span>32 MiB L2 组成</span>
        <span :class="l2Items.overflow ? 'is-err' : 'is-ok'">{{ l2Items.status }}</span>
      </div>
      <div class="sk-l2-tank" :class="{ 'is-overflow': l2Items.overflow }">
        <div class="sk-seg is-seg-a" :style="{ width: pct(l2Items.a) }">
          <span>A {{ l2Items.a.toFixed(1) }}M</span>
        </div>
        <div class="sk-seg is-seg-b" :style="{ width: pct(l2Items.b) }">
          <span>B {{ l2Items.b.toFixed(1) }}M</span>
        </div>
        <div class="sk-seg is-seg-c" :style="{ width: pct(l2Items.c) }">
          <span>{{ l2Items.cLabel }}</span>
        </div>
        <div v-if="!l2Items.overflow" class="sk-seg is-seg-free">
          <span>余量 / 预取</span>
        </div>
        <div class="sk-cap-wall" :class="{ 'is-err-wall': l2Items.overflow }" :style="{ left: capPct }">
          <span class="sk-cap-tag">32M</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.sk-wrap {
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.sk-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.sk-tabs {
  display: flex;
  gap: 6px;
}
.sk-btn {
  padding: 4px 12px;
  font-family: var(--deck-font);
  font-size: 15px;
  border: 1px solid var(--deck-line);
  border-radius: 4px;
  background: var(--deck-surface);
  color: var(--deck-ink);
  cursor: pointer;
}
.sk-btn.is-active {
  background: var(--deck-accent);
  color: var(--deck-paper);
  border-color: var(--deck-accent);
}
.sk-stepper {
  display: flex;
  align-items: center;
  gap: 5px;
}
.sk-step {
  padding: 2px 7px;
  font-size: 14px;
  border: 1px solid var(--deck-line);
  border-radius: 4px;
  background: var(--deck-paper);
  color: var(--deck-ink);
  cursor: pointer;
}
.sk-step-lbl {
  font-family: var(--deck-mono);
  font-size: 14px;
  color: var(--deck-accent);
  min-width: 78px;
  text-align: center;
}

.sk-flow {
  display: grid;
  grid-template-columns: 1.25fr 22px 1fr 22px 0.85fr;
  align-items: center;
  gap: 6px;
}
.sk-op {
  text-align: center;
  font-size: 20px;
  color: var(--deck-muted);
}
.sk-mat-box {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.sk-mat-title {
  font-size: 14px;
  color: var(--deck-muted);
  text-align: center;
}
.sk-a-grid, .sk-b-grid {
  height: 152px;
  display: grid;
  gap: 2px;
}
.sk-slice {
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--deck-mono);
  font-size: 11px;
  color: var(--deck-muted);
  background: var(--deck-surface);
  border: 1px solid var(--deck-line);
  border-radius: 2px;
}
.sk-slice.is-done {
  background: #edf2f7;
}
.sk-slice.is-a-act {
  background: var(--deck-accent-light);
  border-color: var(--deck-accent);
  color: var(--deck-accent);
  font-weight: 600;
}
.sk-slice.is-b-act {
  background: var(--deck-warm-light);
  border-color: var(--deck-warm);
  color: var(--deck-warm);
  font-weight: 600;
}
.sk-slice.is-alert {
  background: var(--deck-alert-light);
  border-color: var(--deck-alert);
  color: var(--deck-alert);
  font-weight: 600;
}
.sk-c-body {
  height: 152px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 8px;
}
.sk-c-tile {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--deck-mono);
  font-size: 13px;
  border-radius: 4px;
  background: var(--deck-surface);
  border: 1.5px solid var(--deck-line);
  color: var(--deck-ink);
}
.sk-c-tile.is-partial {
  background: #efeafc;
  border-color: #6b52ae;
  color: #523b92;
  font-weight: 600;
}
.sk-c-sub {
  text-align: center;
  font-size: 13px;
  color: var(--deck-muted);
}

.sk-l2 {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding-top: 4px;
}
.sk-l2-head {
  display: flex;
  justify-content: space-between;
  font-size: 15px;
  font-weight: 500;
}
.is-err { color: var(--deck-alert); }
.is-ok { color: var(--deck-ok); }
.sk-l2-tank {
  position: relative;
  height: 44px;
  display: flex;
  border: 1.5px solid var(--deck-line);
  border-radius: 5px;
  background: var(--deck-surface);
}
.sk-l2-tank.is-overflow {
  border-color: var(--deck-alert);
}
.sk-seg {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  font-weight: 500;
  white-space: nowrap;
  overflow: hidden;
  border-right: 1px solid rgba(0, 0, 0, 0.08);
  transition: width 0.25s ease;
}
.is-seg-a { background: var(--deck-accent-light); color: var(--deck-accent); }
.is-seg-b { background: var(--deck-warm-light); color: var(--deck-warm); }
.is-seg-c { background: #efeafc; color: #523b92; }
.is-seg-free { flex: 1; background: var(--deck-ok-light); color: var(--deck-ok); border-right: 0; }
.sk-cap-wall {
  position: absolute;
  top: -8px;
  bottom: -8px;
  width: 0;
  border-left: 2.5px dashed var(--deck-ok);
}
.sk-cap-wall.is-err-wall {
  border-left-color: var(--deck-alert);
}
.sk-cap-tag {
  position: absolute;
  bottom: -18px;
  left: -14px;
  font-family: var(--deck-mono);
  font-size: 12px;
  font-weight: 600;
  color: inherit;
}
</style>
