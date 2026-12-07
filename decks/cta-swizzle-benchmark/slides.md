---
theme: default
title: π0.5 Tile Size、CTA Swizzle 与 L2 驻留分析
titleTemplate: '%s'
info: |
  NVIDIA Thor（20 SM、32 MiB L2、273 GB/s LPDDR5X）在 BF16、Prefix968、H50、10 步配置下，
  Tile Size 与 CTA Swizzle 搜索过程、L2/DRAM 带宽利用率、实测耗时及 Prefix Down Split-K 优化结果。
colorSchema: light
aspectRatio: 16/9
canvasWidth: 1280
fonts:
  sans: 'LXGW WenKai, PingFang SC, Microsoft YaHei'
  provider: none
transition: fade
drawings:
  persist: false
htmlAttrs:
  lang: zh-CN
exportFilename: cta-swizzle-benchmark
defaults:
  layout: lecture
class: cover-page
clicks: 0
---

# π0.5 Tile Size、CTA Swizzle 与 L2 驻留分析

<!--
本讲基于 NVIDIA Thor（20 SM、32 MiB L2、273 GB/s LPDDR5X），完整展示 Tile Size 与 CTA Swizzle 的搜索过程、各算子的实测耗时、L2 带宽利用率与 DRAM 带宽利用率（MBU），并展示针对 Prefix Down（A 接近 32 MiB）通过 Split-K 切分实现 L2 Read Miss 降至理论下限（94.40 MiB）、耗时从 820.7 µs 降至 492.5 µs 的新结果。
-->

---
class: outline-page
clicks: 0
---

# Outline

::left::

<div class="outline-map" role="group" aria-label="讲解顺序">
  <ol class="outline-rows">
    <li><span class="outline-topic">Tile Size 与 CTA Swizzle 搜索过程</span><span class="outline-description">从单核 Tile 扫描到 Swizzle 与 Split-K 搜索</span></li>
    <li><span class="outline-topic">仅调 Swizzle 没有带来提升的三种情况</span><span class="outline-description">跨波重读增加、无效填充与下游算子变慢</span></li>
    <li><span class="outline-topic">按 32 MiB L2 划分的三类矩阵</span><span class="outline-description">A 与 B 的体积决定谁能留在 L2</span></li>
    <li><span class="outline-topic">按三类顺序分析各主要 GEMM</span><span class="outline-description">实测耗时、L2 带宽利用率、DRAM MBU 与 Prefix Down Split-K 改进</span></li>
  </ol>
</div>

::footer::

<span>{{ $page }} / {{ $nav.total }}</span>

---

# Tile Size、CTA Swizzle 与 Split-K 的三阶段搜索过程

::lead::

在 Thor（20 SM、32 MiB L2、273 GB/s LPDDR5X）上，按“先定 Tile、再扫 Swizzle、最后对超 L2 算子做 Split-K”推进搜索。

::left::

<div class="case-rows" role="group" aria-label="三阶段搜索过程">
  <div class="case-row">
    <div class="case-row-text">
      <h3>阶段 1：Tile Size 扫描</h3>
      <p>265 个目标配置 · 14 种 Tile</p>
    </div>
    <div class="case-row-vis">
      <div class="vis-track">
        <div class="vis-chip is-a">64×64 → 256×256</div>
        <div class="vis-chip is-a">1SM / 2SM · K64 / K128</div>
        <div class="vis-arrow">──▶</div>
        <div class="vis-chip is-b">筛选各算子最快 Cold P50</div>
      </div>
    </div>
  </div>

  <div class="case-row">
    <div class="case-row-text">
      <h3>阶段 2：CTA Swizzle 扫描</h3>
      <p>固定 Tile，扫描映射与方向</p>
    </div>
    <div class="case-row-vis">
      <div class="vis-track">
        <div class="vis-chip is-a">Sw1–8 M/N</div>
        <div class="vis-chip is-a">Band / Snake / 3×2</div>
        <div class="vis-arrow">──▶</div>
        <div class="vis-chip is-b">NCU + 同地址 + 整图复测</div>
      </div>
    </div>
  </div>

  <div class="case-row">
    <div class="case-row-text">
      <h3>阶段 3：Prefix Down 全量搜索</h3>
      <p>3,200 个配置 · 14 种 Tile × Split-K</p>
    </div>
    <div class="case-row-vis">
      <div class="vis-track">
        <div class="vis-chip is-a">Split-K = 1..32 / Stream-K</div>
        <div class="vis-chip is-a">Sw1/2/4/8 M/N</div>
        <div class="vis-arrow">──▶</div>
        <div class="vis-chip is-b">820.7 → 494.5 µs（−40%）</div>
      </div>
    </div>
  </div>
