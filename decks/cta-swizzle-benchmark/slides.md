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
      <p>3,200 个配置 · 真实图配对验证</p>
    </div>
    <div class="case-row-vis">
      <div class="vis-track">
        <div class="vis-chip is-a">Split-K = 1..32 / Stream-K</div>
        <div class="vis-chip is-a">Sw1/2/4/8 M/N</div>
        <div class="vis-arrow">──▶</div>
        <div class="vis-chip is-b">真实图 723.8 → 521.1 µs（−28%）</div>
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

| 算子与 Tile / Swizzle | 真实图内耗时 | L2 Miss | L2 BW% | DRAM MBU |
| :--- | :---: | :---: | :---: | :---: |
| Patch `256×256×64` `Sw1M` | 20.4 µs | <span class="state-ok">2.23M</span> | 33.1% | 42.3% |
| Projector `256×256×64` `Sw4M` | 39.5 µs | <span class="state-ok">6.25M</span> | 32.8% | 64.0% |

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

### 真实图内实测（Tile `128×128×64`）

<div class="aside-table">

| 候选 | 真实图 FC1 | 真实图 FC2 | 4 组链路差 |
| :--- | :---: | :---: | :--- |
| **Sw1M** | 77.0 µs | 59.8 µs | 基准 |
| 3×2 | 76.4 µs | 61.5 µs | 慢 4.31 µs |
| Sw2M | 76.8 µs | 65.5 µs | 慢 3.5–5.5 µs |

</div>

FC2 孤立 Cold 需 86.0 µs，真实图因承接 FC1 热输出降至 59.8 µs；改 FC1 顺序会破坏该收益。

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

### 真实图内实测（Tile Size 与带宽）

<div class="aside-table">

| 算子与 Tile | 真实图耗时 | L2 BW% | MBU |
| :--- | :---: | :---: | :---: |
| Gate/Up `64×64×128` `Sw1N` | 39.7 µs | 21.8% | 67.3% |
| Down `64×64×64` `Sw1M` | 43.1 µs | 22.1% | 65.5% |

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

| 方案 | 真实图 / Cold | L2 Miss | L2 BW% | MBU |
| :--- | :---: | :---: | :---: | :---: |
| **原生** | **411–417 µs** | **67.84M** | 59.5% | **85.3%** |
| Sw4N | 410 µs (Cold) | 67.85M | 88.0% | 69.0% |
| Sw8N | 721 µs (Cold) | 67.85M | — | 38.7% |
| Sw1N | 1,153 µs (Cold) | 258.58M | — | 86.2% |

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

### Split-K = 1 真实图实测（首读 94.25M）

<div class="aside-table">

| 方案 | 真实图耗时 | L2 Miss | L2 BW% | MBU |
| :--- | :---: | :---: | :---: | :---: |
| 原生 cuBLAS | 723.8 µs | 170.8M | 36.5% | 84.3% |
| 256×128 Snake1N | 798.2 µs | 163.7M | 48.0% | 78.5% |
| 256×128 Sw1M | 1,188 µs* | 299.7M | — | 77.2% |

</div>

真实图中上游 `GeLU*Up` 让原生比孤立 Cold（820.7 µs）快约 97 µs，但 2D Swizzle 仍落后原生 52–104 µs/层。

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
    { id: 'sp8', label: 'Split-K=8 (真实图 521µs)', pattern: 'sw1n', splitK: 8 },
    { id: 'sp6', label: 'Split-K=6 (真实图 538µs)', pattern: 'sw1n', splitK: 6 },
    { id: 'sp3', label: 'Split-K=3 (31.4M≈L2)', pattern: 'sw1m', splitK: 3 },
    { id: 'sp1', label: 'Split-K=1 (超 L2)', pattern: 'sw1m', splitK: 1 }
  ]"
/>

::right::

### 真实 π0.5 图内逐层实测（第 8 层）

<div class="aside-table">

| Split-K | 单段 A+B | L2 Miss | 真实图耗时 |
| :--- | :---: | :---: | :---: |
| 原生 (1) | 94.3M | 170.8M | 723.8 µs |
| 3 | 31.4M | 105.5M | 594.2 µs |
| 4 | 23.6M | 95.4M | 594.9 µs |
| 6 | 15.7M | 94.5M | 537.7 µs |
| **8** | **11.8M** | **94.4M** | **521.1 µs** |

</div>

真实推理中存在上游热输入与下游归约，`Split-K = 6–8` 比 `3–4` 再快 57–74 µs/层。

::takeaway::

接入真实 π0.5 推理图后，Split-K = 6–8 每层实测降至 521–538 µs（较原生 724 µs 省 186–203 µs/层）

::footer::

<span>阶段 3 · Prefix Down Split-K 切分动画与真实图耗时</span><span>{{ $page }} / {{ $nav.total }}</span>

---

# 阶段 3 全量搜索：3,200 组扫描与真实 π0.5 推理图验证

::lead::

先枚举 14 种 Tile Size × Cluster × Split-K（1..32）× Swizzle，再将关键档位接入完整 π0.5 CUDA Graph 实测真实耗时。

::left::

<div class="summary-table">

