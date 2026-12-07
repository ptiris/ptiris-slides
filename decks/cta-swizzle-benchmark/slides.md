---
theme: default
title: π0.5 CTA Swizzle 与 L2 驻留分析
titleTemplate: '%s'
info: |
  NVIDIA Thor（20 SM、32 MiB L2）在 BF16、Prefix968、H50、10 步推理配置下，
  CTA Swizzle 对 L2 驻留的影响与各主要 GEMM 的理论及实测分析。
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
exportFilename: pi05-cta-swizzle-analysis
defaults:
  layout: lecture
class: cover-page
clicks: 0
---

# π0.5 CTA Swizzle 与 L2 驻留分析

<!--
本讲分析 NVIDIA Thor（20 SM、32 MiB L2）在当前 BF16、Prefix968、H50、10 步配置下，CTA Swizzle 对 L2 驻留的实际影响。
-->

---
class: outline-page
clicks: 0
---

# Outline

::left::

<div class="outline-map" role="group" aria-label="讲解顺序">
  <ol class="outline-rows">
    <li><span class="outline-topic">扫描没有带来提升的三种情况</span><span class="outline-description">跨波重读增加、L2 读请求增加、下游变慢</span></li>
    <li><span class="outline-topic">按 32 MiB L2 划分的三类矩阵</span><span class="outline-description">A 与 B 的体积决定谁留在 L2</span></li>
    <li><span class="outline-topic">按三类顺序分析主要 GEMM</span><span class="outline-description">数据分片动画与实测 L2 结果</span></li>
    <li><span class="outline-topic">当前配置的 L2 驻留结论</span><span class="outline-description">理论最优与现状对照</span></li>
  </ol>
</div>

::footer::

<span>{{ $page }} / {{ $nav.total }}</span>

---

# 扫描 CTA Swizzle 没有带来提升的三种情况

::lead::

Thor（20 SM、32 MiB L2）上，继续扫描 CTA Swizzle 出现了三种使 L2 收益落空的情况。

::left::

<div class="case-rows" role="group" aria-label="三种导致 Swizzle 扫描没有带来收益的情况">
  <div class="case-row">
    <div class="case-row-text">
      <h3>1. 单波变小，跨波重读增加</h3>
      <p>Prefix Down <code>Sw1M</code>：<span class="tone-alert">Miss 175 → 300M</span></p>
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
      <h3>2. Miss 不变，L2 总读增加</h3>
      <p>Gate/Up <code>Sw8N</code>：<span class="tone-alert">总读 506 → 1,014M</span></p>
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
        <div class="vis-bar-row"><span>Sw4N</span><div class="vis-bar-fill" style="width: 50%; background: var(--deck-accent-light); border: 1px solid var(--deck-accent);"></div><span>506M</span></div>
        <div class="vis-bar-row"><span>Sw8N</span><div class="vis-bar-fill" style="width: 100%; background: var(--deck-alert-light); border: 1px solid var(--deck-alert);"></div><span class="tone-alert">1,014M</span></div>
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

当前各主要 GEMM 的 L2 read miss 已接近首读量，继续改 Swizzle 反而引起跨波重读、读请求翻倍或下游变慢

::footer::

<span>为什么扫描没有带来提升</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
1. Prefix Down 改用 Sw1M 后，单波峰值虽从 50.25 降至 42.25 MiB，但每波仍超 32 MiB，A 被反复挤出，L2 read miss 从 175 增至 300/311 MiB，Tensor Core 活跃度从 31.7% 降至 19.0%。
2. Prefix Gate/Up 改用 Sw8N 后，实际为 4 的 M 轴被补到 8，工作 ID 从 256 增至 512，L2 read miss 持平（67.85 MiB），L2 总读从 506 增至 1,014 MiB。
3. Vision FC1 改用 3×2 后，改变 6.30 MiB 输出 C 的写回顺序，采样三层紧邻的 FC2 各慢 1.1–1.6 µs，同地址 4 组 FC1→FC2 链路合计慢 4.31 µs。
-->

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
    <div class="regime-meta tone-warm">N 优先：只留一半 A，避免挤出</div>
  </div>
</div>

::takeaway::

选 M 优先还是 N 优先，取决于哪一块输入分片能稳定留在 32 MiB L2 中跨波复用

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

| 算子与当前配置 | 首读 A+B | 实测 Cold Miss | 换向同地址差 |
| :--- | :---: | :---: | :---: |
| Patch `Sw1M` | 2.17M | <span class="state-ok">2.23M</span> | `Sw1N`: +0.006 µs |
| Projector `Sw4M` | 6.19M | <span class="state-ok">6.25M</span> | `Sw2N/3N`: +0.26 / +0.50 µs |

</div>

::right::

### 驻留结论

Patch 仅 2 波，A、B 全程留在 L2。