</div>

::takeaway::

阶段 1 确定基础 Tile 形态，阶段 2 验证 2D Swizzle 边界，阶段 3 用 Split-K 解决 Prefix Down 的 L2 容量不足

::footer::

<span>搜索过程总览</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
阶段 1（tile-size-sweep-20261202）：覆盖 Vision、Prefix、Action 全部 GEMM，每算子扫描 9–14 种 Tile（含 1SM/2SM、K=64/128、2–14 stages、CLC/Static），并接入整图配对（pi05-transformer-tiles-20261203）将 π0.5 整图 P50 从 88.15 ms 降至 82.84 ms。
阶段 2（pi05-threadblock-swizzle-20261206）：固定各算子 Tile，扫描 Sw1–8 M/N、紧凑 Band、Snake 与 3×2，发现 2D Swizzle 在现有配置上已无额外收益。
阶段 3（本次改进）：针对 Prefix Down（A=30.25M 接近 32M L2），编译并搜索 256×256×64 / 256×128×64 (2SM) 与 128×256×64 (1SM) 的 Split-K 与 Stream-K 配置（共 240 个有效组合），实测 Cold P50 降至 492.5 µs。
-->

---

# 阶段 1：主要 GEMM 的 Tile Size 扫描跨度与实测耗时

::lead::

同一算子下不同 Tile Size 的 Cold P50 差距可达 1.3–2.2×，大 M/N 算子普遍由 2SM 大 Tile 胜出，小 M 算子由 1SM 64×64 胜出。

::left::

<div class="summary-table">

| GEMM 算子 | 扫描 Tile 数 | 最慢 Tile (Cold µs) | 最快 CUTLASS Tile (Cold µs) | cuBLASLt (Cold µs) | L2 带宽利用率 | DRAM MBU |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: |
| Vision Patch | 14 | 64×64 (26.6) | 256×128×64 2SM (**20.4**) | 20.5 | 33.1% / 41.6% | 42.3% / 65.2% |
| Vision FC1 | 14 | 64×64 (115.6) | 256×256×64 2SM (**57.9**) | 74.3 | 60.0% / 45.5% | 77.6% / 58.3% |
| Vision Projector | 14 | 64×64 (61.2) | 256×256×64 2SM (**36.8**) | 39.1 | 32.8% / 52.9% | 64.0% / 74.0% |
| Prefix Gate/Up | 14 | 64×64 (924.4) | 256×256×64 2SM (**418.5**) | 428.0 | 88.0% / 59.5% | 69.0% / 85.3% |
| Prefix Down | 14 | 64×64 (964.0) | 256×128×64 2SM (**757.5**) | 820.7 | 48.0% / 36.5% | 78.5% / 84.3% |
| Prefix Q / O | 14 | 64×64 (129.6) | 256×256×64 2SM (**63.9**) | 73.7 | 46.7% / 49.3% | 75.6% / 76.4% |
| Action Gate/Up | 9 | 64×256 (39.9) | 64×64×128 1SM (**38.5**) | 40.4 | 21.8% / 24.4% | 67.3% / 73.8% |
| Action Down | 9 | 64×256 (41.3) | 64×64×64 1SM (**38.9**) | 43.3 | 22.1% / 24.8% | 65.5% / 73.6% |

</div>

::takeaway::

Tile Size 扫描已把大多数算子推向 64%–85% DRAM MBU，仅 Prefix Down 在 Split-K=1 时仍因重读浪费近半显存带宽

::footer::