| 方案（Tile Size · Cluster · Swizzle） | Split-K | 单段 A+B | 真实图内耗时 (第 8 层) | 较原生省时 / 层 | L2 Read Miss | L2 BW% | DRAM MBU |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 原生 cuBLASLt（256×200×64） | 1 | 94.3M | 723.8 µs | 基准 | 170.8M (1.81×) | 36.5% | 84.3% |
| CUTLASS `256×128×64` 2SM `Snake1N` | 1 | 94.3M | 798.2 µs | +74.4 µs | 163.7M (1.74×) | 48.0% | 78.5% |
| CUTLASS `256×256×64` 2SM `C2×1` `Sw4M` | 3 | 31.4M | 594.2 µs | −128.9 µs | 105.5M (1.12×) | 54.2% | 72.6% |
| CUTLASS `256×256×64` 2SM `C2×1` `Sw2N` | 4 | 23.6M | 594.9 µs | −132.1 µs | 95.4M (1.01×) | 56.5% | 66.0% |
| CUTLASS `256×256×64` 2SM `C2×1` `Sw2N` | 6 | 15.7M | 537.7 µs | −186.1 µs | 94.5M (1.00×) | 66.3% | 72.5% |
| **CUTLASS `256×256×64` 2SM `C2×1` `Sw1N`** | **8** | **11.8M** | **521.1 µs** | **−205.8 µs** | **94.4M (1.00×)** | **68.7%** | **72.0%** |
| CUTLASS `256×256×128` 2SM `C2×1` `Sw1N` | 16 | 5.9M | 540.5 µs (Cold) | — | 94.4M (1.00×) | 75.1% | 69.4% |

</div>

::takeaway::

真实推理中因上游已预热部分 A，原生从 821 降至 724 µs；Split-K = 6–8 仍在真实图内稳定快 186–206 µs/层（17 层省 3.2–3.4 ms）

::footer::

<span>阶段 3 · Prefix Down 真实推理图配对结果</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
完整 π0.5 CUDA Graph（含 Vision + Prefix 17 层 + 10 步 Action）配对结果（profile/pi05-swizzle-diagnosis-20261206/analysis/prefix-down-splitk-graph.json）：
- Split-K=3 (Sw4M)：第 0/8/16 层分别为 599.0 / 594.2 / 611.1 µs（原生 724.2 / 723.1 / 726.0 µs），动作输出 rel_l2 = 0.0034。
- Split-K=4 (Sw2N)：第 0/8/16 层分别为 593.4 / 594.9 / 590.9 µs，动作输出 rel_l2 = 0.0037。
- Split-K=6 (Sw2N)：第 0/8/16 层分别为 540.2 / 537.7 / 539.3 µs（每层省 184–187 µs），无标记整图配对中位省 4.59 ms，rel_l2 = 0.0039。
- Split-K=8 (Sw1N)：第 0/8/16 层分别为 527.0 / 521.1 / 530.0 µs（每层省 196–206 µs），无标记整图配对中位省 2.85 ms，rel_l2 = 0.0038。
-->

---

# 总结：全量主要 GEMM 的最优方案与真实推理图耗时

::lead::

汇总三类矩阵的最优 Tile Size、Swizzle / Split-K、真实 π0.5 图内耗时、L2 带宽利用率与 DRAM MBU。

::left::

<div class="summary-table">

| 分类 | 主要 GEMM | 最优配置（Tile Size + Swizzle / Split-K） | 真实图内耗时 | L2 Read Miss | L2 BW% | DRAM MBU |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 第 1 类 | Vision Patch | `256×256×64` 2SM · `Sw1M` | 20.4 µs | 2.23M (1.03×) | 33.1% | 42.3% |
| 第 1 类 | Vision FC1+GELU | `128×128×64` 1SM · `Sw1M`（保 FC2） | 77.0 µs | 11.23M (1.01×) | 60.0%* | 77.6%* |
| 第 1 类 | Vision FC2 / Projector | 原生 / `256×256×64` 2SM · `Sw4M` | 59.8 / 39.5 µs | 贴近首读 | 33–53% | 64–74% |
| 第 1 类 | Prefix Q / K | 原生 cuBLAS（工作集 5.3–15.6M） | 61.4 / 18.4 µs | 贴近首读 | 29–49% | 70–76% |
| 第 1 类 | Action Gate/Up、Down | `64×64×128` / `64×64×64` 1SM · `Sw1N`/`Sw1M` | 39.7 / 43.1 µs | 8.14 / 8.43M | 22.0% | 66.4% |
| 第 2 类 | Prefix Gate/Up | 原生 cuBLAS（留 A 3.78M，B 读一次） | 411–417 µs | 67.84M (1.00×) | 59.5% | 85.3% |
| 第 3 类 | **Prefix Down（新改进）** | **`256×256×64` 2SM · `Split-K=8/6`** | **521–538 µs**（原 724） | **94.4M (1.00×)** | **66–69%** | **72.0%** |

</div>

::takeaway::

以真实推理图内耗时为准：前两类已达最优，第 3 类 Prefix Down 经 Split-K = 6–8 改进后每层提速 26%–28%（17 层省 3.2–3.4 ms）

::footer::

<span>总结 · 全量主要 GEMM 真实推理实测指标</span><span>{{ $page }} / {{ $nav.total }}</span>