Projector 的 `grid_M = 3 < 4`，`Sw4M` 等价于 M 直扫：留住 1.69M 的 A，跨波 B 重读最低（6.75M）。

::takeaway::

两算子 Cold L2 miss 已贴近首读量，当前 Sw1M 与 Sw4M 已获得良好 L2 驻留

::footer::

<span>第 1 类（A+B+C &lt; 32M）· Vision Patch &amp; Projector</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
Patch：768×1152×592，2SM、256×256×64、cluster 2×1、Grid 3×5。
Projector：768×2048×1152，2SM、256×256×64、cluster 2×2、Grid 3×4；Sw1M 与 Sw4M 生成相同的逻辑顺序。
-->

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

### 实测对比

<div class="aside-table">

| 候选 | Cold Miss | L2 总读 | FC1→FC2 |
| :--- | :---: | :---: | :--- |
| **Sw1M** | 11.23M | 83.77M | 基准 |
| 3×2 | 11.23M | 84.78M | 慢 4.31 µs |
| Sw2M | 11.23M | 84.91M | FC2 慢 3.5–4.4 µs |

</div>

`A+B` 首读 11.15M；`Sw1M` 已触底且不扰乱下游 FC2。

::takeaway::

Sw1M 让全部 A 留在 L2、每列 B 连续读完且不影响下游 FC2，当前已是最佳 L2 驻留

::footer::

<span>第 1 类（A+B+C &lt; 32M）· Vision FC1+GELU</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
1SM、128×128×64、5 stages、cluster 1×2。grid_M=6 < 10，因此 Sw1M 每波覆盖全部 6 行 A (1.69M)，顺序消费 2–3 列 B，单波峰值 3.375 MiB。3×2 虽将固定分组峰值压至 3.094 MiB，但滑动 10-cluster 最大值仍为 3.375 MiB，且改变 C 写回顺序拖慢 FC2。
-->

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

### 实测对比

<div class="aside-table">

| 算子 | 首读 A+B | 实测 Miss | 换向时差 |
| :--- | :---: | :---: | :---: |
| Gate/Up | 8.10M | 8.135M | +0.001 µs |
| Down | 8.39M | 8.428M | +0.011 µs |

</div>

`rows = 1`，对调 raster 不改变逻辑访存顺序与 L2 计数。

::takeaway::

M 方向只有 1 个 cluster 时，对调方向没有新的 L2 复用，当前 Miss 已贴近首读量

::footer::

<span>第 1 类（A+B+C &lt; 32M）· Action Gate/Up &amp; Down</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
Action Gate/Up：50×4096×1024，1SM、64×64×128、cluster 1×2、Sw1N（Cold 39.9 vs 42.9 µs）。
Action Down：50×1024×4096，1SM、64×64×64、cluster 1×2、Sw1M（仅 16 CTA，1 波完成）。
-->

---

# 第 1 类：其余原生 GEMM 的工作集均小于 32 MiB

::lead::

其余 Vision、Prefix 与 Action 算子总工作集在 0.16–17.45 MiB，全部能留在 32 MiB L2 中。

::left::

<div class="summary-table">

| GEMM 算子 | Shape (M×N×K) | 总工作集 / L2 | 实测结果 |
| :--- | :--- | :---: | :--- |
| Vision FC2 | `768×1152×4304` | 17.45M (55%) | A 直接承接 FC1 热输出；CUTLASS 慢 0.54–0.68 ms |
| Vision Packed QKV | `768×3456×1152` | 14.34M (45%) | 比分开投影省 0.247 ms，快于 CUTLASS 0.084 ms |
| Vision O | `768×1152×1152` | 5.91M (18%) | CUTLASS 替换慢 23–110 µs |
| Prefix Q / O | `968×2048×2048` | 15.56M (49%) | Cold Miss 11.83 ≈ 11.78M；Warm 原生 49.3 vs 50.3 µs |
| Prefix K / V | `968×256×2048` | 5.25M (16%) | CUTLASS 替换整图差值跨零 |
| Action QKV / O | `50×2560×1024` 等 | 4.29–5.34M | 3 组 CUTLASS 配置均无稳定整图优势 |
| Action QKᵀ/AV、In/Out | `400×1024×256` 等 | 0.16–1.48M | 原生 Warm 8.0–8.2 µs，Cold 6.1–6.8 µs 领先 |

</div>

::takeaway::

第 1 类其余算子全部落在 32 MiB L2 内，原生路径已充分驻留且耗时更低

::footer::

<span>第 1 类（A+B+C &lt; 32M）· 其余原生 GEMM</span><span>{{ $page }} / {{ $nav.total }}</span>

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

### 实测对比（首读 67.78M）

<div class="aside-table">