<span>阶段 1 · Tile Size 扫描全览</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
表中 L2 带宽利用率取 NCU 指标 lts__throughput.avg.pct_of_peak_sustained_elapsed（左为最快 CUTLASS，右为 cuBLASLt）；DRAM MBU 按 (L2 lookup miss bytes / NCU duration) / 273 GB/s 计算。
Vision FC1 融合 bias+GELU 后实际选用 1SM 128×128×64（Cold 75.7 µs，Warm 69.0 µs）。
-->

---

# 阶段 2：仅调 CTA Swizzle 没有带来提升的三种情况

::lead::

在固定 Tile 后继续扫描 2D CTA Swizzle，实验中出现了三种使 L2 收益落空的情况。

::left::

<div class="case-rows" role="group" aria-label="三种导致 2D Swizzle 扫描没有带来收益的情况">
  <div class="case-row">
    <div class="case-row-text">
      <h3>1. 单波变小，跨波重读增加</h3>
      <p>Prefix Down <code>Sw1M</code>：<span class="tone-alert">664 → 1,188 µs</span></p>
    </div>
    <div class="case-row-vis">
      <div class="vis-track">
        <div class="vis-wave-box">
          <div class="vis-chip is-a">Wave 1: A0+A1 (30.3M)</div>
          <div class="vis-chip is-b">B (12M)</div>
          <div class="vis-cap-line" style="left: 76%;"></div>
        </div>
        <div class="vis-arrow is-alert"><span>超 32M</span><span>──▶</span></div>
        <div class="vis-wave-box">
          <div class="vis-chip is-alert">Wave 2: 重读 A0+A1</div>
          <div class="vis-chip is-b">B (12M)</div>
        </div>
      </div>
    </div>
  </div>

  <div class="case-row">
    <div class="case-row-text">
      <h3>2. M 轴填充导致无效调度</h3>
      <p>Gate/Up <code>Sw8N</code>：<span class="tone-alert">419 → 721 µs</span></p>
    </div>
    <div class="case-row-vis">
      <div class="vis-track" style="gap: 5px;">
        <div class="vis-chip is-a" style="padding: 3px 8px;">M0</div>
        <div class="vis-chip is-a" style="padding: 3px 8px;">M1</div>
        <div class="vis-chip is-a" style="padding: 3px 8px;">M2</div>
        <div class="vis-chip is-a" style="padding: 3px 8px;">M3</div>
        <div class="vis-chip is-pad" style="padding: 3px 8px;">空</div>
        <div class="vis-chip is-pad" style="padding: 3px 8px;">空</div>
        <div class="vis-chip is-pad" style="padding: 3px 8px;">空</div>
        <div class="vis-chip is-pad" style="padding: 3px 8px;">空</div>
      </div>
      <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 14px;">
        <div class="vis-bar-row"><span>Sw4N</span><div class="vis-bar-fill" style="width: 58%; background: var(--deck-accent-light); border: 1px solid var(--deck-accent);"></div><span>419 µs</span></div>
        <div class="vis-bar-row"><span>Sw8N</span><div class="vis-bar-fill" style="width: 100%; background: var(--deck-alert-light); border: 1px solid var(--deck-alert);"></div><span class="tone-alert">721 µs</span></div>
      </div>
    </div>
  </div>

  <div class="case-row">
    <div class="case-row-text">
      <h3>3. 上游略快，下游变慢</h3>
      <p>FC1 <code>3×2</code> → FC2：<span class="tone-alert">4 组慢 4.31 µs</span></p>
    </div>
    <div class="case-row-vis">
      <div class="vis-track">
        <div class="vis-chip is-a">FC1 (3×2)</div>
        <div class="vis-arrow"><span>写 C (6.3M)</span><span>──▶</span></div>
        <div class="vis-chip is-b">32 MiB L2（写序改变）</div>
        <div class="vis-arrow is-alert"><span>读 C</span><span>──▶</span></div>
        <div class="vis-chip is-alert">FC2 变慢</div>
      </div>
    </div>
  </div>
</div>

::takeaway::

当单核 L2 read miss 已接近输入首读量时，继续调整 2D CTA Swizzle 只会增加跨波重读、无效调度或拖慢下游算子

::footer::

<span>阶段 2 · 为什么 2D Swizzle 扫描无收益</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 理论分类：按 A、B 体积与 32 MiB L2 的关系分为三类

::lead::

Thor 每波并发 $W = \lfloor 20 / (c_M \cdot c_N) \rfloor$ 个 cluster；A、B 相对 32 MiB L2 的体量决定谁留在 L2。

::left::

<div class="regime-grid" role="group" aria-label="按 A 和 B 体积与 32 MiB L2 的关系划分三类">
  <div class="regime-card">
    <div class="regime-head">
      <h3 class="tone-ok">第 1 类：A + B + C &lt; 32M</h3>
    </div>
    <div class="regime-chart">
      <div class="regime-l2-line"><span class="regime-l2-tag">32 MiB L2</span></div>
      <div class="regime-col">
        <span class="regime-val tone-accent">A ≤ 6.3M</span>
        <div class="regime-bar is-a" style="height: 15px;"></div>
      </div>
      <div class="regime-col">
        <span class="regime-val tone-warm">B ≤ 9.5M</span>
        <div class="regime-bar is-b" style="height: 22px;"></div>
      </div>
      <div class="regime-col">
        <span class="regime-val tone-muted">C ≤ 6.3M</span>
        <div class="regime-bar is-c" style="height: 15px;"></div>
      </div>
    </div>
    <div class="regime-meta">Vision / Action 全部、Prefix Q/O/K/V</div>
    <div class="regime-meta tone-ok">A、B 全留 L2，不扰乱下游</div>
  </div>

  <div class="regime-card">
    <div class="regime-head">
      <h3 class="tone-accent">第 2 类：A ≪ 32M，B &gt; 32M</h3>
    </div>
    <div class="regime-chart">
      <div class="regime-l2-line"><span class="regime-l2-tag">32 MiB L2</span></div>
      <div class="regime-col">
        <span class="regime-val tone-accent">A 3.78M</span>
        <div class="regime-bar is-a" style="height: 10px;"></div>
      </div>
      <div class="regime-col">
        <span class="regime-val tone-warm">B 64M</span>
        <div class="regime-bar is-b" style="height: 132px;"><span>2× L2</span></div>
      </div>
    </div>
    <div class="regime-meta">Prefix Gate/Up</div>
    <div class="regime-meta tone-accent">M 优先：留 A，每列 B 只读一次</div>
  </div>

  <div class="regime-card">
    <div class="regime-head">
      <h3 class="tone-warm">第 3 类：A ≈ 32M，B &gt; 32M</h3>
    </div>
    <div class="regime-chart">
      <div class="regime-l2-line"><span class="regime-l2-tag">32 MiB L2</span></div>
      <div class="regime-col">
        <span class="regime-val tone-accent">A 30.3M</span>
        <div class="regime-bar is-a" style="height: 68px;">
          <span>A0 16M</span>
          <span style="width:100%; border-top:1px dashed var(--deck-accent); text-align:center;">A1 14M</span>
        </div>
      </div>
      <div class="regime-col">
        <span class="regime-val tone-warm">B 64M</span>
        <div class="regime-bar is-b" style="height: 132px;"><span>2× L2</span></div>
      </div>
    </div>
    <div class="regime-meta">Prefix Down</div>
    <div class="regime-meta tone-warm">切分 K 维（Split-K）压入 32M L2</div>
  </div>
</div>

::takeaway::

前两类用 2D Swizzle 即可让较小矩阵留在 L2；第 3 类 A 已接近 32 MiB，必须沿 K 维切分才能消除重读

::footer::

<span>理论分析 · 三类矩阵规模与 L2 驻留原则</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 第 1 类：Vision Patch 与 Projector 都能留在 L2

::lead::

两算子总工作集分别为 3.85 MiB 与 9.19 MiB，远小于 32 MiB L2，每请求各只运行 1 次。

::left::

## Vision Patch（3.85 / 32 MiB · 12%）