| 方案 | Cold Miss | L2 总读 | Cold |
| :--- | :---: | :---: | :---: |
| **原生** | **67.84M** | **372.8M** | **401 µs** |
| Sw4N | 67.85M | 505.7M | 410 µs |
| Sw1N | 258.58M | 508.0M | 1,153 µs |
| Sw8N | 67.85M | 1,014.5M | 721 µs |

</div>

M 优先让 A 留 L2；原生同 Miss 下总读少 133M。

::takeaway::

Prefix Gate/Up 需要让小 A 留在 L2、避免重读 64M 的 B；原生路径在同 Miss 下 L2 总读更少

::footer::

<span>第 2 类（A ≪ 32M，B &gt; 32M）· Prefix Gate/Up</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
Sw4N 与 Sw1M 每波保留全部 4 行 A (3.78M)，让每列 1 MiB 的 B 被 4 个 M cluster 连续消费完再换列，Miss 67.85 MiB 贴近首读下限 67.78 MiB。Sw1N 固定 1 行 A 扫完 64M 的 B，B 被重复冲刷 4 遍，Miss 暴增至 258.58 MiB。Sw8N 将 M=4 补到 8 导致 L2 总读翻倍至 1,014 MiB。
-->

---

# 第 3 类：Prefix Down 每次只能让一半 A 留在 L2

::lead::

Shape 968×2048×16384（17 次/请求），A = 30.25M（占 L2 95%），B = 64M；Grid 2×16（5 clusters/wave）。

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

### 实测对比

<div class="aside-table">

| 方案 | Cold Miss | L2 总读 | 表现 |
| :--- | :---: | :---: | :--- |
| **原生** | **170.8M** | **433.3M** | 真实图最快 |
| Snake1N | 163.7M | 638.0M | Cold 627 µs |
| Sw1N | 175.0M | 637.0M | TC 31.7% |
| Sw1M | 300.0M | 620.1M | TC 20.4% |

</div>

`Sw1M` 每波超 32M 挤出 A；原生总读少 205M，采样三层快 51–103 µs。

::takeaway::

A 接近 32 MiB 时必须沿 N 优先只留一半 A 在 L2；原生路径因 L2 总读更低而在真实图中胜出

::footer::

<span>第 3 类（A ≈ 32M，B &gt; 32M）· Prefix Down</span><span>{{ $page }} / {{ $nav.total }}</span>

<!--
CUTLASS G2-cold：2SM、256×128×64、9 stages、cluster 4×1，共 7 waves。
Sw1N 前三波只用 1 条 A 行带 (16M = L2 一半)，留出空间给 B；Snake1N 在切到 A1 时反向扫 N，继续命中刚用完的末尾 B 列带，将 Miss 压至 163.7M。但原生 L2 总读仅 433.3M，在真实上游链路中显著更快。
-->

---

# 总结：各主要 GEMM 的理论最优 Swizzle 与当前 L2 驻留

::lead::

按三类矩阵规模汇总理论最优 Swizzle、当前配置与实测 L2 驻留结论。

::left::

<div class="summary-table">

| 分类 | 主要 GEMM | 理论最优 Swizzle | 当前配置 | 实测 L2 Miss / 驻留结论 |
| :--- | :--- | :--- | :--- | :--- |
| 第 1 类 | Vision Patch | 任意紧凑（3.85M 全留 L2） | `Sw1M` | <span class="tone-ok">良好</span> · Miss 2.23 ≈ 2.17M |
| 第 1 类 | Vision FC1+GELU | M 优先（留 A 1.69M，保 FC2） | `Sw1M` | <span class="tone-ok">良好</span> · Miss 11.23 ≈ 11.15M |
| 第 1 类 | Vision Projector | M 优先（留 A 1.69M，少重读 B） | `Sw4M` | <span class="tone-ok">良好</span> · Miss 6.25 ≈ 6.19M |
| 第 1 类 | Action Gate/Up、Down | M 仅 1 cluster，两方向等价 | `Sw1N` / `Sw1M` | <span class="tone-ok">良好</span> · Miss 8.14 / 8.43M |
| 第 1 类 | 其余原生 GEMM | 原生路径（工作集 ≤ 17.5M） | 原生 cuBLAS | <span class="tone-ok">良好</span> · 全部留在 32M L2 内 |
| 第 2 类 | Prefix Gate/Up | M 优先（留 A 3.78M，B 读一次） | 原生 cuBLAS | <span class="tone-ok">良好</span> · Miss 67.84M，总读省 133M |
| 第 3 类 | Prefix Down | N 优先蛇形（留一半 A 16M） | 原生 cuBLAS | <span class="tone-ok">当前最优</span> · 总读 433 vs 638M |

</div>

::takeaway::

当前配置在所有主要 GEMM 上均已实现良好的 L2 驻留，继续调整 CTA Swizzle 已没有明显收益空间

::footer::

<span>总结 · 理论最优与当前 L2 驻留对照</span><span>{{ $page }} / {{ $nav.total }}</span>