<div class="l2-bar-wrap">
  <div class="l2-bar-track"><div class="l2-seg-a" style="width:2.7%"></div><div class="l2-seg-b" style="width:4.1%"></div><div class="l2-seg-c" style="width:5.3%"></div></div>
</div>

## Vision Projector（9.19 / 32 MiB · 29%）

<div class="l2-bar-wrap">
  <div class="l2-bar-track"><div class="l2-seg-a" style="width:5.3%"></div><div class="l2-seg-b" style="width:14.1%"></div><div class="l2-seg-c" style="width:9.4%"></div></div>
</div>

<div class="state-matrix">

| 算子与 Tile / Swizzle | Cold / Warm | L2 Miss | L2 BW% | DRAM MBU |
| :--- | :---: | :---: | :---: | :---: |
| Patch `256×256×64` `Sw1M` | 20.4 / 16.6 µs | <span class="state-ok">2.23M</span> | 33.1% | 42.3% |
| Projector `256×256×64` `Sw4M` | 36.8 / 26.5 µs | <span class="state-ok">6.25M</span> | 32.8% | 64.0% |

</div>

::right::

### Swizzle 对照

Patch 换 `Sw1N` 同地址差 +0.006 µs（持平）。

Projector 的 `grid_M = 3 < 4`，`Sw4M` 等价于 M 直扫；换 `Sw2N / Sw3N` 同地址慢 0.26 / 0.50 µs。

::takeaway::

两算子 L2 read miss 已贴近首读量，当前 Sw1M 与 Sw4M 已获得良好 L2 驻留

::footer::

<span>第 1 类（A+B+C &lt; 32M）· Vision Patch &amp; Projector</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 第 1 类：Vision FC1+GELU 用 Sw1M 留住 A 并保护 FC2

::lead::

Shape 768×4304×1152（27 次/请求），Grid 6×17（10 clusters/wave），A = 1.69M，B = 9.46M，C = 6.30M。

::left::

<GemmWaveSim
  :rows="6"
  :cols="17"
  :per-wave="10"
  :a-band-mi-b="0.28125"
  :b-band-mi-b="0.5625"
  a-label="A · 1.69M"
  b-label="B · 9.46M（17 列）"
  :modes="[
    { id: 'sw1m', label: 'Sw1M (当前)', pattern: 'sw1m' },
    { id: 'rect3x2', label: '3×2 蛇形', pattern: 'rect3x2' },
    { id: 'sw1n', label: 'Sw1N (对照)', pattern: 'sw1n' }
  ]"
/>

::right::

### 实测对比（Tile `128×128×64`）

<div class="aside-table">

| 候选 | Cold / Warm | L2 Miss | 下游 FC2 |
| :--- | :---: | :---: | :--- |
| **Sw1M** | 75.7 / 69.0 µs | 11.23M | 基准 |
| 3×2 | 75.8 / 69.3 µs | 11.23M | 4 组慢 4.31 µs |
| Sw2M | 73.8 / 69.5 µs | 11.23M | 慢 3.5–4.4 µs |

</div>

2SM 256×256 未融合版 L2 BW 60.0%、MBU 77.6%；当前融合版 `Sw1M` 已触及 Miss 下限。

::takeaway::

Sw1M 让全部 A 留在 L2、每列 B 连续读完且不影响下游 FC2，当前已是最佳 L2 驻留

::footer::

<span>第 1 类（A+B+C &lt; 32M）· Vision FC1+GELU</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 第 1 类：Action Gate/Up 与 Down 只有 1 个 M cluster

::lead::

M = 50 小于 Tile_M = 64，M 方向只有 1 个 cluster（Grid 1×32 与 1×8），每请求各调用 180 次。

::left::

<GemmWaveSim
  :rows="1"
  :cols="32"
  :per-wave="10"
  :a-band-mi-b="0.098"
  :b-band-mi-b="0.25"
  a-label="A · 0.10M"
  b-label="B · 8.00M（32 列）"
  :modes="[
    { id: 'sw1n', label: 'Gate/Up Sw1N (32×2)', pattern: 'sw1n' },
    { id: 'sw1m', label: 'Gate/Up Sw1M (1×64)', pattern: 'sw1m' }
  ]"
/>

::right::

### 实测对比（Tile Size 与带宽）

<div class="aside-table">

| 算子与 Tile | Cold / Warm | L2 BW% | MBU |
| :--- | :---: | :---: | :---: |
| Gate/Up `64×64×128` `Sw1N` | 38.5 / 15.4 µs | 21.8% | 67.3% |
| Down `64×64×64` `Sw1M` | 38.9 / 17.4 µs | 22.1% | 65.5% |

</div>

`rows = 1`，换向同地址差仅 0.001 / 0.011 µs，Miss（8.14 / 8.43M）贴近首读量。

::takeaway::

M 方向只有 1 个 cluster 时，对调方向没有新的 L2 复用，当前 L2 read miss 已贴近首读量

::footer::

<span>第 1 类（A+B+C &lt; 32M）· Action Gate/Up &amp; Down</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 第 2 类：Prefix Gate/Up 应让 3.78 MiB 的 A 留在 L2

::lead::

Shape 968×16384×2048（34 次/请求），A = 3.78M，B = 64M（2× L2）；Grid 4×64（10 clusters/wave）。

::left::

<GemmWaveSim
  :rows="4"
  :cols="64"
  :display-cols="20"
  :per-wave="10"
  :a-band-mi-b="0.945"
  :b-band-mi-b="1.0"
  a-label="A · 3.78M"
  b-label="B · 64M（前 20/64 列）"
  :modes="[
    { id: 'sw4n', label: 'Sw4N / Sw1M (M 优先)', pattern: 'sw4n' },
    { id: 'sw1n', label: 'Sw1N (N 优先)', pattern: 'sw1n' },
    { id: 'sw8n', label: 'Sw8N (M 补到 8)', pattern: 'sw8n' }
  ]"
/>

::right::

### 实测对比（Tile `256×256×64`）

<div class="aside-table">

| 方案 | 实测 Cold | L2 Miss | L2 BW% | MBU |
| :--- | :---: | :---: | :---: | :---: |
| **原生** | **401 µs** | **67.84M** | 59.5% | **85.3%** |
| Sw4N | 410 µs | 67.85M | 88.0% | 69.0% |
| Sw8N | 721 µs | 67.85M | — | 38.7% |
| Sw1N | 1,153 µs | 258.58M | — | 86.2% |

</div>

M 优先让 A 留 L2；原生与 `Sw4N` 同触首读下限，原生 DRAM MBU 更高且更稳。

::takeaway::

Prefix Gate/Up 应让小 A 留在 L2、避免重读 64M 的 B；原生路径已达 85.3% MBU 且耗时最低

::footer::

<span>第 2 类（A ≪ 32M，B &gt; 32M）· Prefix Gate/Up</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 第 3 类：Prefix Down 原有 2D Swizzle 无法装入 32 MiB L2

::lead::

Shape 968×2048×16384（17 次/请求），A = 30.25M（占 L2 95%），B = 64M；Split-K = 1 时无论怎么调 Swizzle 都会反复重读。

::left::

<GemmWaveSim
  :rows="2"
  :cols="16"
  :per-wave="5"
  :a-band-mi-b="16.0"
  :b-band-mi-b="4.0"
  a-label="A · 30.3M"
  b-label="B · 64M（16 列）"
  :modes="[
    { id: 'sw1n', label: 'Sw1N (留半块 A)', pattern: 'sw1n' },
    { id: 'snake1n', label: 'Snake1N (折返)', pattern: 'snake1n' },
    { id: 'sw1m', label: 'Sw1M (超 32M)', pattern: 'sw1m' }
  ]"
/>

::right::

### Split-K = 1 实测（首读 94.25M）

<div class="aside-table">

| 方案 | 实测 Cold | L2 Miss | L2 BW% | MBU |
| :--- | :---: | :---: | :---: | :---: |
| 原生 cuBLAS | 820.7 µs | 170.8M | 36.5% | 84.3% |
| 256×128 Sw1N | 757.5 µs | 178.1M | 48.0% | 78.5% |
| 256×128 Sw1M | 1,188 µs | 299.7M | — | 77.2% |

</div>

84.3% MBU 全被额外 80 MiB 重读吃掉，仅调 2D Swizzle 无法解决容量不足。

::takeaway::

Split-K = 1 时 A 已接近占满 L2，所有 2D Swizzle 的 L2 read miss 都高达首读量的 1.8–3.2 倍

::footer::

<span>第 3 类（A ≈ 32M，B &gt; 32M）· Prefix Down 瓶颈诊断</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 第 3 类改进：Prefix Down 的 Split-K 切分动画与 L2 驻留

::lead::

Tile `256×256×64 (2SM) C2×1`（Grid 4×8，10 clusters/wave）：沿 K 维切分后，单段 A + B 直接落入 32 MiB L2。

::left::

<GemmWaveSim
  :rows="4"
  :cols="8"
  :per-wave="10"
  :a-band-mi-b="7.5625"
  :b-band-mi-b="8.0"
  a-label="A · 30.3M (沿 K 切)"
  b-label="B · 64M (沿 K 切)"
  :modes="[
    { id: 'sp6', label: 'Split-K=6 (最优 · 494.5µs)', pattern: 'sw1n', splitK: 6 },
    { id: 'sp3', label: 'Split-K=3 (31.4M≈L2)', pattern: 'sw1m', splitK: 3 },
    { id: 'sp4', label: 'Split-K=4 (23.6M<L2)', pattern: 'sw1m', splitK: 4 },
    { id: 'sp1', label: 'Split-K=1 (超 L2)', pattern: 'sw1m', splitK: 1 }
  ]"
/>

::right::

### 为什么 `Split-K = 6` 优于 `Split-K = 3–4`

<div class="aside-table">

| Split-K | 单段 A+B | L2 Miss | Cold |
| :--- | :---: | :---: | :---: |
| 1 | 94.3M | 178.9M | 780.6 µs |
| 3 | 31.4M | 105.5M | 504.3 µs |
| 4 | 23.6M | 95.4M | 507.4 µs |
| **6** | **15.7M** | **94.5M** | **494.5 µs** |

</div>

`Split-K = 3` 仅刚好装下 `A+B`，加上部分和与相邻段切换仍溢出 11M；`Split-K = 6`（约 50% L2）消除全部容量未命中。

::takeaway::

动画直观显示：沿 K 维切分至 Split-K = 6 后，每段 A+B 仅占约一半 L2，为部分和与下段预取留出余量

::footer::

<span>阶段 3 · Prefix Down Split-K 切分动画</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 阶段 3 全量搜索：3,200 组 Tile × Split-K × Swizzle 实测结果

::lead::

完整枚举 14 种 Tile Size × Cluster × Split-K（1..32 与 Stream-K）× Sw1/2/4/8 M/N，验证全局最优解位于 `Split-K = 6–8`。

::left::

<div class="summary-table">

| 方案（Tile Size · Cluster · Swizzle） | Split-K | 单段 A+B | 实测 Cold P50 | L2 Read Miss | L2 BW% | DRAM MBU | Tensor Core |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 原生 cuBLASLt（256×200×64） | 1 | 94.3M | 820.7 µs | 170.8M (1.81×) | 36.5% | 84.3% | 32.3% |
| CUTLASS `256×256×128` 2SM `C2×1` `Sw1M` | Stream-K | — | 693.5 µs | — | — | — | — |
| CUTLASS `256×256×64` 2SM `C2×2` `Sw1N` | 2 | 47.1M | 520.3 µs | 112.9M (1.20×) | 43.3% | 79.5% | 44.8% |
| CUTLASS `256×256×64` 2SM `C2×1` `Sw4M` | 3 | 31.4M | 504.3 µs | 105.5M (1.12×) | 54.2% | 72.6% | 41.7% |
| CUTLASS `256×256×64` 2SM `C2×1` `Sw2N` | 4 | 23.6M | 507.4 µs | 95.4M (1.01×) | 56.5% | 66.0% | 42.5% |
| **CUTLASS `256×256×64` 2SM `C2×1` `Sw2N`** | **6** | **15.7M** | **494.5 µs** | **94.5M (1.00×)** | **66.3%** | **72.5%** | **48.0%** |
| CUTLASS `256×256×64` 2SM `C2×1` `Sw1N` | 8 | 11.8M | 497.7 µs | 94.4M (1.00×) | 68.7% | 72.0% | 47.6% |
| CUTLASS `256×256×128` 2SM `C2×1` `Sw1N` | 16 | 5.9M | 540.5 µs | 94.4M (1.00×) | 75.1% | 69.4% | 45.8% |
| CUTLASS `256×256×128` 2SM `C2×1` `Sw1M` | 32 | 2.9M | 613.3 µs | — | — | — | — |

</div>

::takeaway::

Split-K 呈现清晰 U 型曲线：3–4 刚好装入 L2，6–8 达到全局最优（494.5 µs），12–32 因归约开销回升

::footer::

<span>阶段 3 · Prefix Down 3,200 组全量搜索</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
各 Tile Size 在全量搜索中的最优 Cold P50：
- 256×256×64 (2SM, e1): 494.5 µs (Split-K=6, Sw2N, rel_l2=0.00012)
- 256×256×128 (2SM, e1): 511.2 µs (Split-K=8)
- 256×256×64 (2SM, e0): 516.0 µs (Split-K=5)
- 128×256×64 (1SM, e1): 518.1 µs (Split-K=5)
- 256×128×64 (2SM, e0/e1): 546.8 / 572.1 µs
- 128×128×64 (1SM): 621.5 µs；64×256×64 (1SM): 671.7 µs；64×128×64 (1SM): 780.0 µs。
完整数据保存在 profile/pi05-swizzle-diagnosis-20261206/analysis/prefix-down-splitk-sweep.json。
-->

---

# 总结：全量主要 GEMM 的最优方案与实测指标

::lead::

汇总三类矩阵的理论最优 Tile Size、Swizzle / Split-K、实测耗时、L2 带宽利用率与 DRAM MBU。

::left::

<div class="summary-table">

| 分类 | 主要 GEMM | 最优配置（Tile Size + Swizzle / Split-K） | 实测 Cold / Warm | L2 Read Miss | L2 BW% | DRAM MBU |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 第 1 类 | Vision Patch | `256×256×64` 2SM · `Sw1M` | 20.4 / 16.6 µs | 2.23M (1.03×) | 33.1% | 42.3% |
| 第 1 类 | Vision FC1+GELU | `128×128×64` 1SM · `Sw1M`（保 FC2） | 75.7 / 69.0 µs | 11.23M (1.01×) | 60.0%* | 77.6%* |
| 第 1 类 | Vision Projector | `256×256×64` 2SM · `Sw4M`（M 直扫） | 36.8 / 26.5 µs | 6.25M (1.01×) | 32.8% | 64.0% |
| 第 1 类 | Action Gate/Up、Down | `64×64×128` / `64×64×64` 1SM · `Sw1N`/`Sw1M` | 38.5 / 38.9 µs | 8.14 / 8.43M | 22.0% | 66.4% |
| 第 1 类 | 其余原生（FC2/QKV/Q/O） | 原生 cuBLAS（工作集 ≤ 17.5M） | 6.1–73.7 µs | 贴近首读 | 29–53% | 69–76% |
| 第 2 类 | Prefix Gate/Up | 原生 cuBLAS（留 A 3.78M，B 读一次） | 401 µs | 67.84M (1.00×) | 59.5% | 85.3% |
| 第 3 类 | **Prefix Down（新最优）** | **`256×256×64` 2SM · `Split-K=6` · `Sw2N`** | **494.5 µs**（原 820.7） | **94.45M (1.00×)** | **66.3%** | **72.5%** |

</div>

::takeaway::

前两类已由现有配置触及首读下限；第 3 类 Prefix Down 经 3,200 组全量搜索定位到 Split-K = 6 全局最优，提速 40%

::footer::

<span>总结 · 全量主要 GEMM 实测指标</span><span>{{ $page }} / {{ $nav.total }}</span>
