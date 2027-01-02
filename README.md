# Discrete Algebraic Cosmology & Particle Architecture
(直交射影と単項イデアル・有限コクセター群による離散数理物理アーキテクチャ)

> **Reader's Note / お読みいただく方へ：**  
> This repository presents an independent, non-peer-reviewed conceptual framework shared openly for researchers and enthusiasts. AI tools were used to assist with drafting, structuring, and documentation. Please read and evaluate all claims, derivations, and code critically and independently.  
> 本リポジトリは、研究者・愛好家向けにオープンに公開している独立した未査読の概念的フレームワークです。文章の作成・構造化・文書化にはAIツールを活用しています。すべての主張・導出・コードについては、ご自身の目で慎重かつ批判的にご検討ください。

> **研究手法と検証体制について / Note on Methodology & AI-Assisted Verification:**
> 本理論の核心的着想・公理系・宇宙論的枠組み（単項イデアルによる直交射影   $P_1 + P_2 = 1$  、離散周期  $C_{10}$  に基づく位相折り畳みと再展開サイクル等）はすべて著者（Moriaki Mizuno）の独創によるものです。その上で、各命題の代数的整合性の点検、Pythonによる離散座標・群論シミュレーションの実装、図式化、および日英バイリンガル文書化のプロセスにおいて、AI（Gemini）による考察サポートおよび数値検証を活用しています。
>
> All core theoretical concepts, axioms, and the overarching cosmological framework presented in this work—including orthogonal projection via principal ideals ($P_1 + P_2 = 1$) and the bidirectional Phase Folding/Unfolding cycle governed by discrete period $C_{10}$—are the original work of the author (Moriaki Mizuno / MU-300). Throughout the development process, AI (Gemini) was utilized as a collaborative analytical and verification assistant for checking algebraic consistency, implementing Python numerical/group-theoretic simulations, generating diagrams, and standardizing bilingual documentation.
## Why Start with "Rethinking the Equivalence Principle," "Discreteness," and "No Origin"? / なぜ「等価原理の見直し」「離散」「原点なし」から始めるのか

High school physics contains three subtle sleights of hand at its starting line:
1. **Ignoring mass, then installing "gravity" as the cause:** Although heavy and light objects fall identically, $m\ddot{y} = -mg$ introduces mass $m$ on both sides only to cancel it out.
2. **Assuming continuity ($\int$) when every observation is discrete ($t_1, t_2, \dots$):** The smooth integral limit is a computational convenience, not what we actually observe.
3. **Leaving the coordinate origin undecided:** Measuring the "distance from past $t_1$ to present $t_2$" depends entirely on whether the origin sits on the Earth, the Sun, or the galactic center—a label assigned to the observation window $P_1$.

In **Principal Ideal Cosmology**, all phenomena are described without an absolute origin or continuous accumulation, purely as discrete frame-by-frame handovers ($\theta_{k+1} = \theta_k + \delta_k$) under $P_1 + P_2 = 1$ and cyclic frame rates $C_n$.

中学・高校の物理教育は、出発点に3つの大きなすり替えを含んでいます。
1. **質量を無視したのに、あとから「引力」を原因に据える矛盾：** 重い物も軽い物も同じように落ちるにもかかわらず、運動方程式 $m\ddot{y} = -mg$ でわざわざ両辺に質量 $m$ を導入してから消去しています。
2. **観測は離散（ $t_1, t_2, \dots$）なのに、「積分（連続）」を正とする錯覚：** 滑らかな連続極限（ $\int$）は計算上の便宜であって、観測そのものではありません。
3. **「過去の $t_1$ から今の $t_2$ までの距離」を測る前に、座標の原点を決めていない矛盾：** 地球・太陽・銀河中心のどこを原点に取るかで同じ移動距離が全く変わるように、原点選びは観測窓 $P_1$ へのラベル貼りにすぎません。
## Anticipating Standard Objections / 想定される標準物理学からの反論と本理論の立場

### Objection 1: "General Relativity already eliminated gravitational force."
**Standard View:** Mass *m* cancels out as a consequence of the equivalence principle (*m*ᵢ = *m*₉), and General Relativity (GR) already replaces gravitational "force" with spacetime curvature. Isn't this critique aimed only at Newtonian simplifications?
* **Our Stance:** We acknowledge that GR replaced gravitational "force" with geometry. However, GR still presupposes a continuous spacetime manifold (metric *g*ₘᵥ) and a stress-energy tensor (*T*ₘᵥ) encoding mass-energy distribution.
* **Difference:** Principal Ideal Cosmology assumes neither continuous spacetime nor a metric. It derives the same structural observables (such as light deflection and Mercury's perihelion shift) purely from orthogonal projection (P₁ + P₂ = 1) and discrete frame handovers.

**反論1：「一般相対性理論はすでに重力を幾何学化している」**
* **想定される反論：** 質量 *m* が消えるのは等価原理（慣性質量＝重力質量）の帰結であり、一般相対性理論（GR）はすでに重力を「力」ではなく「時空の曲率」として扱っている。批判は高校物理（ニュートン力学）の教育的簡略化にしか当てはまらないのではないか。
* **本理論の立場：** GRが「引力」を幾何学に置き換えた点は認めます。しかしGRも依然として「連続的な時空多様体（計量 *g*ₘᵥ）」と「エネルギー運動量テンソル（質量・エネルギー分布 *T*ₘᵥ）」を前提としています。
* **本理論の差別化：** 本体系は時空の連続性や計量すら仮定せず、純粋な直交射影（P₁ + P₂ = 1）と離散更新だけで同じ構造的観測量（光の偏向や水星の近日点移動など）を導く点が決定的に異なります。

### Objection 2: "Continuous calculus is a valid macroscopic limit."
**Standard View:** Even if observations are discrete at micro scales, taking the continuum limit (Δ*t* → 0) is mathematically justified and extraordinarily accurate macroscopically. Why discard integration?
* **Our Stance:** We do not deny the practical power of continuous approximations in engineering and macroscopic physics. However, placing infinitesimals and continua at the foundation incurs severe costs: UV divergences (infinities) in quantum gravity and the conceptual gap between discrete observation and continuous time evolution (the measurement problem).
* **Difference:** By founding the framework directly on finite discrete steps governed by the cyclic group Cₙ (θₖ₊₁ = θₖ + δₖ), divergences and the continuous–discrete gap are avoided by construction.

**反論2：「微積分は有効なマクロ近似である」**
* **想定される反論：** ミクロな観測が離散的であっても、マクロなスケールで微積分（連続近似 Δ*t* → 0）を使うことは数学的に正当化されており、圧倒的な精度を出している。なぜわざわざ積分を捨てるのか。
* **本理論の立場：** 連続近似が工学やマクロ物理で極めて有効であることは否定しません。しかし無限小や連続体を基礎に置く代償として、量子重力における「発散（無限大の困難）」や、離散的な観測と連続的な時間発展の断絶（観測問題）が生じています。
* **本理論の差別化：** 最初から巡回群 Cₙ に基づく有限の離散ステップ（θₖ₊₁ = θₖ + δₖ）を基礎に置くことで、発散や連続・離散のギャップを原理的に回避します。

### Objection 3: "Coordinate invariance already solves the origin problem."
**Standard View:** The fact that distances depend on the choice of origin is already resolved by translational symmetry and general covariance—physical laws are written independently of coordinate choices.
* **Our Stance:** General covariance guarantees that the *form* of an equation stays invariant when transforming from coordinate system A to B, yet it still presupposes that a global coordinate chart (a map) can be laid down beforehand.
* **Difference:** An actual observer never accesses a global map of the universe, only the partition between their observation window (P₁) and its complement (P₂) under P₁ + P₂ = 1. Rather than saying "any origin may be chosen," this framework defines no global coordinates or origin at all, describing dynamics solely through local frame-to-frame handovers.
* **See also (Metric-free vantage points):** This framework provides [Cn-Rotation-Root-Visualizer](https://github.com/MU-300/Cn-Rotation-Root-Visualizer), an interactive browser visualization of discrete Cₙ rotations and metric-free observation points (D₄ triality folding and G₂ dual-hexagon cutouts) without a fixed coordinate origin.

**反論3：「座標不変性によって原点の問題は解決済みである」**
* **想定される反論：** どこを原点に取るかで距離が変わることは、現代物理学では並進対称性や一般共変性（座標変換に対する不変性）として解決済みであり、物理法則は座標の選び方に依らない形で書かれている。
* **本理論の立場：** 従来の相対論は「座標系Aから座標系Bへ変換しても法則の形が変わらない」ことを保証しますが、そもそも「大域的な座標系（地図）を事前に張れること」自体を前提としています。
* **本理論の差別化：** 実際の観測者がアクセスできるのは全宇宙の座標地図ではなく、自身の「観測窓 P₁」と「それ以外 P₂」の切り分け（P₁ + P₂ = 1）だけです。「任意の原点を選んでよい（座標共変性）」のではなく、最初から大域的な座標や原点を定義せず、局所的なフレーム間の引き継ぎ（handover）のみで記述します。
* **関連リポジトリ（計量なしの観測点）：** 本体系は固定された座標原点を使わずに、離散フレーム Cₙ 回転と計量なしの観測点（D₄ トライアリティ畳み込み・G₂ 二重六角形切り出し）をブラウザ上で確認できる実装は [Cn-Rotation-Root-Visualizer](https://github.com/MU-300/Cn-Rotation-Root-Visualizer) を参照してください。

**Building on this stance, Principal Ideal Cosmology describes all phenomena without an absolute origin or continuous accumulation, purely as discrete frame-by-frame handovers (θₖ₊₁ = θₖ + δₖ) under P₁ + P₂ = 1 and cyclic frame rates Cₙ. The tree below provides the overarching structural map from the octonionic foundation to phenomenological observables, serving as a guide to the subsequent sections.**
<br>**以上の立場を踏まえ、単項イデアル宇宙論（Principal Ideal Cosmology）では、絶対的な原点や過去の蓄積を前提とせず、P₁ + P₂ = 1 と巡回群 Cₙ に基づく毎フレームの離散的な引き継ぎ（θₖ₊₁ = θₖ + δₖ）としてすべての現象を統一的に記述します。以下のツリー図は、八元数の土台から現象側の観測までを一望する全体構造であり、以降の内容を読むための見取り図となります。**

## Architecture Tree / 全体構造

```text
[Global Skeletal Structure]
Octonionic Integer System: 0-integers (Octavians / E₈ Gosset Lattice, 240 vertices)
│
├── Orthogonal Projection & Decomposition (P₁ + P₂ = 1, P₁P₂ = 0)
│
├── [P₁ Side] 600-cell H₄ (120 vertices / Base scale × 1)
│   └── 24-cell [F₄ / D₄] × 5 sets
│
└── [P₂ Side] 600-cell H₄ (120 vertices / Golden ratio scale × φ)
    └── 24-cell [F₄ / D₄] × 5 sets

        │
        ▼ [Axis] Common hinge unifying both sides (P₁ / P₂)
        D₄ (Triality: symmetry axis folding three directions equally)
        │
        ▼ [Observation Point] Metric-free cutout window (Cn-Rotation-Root-Visualizer)
        G₂ (30°-offset double hexagon: minimal window where phase difference appears purely via angle / origin via octonionic automorphism Aut(𝕆))
        │
        ▼ [Phenomenological Side] Projection descent & discrete Cₙ convergence (Cn-Slit-Scattering-Visualizer, etc.)
        ├── P₁ Only (1-Node / Spatial Side)
        │   └── Single-slit diffraction (convergence to sinc²), classical / 1-node bound |S| ≤ 2
        │
        ├── P₁ & P₂ Interference (2-Node / Correlation Side)
        │   └── Projection descent of interference; CHSH violation via phase coherence (2 < |S| ≤ 2√2)
        │
        └── F₄ → A₄ (Structure Side)
            └── Landing in phenomenal structure (5-fold symmetry, matter / molecular structure, etc.)

【全体骨格構造】
八元数の整数系: 0-integers（オクタヴィアン / E₈ ゴセット格子・240個）
│
├── 直交射影・分解 (P₁ + P₂ = 1, P₁P₂ = 0)
│
├── [P₁ 側] 正600胞体 H₄（120頂点 / 基準スケール × 1）
│   └── 24-cell [F₄ / D₄] × 5 組み
│
└── [P₂ 側] 正600胞体 H₄（120頂点 / 黄金比スケール × φ）
    └── 24-cell [F₄ / D₄] × 5 組み

        │
        ▼ 【軸】両側（P₁ / P₂）を束ねる共通の蝶番
        D₄（トライアリティ：3方向を対等に折り畳む対称軸）
        │
        ▼ 【観測点】 計量なしの切り出し窓 (Cn-Rotation-Root-Visualizer)
        G₂ (30°ずれた二重六角形：位相差が角度だけで現れる最小の窓 / 八元数の自己同型Aut(𝕆)による起点)
        │
        ▼ 【現象側】射影降下と離散フレーム Cₙ の収束（Cn-Slit-Scattering-Visualizer 等）
        ├── P₁ 単独（1ノード / 空間側）
        │   └── 単スリット回折（sinc² 型への収束）、古典／1ノード上限 |S| ≤ 2
        │
        ├── P₁ と P₂ の干渉（2ノード / 相関側）
        │   └── 干渉の射影降下、位相コヒーレンスによる CHSH 破れ（2 < |S| ≤ 2√2）
        │
        └── F₄ → A₄（構造側）
            └── 現象としての構造（5回対称・物質／分子構造等）への着地
```

>### Contact & Inquiries / お問い合わせについて
>Please use **GitHub Issues** in the relevant repository for any questions, feedback, or technical discussions. Private email inquiries and individual support requests are not accepted.

>各リポジトリに関するご質問・ご意見・技術的な議論は、該当リポジトリの **GitHub Issues** をご利用ください。個人メールへのご質問や個別サポートはお断りしております。

### Digital Monograph (Jupyter Book) / デジタル書籍（単項イデアルによる数理モデル宇宙論）

***[Read the English Edition: *Principal Ideal Cosmology*](https://mu-300.github.io/Principal-Ideal-Cosmology-EN/)**
  *(Full online monograph covering orthogonal projection P₁ + P₂ = 1, Coxeter lattices, Hopf bundles, and discrete cyclic rotation Cₙ)*
* **[日本語版を読む：『単項イデアルによる数理モデル宇宙論』](https://mu-300.github.io/Principal-Ideal-Cosmology/)**
  *（直交分解 P₁ + P₂ = 1 ・コクセター格子・ホップ束・離散周期 Cₙ による宇宙論の体系書）*

### Interactive 4D Visualizer / 4次元正24胞体・正600胞体インタラクティブモデル
* **[▶ 24-Cell (16 + 8) C_n Rotation Visualizer](https://mu-300.github.io/MU-300/24cell_cn_rotation.html)**
  <br><i>(Interactive 4D projection of the 24-cell decomposing into 8 pure integer units $`Q_8`$ and 16 half-integer units, with chiral isoclinic rotation controls)</i>

* **[▶ Launch 600-Cell (24 + 96) C_n Rotation Visualizer](https://mu-300.github.io/MU-300/600cell_c_n_rotation.html)**
  <br><i>(Discrete cyclic rotation  $C_n$  of the 600-cell ( $H_4$ ), showing 24 Hurwitz units and 96 golden-ratio Icosian vertices with left/right isoclinic actions)</i>


### Foundational Projection Pipeline ($S^7 \to S^3 \to S^2$) / 非空間的射影の3層アニメーション白書

* **[▶ Explore the Non-Spatial Projection Pipeline (S⁷ → S³ → S²) & 3-Layer Cyclic Animations](https://github.com/MU-300/Non-Spatial-Projection-S3-S2-Geometry)** <i>
<br>(Eliminating naive spatial realism via Hurwitz closure: $S^7$ non-associative drive source in $K=0$ affine $\tilde{E}_8$, $S^3$ associative crystalline gear, and Hopf base $S^2$ rendering $2+1=3\mathrm{D}$ space / フルヴィッツの閉包により空間的実在を排除し、 $S^7$  駆動源 $\to S^3$ 結晶歯車 $\to S^2$ 観測者の座から3次元連続巡回アニメーション白書)</i>
> **Note on "Gear Ratio" & Drive Source (ギア比・駆動源の定義注記):**
> The ratios shown in the animations are analogous to the **coaxial gear ratio of a clock's second, minute, and hour hands**—not separate-axis mechanical overdrive. They represent **single-clock division** relative to a shared discrete clock ($C_{120}$) and the resulting **max remainder** (quantization residue under $P_1 + P_2 = 1$), driven without physical time or speed. The inner $C_n$ fiber is a discrete cyclic group ($g^n = 1$), distinct from the continuous $U(1)/S^1$ of physics.
> (※ ここでいう「ギア比」は自転車のような別軸の増速ではなく、時計の秒針・分針・時針のような **同軸の単一クロック分周**です。共通の離散クロック $C_{120}$ に対する分周と **最大剰余**（ $P_1+P_2=1$ における量子化誤差の上限）を表し、物理的な時間・速さは含みません。また内輪の $C_n$ は有限巡回群（ $g^n=1$）であり、物理学の連続的な $U(1)/S^1$ とは異なります。)

> **Note on "Gear Ratio" & Drive Source (ギア比・駆動源の定義注記):**
> *(※ すでに配置されている現在の注記ブロックをそのまま維持)*

* ▶ **[Explore Discrete Cₙ Division & Max Remainder Visualizers (4 Interactive Models)](リンク先URL)**
  *(Companion suite to the 3-layer projection animations above: inspecting 2T/2I/Assoc. correspondence, Affine E₈/D₄ triality, Zero-Seat S¹ synchronization, and C₁₂₀ single-clock division with Max Remainder / 上記3層アニメーションの検証・補足版：単一クロック分周と「最大剰余（量子化精度）」を調べる4つのインタラクティブ・ビジュアライザー)*

### Empirical Quotient Space Model ($W / W_J$) / 実物鏡映と剰余空間の創発モデル

* **[▶ Explore Discrete Reflection Geometry & Quotient Space Emergence (W / W_J)](https://github.com/MU-300/Discrete-Reflection-Quotient-Space)** <i>
<br>(Physical $B_3$ trihedral mirror verification of orthogonal projection $P_1 + P_2 = 1$, unifying local asymmetry with global symmetry and simultaneous particle–galaxy emergence from a single dimensionless reflection space / 直交射影と実物 $B_3$ 三角錐ミラーによる剰余空間 $W / W_J$ の検証。局所的非対称性と大域的対称性の反転、および単一鏡映空間からの粒子・銀河の同時創発モデル)</i>

### Structural Singularity Avoidance / 構造的な特異点回避
Rather than presenting empirical claims or ad hoc quantum corrections, this framework addresses singularity avoidance purely as **mathematical consistency**: under orthogonal projection ($P_1 + P_2 = 1$) and the discrete cyclic group $C_n$, divergences do not structurally arise. The boundary state $(P_1, P_2) = (0, 1)$ is not a terminal singularity, but a cyclic refolding point initiating the next period.

本体系における特異点回避（`singularity-avoidance`）は、観測で証明された事実や後付けの量子補正としてではなく、 **「直交射影（ $P_1 + P_2 = 1$ ）と巡回群 $C_n$ のもとで発散を構造的に生じさせない、数理的な一貫性」** として位置づけられる。境界状態 $(P_1, P_2) = (0, 1)$ は終端の特異点ではなく、次の周期を立ち上げる巡回的な折り返し点である。

### Observation Point of the Framework / 体系の観測点

In this metric-free architecture, an "observation point" is not a spatial coordinate (x, y, z, t), but the non-metric holographic projection rule itself—choosing which symmetry cross-section of H_4 to illuminate as the $P_1$ window ($P_1 + P_2 = 1,\; P_1P_2 = 0,\; P_1^2 = P_1$). See [Cn-Rotation-Root-Visualizer](https://github.com/MU-300/Cn-Rotation-Root-Visualizer) for the interactive $D_4$ (source) and $G_2$ (minimal-limit) cutouts.

計量を排した本体系において、「観測点」は空間座標 $(x, y, z, t)$ の一点ではなく、全体構造（ $H_4$）からどの対称断面を  $P_1$ の窓として選択するか（ $P_1 + P_2 = 1,\; P_1P_2 = 0,\; P_1^2 = P_1$）という非計量・ホログラフィ的射影ルールそのものである。源泉の切断面（ $D_4$）と最小極限の影（ $G_2$）による視覚化は [Cn-Rotation-Root-Visualizer](https://github.com/MU-300/Cn-Rotation-Root-Visualizer) を参照。

---
## Scope & Axiomatic Boundaries / 適用範囲および公理的境界
### 0. Axiom of the Zero Seat (ゼロ座の公理)

The minimal structure of existence is defined solely by complementary orthogonal projections of the whole  $1$ and the duality of  0: $P_1 + P_2 + 0 = 1 + 0$ and $P_1 P_2 = 0$. Here,  0 is not quantitative nothingness, but the **Zero Seat** acting simultaneously as an **additive margin** (preserving the completeness of $1$ without interference) and a **multiplicative severance** (forbidding overlap between $P_1$ and $P_2$, driving structural rounding, and yielding idempotence $P_1^2 = P_1$). Under the discrete cyclic frame rate $C_n$, transitions $P_1 U_n P_1$ rely on additive $0$ as the invariant center and multiplicative $0$ as a shutter between frames.

存在の最小構造は、全体  $1$ に対する相補的な直交射影と「 $0$」の二重性——すなわち $P_1 + P_2 + 0 = 1 + 0$ および $P_1 P_2 = 0$——のみによって定義される。ここでの「 $0$」は量的な「無」ではなく、全体の完全性 $1$ を非干渉に保つ **加法的余白（背景）** と、 $P_1$ と $P_2$ の交わりを禁じて不要な自由度を丸め込み、べき等性 $P_1^2 = P_1$ を導く **乗法的断絶（境界）** という2つの役割を同時に担う **ゼロ座（The Zero Seat）** で ある。離散フレームレート $C_n$ における遷移 $P_1 U_n P_1$ では、加法的 $0$ が不動の中心、乗法的 $0$ がフレーム間の混線を防ぐシャッターとして機能する。

### 0.5. Axiom of Metric-Free Observation (非計量観測の公理)

In a metric world, locating an observer's position produces endless indeterminacy. Within this metric-free framework, there is no coordinate label called a "vantage point"; there is only observation itself—the discrete cut on the Hopf fibration where excess degrees of freedom ($P_2$) undergo apoptosis and are rounded into $P_1$. What appears as an "observer's position" is merely a relative hierarchy inferred after the cut, while the framework itself remains open by refusing to close into determinism. In the language of *Principal Ideal Cosmology*, what is perceived as "determinism" is a perspective focused on the orderly shadow (cross-section) in $P_1$ remaining after excess degrees of freedom in $P_2$ have been cleared through apoptosis. When those separated degrees of freedom recede into the background, the structured pattern left at hand emerges as the entirety of the world.

計量の世界から見れば、観測者の位置を特定しようとすること自体が果てしない未確定性を生み続ける。非計量の本体系には「立ち位置」という座標上のラベルは存在せず、あるのはただ観測という行為——Hopf ファイブレーション上の離散位相において、余剰な自由度（ $P_2$）をアポトーシスさせ、像を $P_1$ 側へ丸め込む切断そのもの——だけである。「立ち位置」とはその切断の後に相対的に読み取られる階層にすぎず、この非閉包性こそが体系が閉じた決定論に終わることを防いでいる。*Principal Ideal Cosmology* の言葉で言い換えるなら、「決定論」と捉えられるものは、 $P_2$ 側の余剰な自由度がアポトーシスによって消去されたあとに残る、 $P_1$ 側の整った影（断面）に焦点を当てた見方である。切り離された自由度が背景へと退くとき、手元に残った秩序あるパターンが世界の全体像として立ち現れる。

### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ( $`C_n`$) and orthogonal projection ( $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート $`C_n `$ における離散回転および直交射影（ $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$ ）――は、**物理単位や連続時空の計量を一切排除した純粋な無次元構造** の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly**out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の**適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
***Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ( $`P_1`$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $`P_1`$ への回収比率、およびルート系の分割構造）
***Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $`P_2 `$ and discrete interference/cancellation patterns under $` C_n`$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $`P_2 `$ への排出条件、および $` C_n`$ サンプリング下における離散干渉・相殺パターン）
***Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

### Why "Principal Ideal Cosmology"? — Rising of a Mapping and the  $C_n$  Frame Rate
### なぜ「単項イデアルの宇宙論」なのか — 写像の立ち上がりと  $C_n$  フレームレート

Conventional physical theories typically begin by presupposing continuous spacetime and external metrics (rulers and clocks). In contrast, **Principal Ideal Cosmology** starts from **principal-ideal stillness**—a state in which only a single reference generator ($1$ or $u$) stands. By taking a single generator as the point of departure, the framework avoids introducing external metrics or continuous time and connects an unbroken path: **rising of a mapping → triality → $C_n$ frame rate → pre-holographic projection**.

多くの物理理論は、最初から連続的な時空や計量（定規・時計）を前提として出発します。これに対し本フレームワーク（『単項イデアルの宇宙論 / Principal Ideal Cosmology』）は、 **単項イデアルの静止（基準となる1つの生成元 $1$ や $u$ だけが立っている状態）** を出発点に置きます。「単項（ただ1つの生成元・関係）」を起点とするからこそ、後付けの計量や連続時間を排除したまま、 **「写像の立ち上がり → トリアリティ → $C_n$ フレームレート → ホログラフィの原型」** という1本の筋道がすべて繋がります。

1. **Prior to Emergence / 立ち上がり前（単項の静止）**
   The initial state consists solely of a single reference generator ( $1$ or $u$ ) standing as a principal ideal. At this stage, neither change nor time exists.
   最初の状態は、基準となる1つの元（生成元  $1$  や  $u$ ）が単項イデアルとして静かに立っているだけの状態です。ここにはまだ「変化」も「時間」も存在しません。

2. **Rising of a Mapping / 写像の立ち上がり（数学的動力の起点）**
   Once a second element $u$ stands alongside the reference $1$ and two reflections compose, a transformation mapping intrinsically rises: $B_u(x) = uxu$ (alongside $L_u, R_u$). This constitutes a purely mathematical "origin of dynamics" without introducing external metrics, forces, or energy. Within the 8-dimensional octonionic triality symmetry, the three actions $L_u, R_u, B_u$ (corresponding to the 8-dimensional vector and two spinor representations in the language of  $\mathrm{SO}_8/\mathrm{Spin}_8$ ) naturally form a closed driving structure in which they can interchange symmetrically on the same space.
   基準の元 $1$ に対してもう1つの元 $u$ が立ち、2つの鏡映が合成される瞬間、 $B_u(x) = uxu$ （あるいは  $L_u, R_u$ ）という **写像（変換操作）が立ち上がります** 。これが、外部の計量やエネルギーを一切持ち込まない、純粋に数学的な「動力（変換の起点）」です。8次元（八元数  $\mathbb{O}$ ）特有のトリアリティ対称性のもとでは、 $L_u, R_u, B_u$  の3つの作用（ $\mathrm{SO}_8 ／ \mathrm{Spin}_8$  の言語でいえば、8次元ベクトルと2つのスピノルに相当）が同じ器の上で対等に入れ替わる、閉じた駆動構造へと自然に接続します。

3. **Emergence of the $C_n$ Frame Rate / $C_n$ フレームレートの創発**
   Coupled with orthogonal projection ($P_1 + P_2 = 1, \; P_1 P_2 = 0$), the rising mapping sheds surplus degrees of freedom into the orthogonal complement $P_2$ and rounds into a finite cyclic structure within $P_1$. The resulting discrete iteration cycle (the cyclic group $C_n$) serves as the **$C_n$ frame rate**—replacing continuous time within this metric-free architecture.
   立ち上がった写像は、直交射影（ $P_1 + P_2 = 1, \; P_1 P_2 = 0$ ）と結びつきながら、余剰な自由度を  $P_2$  側へ排出し、 $P_1$  側の有限な巡回構造へと丸め込まれます。このとき、写像が反復・巡回して一巡する離散的なステップ数（巡回群  $C_n$ ）が、本理論における **「時間」の代替となる $C_n$ フレームレート**です。

4. **Pre-Holographic Projection / ホログラフィの原型**
   The structure in which a mapping rises from the reference pair ($1, u$), sheds surplus degrees of freedom into $P_2$ via orthogonal projection ($P_1 + P_2 = 1$), and condenses its phase trace into the finite cycle $C_n$ on $P_1$ is not optical interference or physical holography itself; rather, it acts as an **algebraic prototype (the beginning) of holography**, folding higher-dimensional relations into a metric-free phase pattern on a lower-dimensional boundary.
   この「基準（ $1$ ）と参照（ $u$ ）のペアから写像が立ち上がり、直交射影  $P_1 + P_2 = 1$  を通じて  $P_2$  側の余剰自由度を排出しつつ、その位相の痕跡が  $P_1$  側の有限巡回  $C_n$  に凝縮して現れる」構造は、光学的な干渉や物理的なホログラフィ原理そのものではありませんが、 **高次元の関係性を計量なしの位相パターンとして低次元の境界に畳み込む「ホログラフィの代数的な原型（始まり）」** として機能します。

>  **Core Note / 要約** : Starting from principal-ideal stillness, the very process in which a **mapping rises from symmetry and rounds into a finite cycle $C_n$ via orthogonal projection** is what manifests as the frame rate and the pre-holographic projection. / 単項の静止から出発し、対称性によって **写像が立ち上がり、直交射影を経て有限巡回  $C_n$  へと丸め込まれるプロセス** そのものが、本理論における時間（フレームレート）およびホログラフィの原型として観測されます。

## Structural Comparison with Related Approaches (M-theory, LQC, SGC, Jordan)

To clarify the positioning of this metric-free, discrete model, the table below summarizes its structural correspondence with major theoretical approaches. Note that this table does not claim to replace or negate these frameworks; rather, it illustrates where a metric-free, discrete structure sits relative to them.

| Item | M-theory | LQC (Loop Quantum Cosmology) | SGC (String Gas Cosmology) | Jordan (Jordan Algebra) | This Model (Metric-Free / Discrete Structure) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Fundamental Arena / Structure** | 11D continuous spacetime (1 time + 10 space) | 4D spin networks (discrete area and volume) | Gas of strings on a 9D spatial torus | Exceptional Jordan algebra ($J_3(\mathbb{O})$, etc.) and octonions ($\mathbb{O}$) | Higher-dimensional discrete lattices ($E_8, H_4, D_4$, etc.) and orthogonal projection $P_1+P_2=1$ |
| **Basic Constituents** | 1D strings, 2D/5D branes (M2/M5-branes) | Loops and graphs (holonomies and fluxes) | Closed strings with winding and momentum modes | Non-associative algebraic elements ($3\times 3$ Hermitian octonion matrices, etc.) | Cyclic group $C_n$ frame rotations and discrete reflections (Coxeter groups) |
| **Treatment of "Time" and Metric** | Assumes continuous time and metric tensor $g_{\mu\nu}$ | Quantizes continuous time and metric (relational time / discrete evolution) | Continuous spacetime and metric (scale symmetry via T-duality) | Centers on algebraic structure, typically retaining continuous parameters | No continuous time or metric; described via frame rate ($C_n$) and projection Gram matrix $G_{ij}$ |
| **Singularity (Big Bang) Avoidance** | Undetermined (interpretations via brane collisions / duality) | Quantum bounce (Big Bounce: contraction to expansion) | Avoided via Hagedorn temperature and minimum radius (T-duality) | Structural constraints from algebraic positivity / symmetry (model-dependent) | Cyclic origin $(P_1, P_2)=(0,1)$, orthogonal projection, and boundary rounding (no diverging metric) |
| **Reduction to 4D World** | Compactification of 7 extra dimensions or braneworlds | Quantum geometry in 4D (3D space + time) from the start | Only 3 spatial dimensions expand as winding strings unwind | Derived from branching of exceptional algebras / symmetries ($E_8 \to E_6, F_4$, etc.) | Projection onto observational space $P_1$ via orthogonal decomposition $P_1+P_2=1$ |
| **Mechanism of Unification / Dynamics** | Unifies 5 superstring theories via dualities | Quantizes the Hamiltonian constraint of general relativity | T-duality and string thermodynamics | Symmetry groups ($F_4, E_6, E_7, E_8$) and octonionic algebra | Decomposition of transition operator $\mathcal{M}_n = P_1 U_n P_1$, non-commutative phase, and gear ratios ($3\pi, 2$) |
| **Observational / Verification Approach** | Direct verification extremely difficult (requires Planck-scale energies) | Searches for CMB imprints, etc. (model-dependent parameters) | Subtle features in primordial gravitational waves / CMB spectra | Focuses on matching particle generations and symmetry structures |Structural consistency test against known observational ratios (e.g., $3\pi$ vs. $2$ under a single $\kappa$)|

## 先行アプローチ（M理論・LQC・SGC・Jordan）との構造比較

本モデル（非計量・離散構造）の立ち位置を明確にするため、代表的な理論アプローチとの構造比較を以下に示します。なお、本表は各理論の置換や否定を主張するものではなく、計量や連続時間を使わない非計量の離散構造がどのような位置づけにあるかを示す「構造対応表」です。

| 項目 | M理論（M-theory） | LQC（ループ量子宇宙論） | SGC（弦ガス宇宙論） | Jordan（ジョルダン代数） | 本モデル（非計量・離散構造） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **基本の舞台・構造** | 11次元連続時空（時間1 + 空間10） | 4次元時空のスピンネットワーク（離散的な面積・体積） | 9次元空間のトーラス上のひも（弦）のガス | 例外型ジョルダン代数（ $J_3(\mathbb{O})$ 等）・八元数（ $\mathbb{O}$ ） | 高次元離散格子（ $E_8, H_4, D_4$  等）と直交射影  $P_1+P_2=1$  |
| **基本要素** | 1次元のひも（弦）、2次元・5次元の膜（M2/M5ブレーン） | ループ・グラフ（ホロノミーとフラックス） | 巻き付きモード・運動量モードを持つ閉弦 | 非結合的な代数元（ $3\times 3$ エルミート八元数行列等） | 巡回群 $C_n$ のフレーム回転と離散反射（コクセター群） |
| **「時間」と計量の扱い** | 連続時間と計量テンソル $g_{\mu\nu}$ を前提 | 連続時間・計量を量子化（関係的時間や離散発展） | 連続時空と計量（T双対性によるスケール対称性） | 代数構造を中心に据えるが、多くは連続パラメータを併用 | 連続時間・計量を一切使わず、フレームレート（ $C_n$ ）と射影グラム行列 $G_{ij}$ で記述 |
| **特異点（ビッグバン）の回避** | 未確定（ブレーン衝突や双対性による解釈あり） | 量子バウンス（Big Bounce：収縮から膨張への反転） | Hagedorn温度・最小半径（T双対性）による回避 | 代数的正値性・対称性による構造的制約（モデル依存） | $(P_1, P_2)=(0,1)$ の巡回起点と直交射影・境界丸め込み（発散する計量自体を持たない） |
| **4次元世界への落とし方** | 余剰7次元のコンパクト化やブレーンワールド | 最初から4次元（3次元空間+時間）の量子幾何学 | 巻き付き弦が解けることで3次元空間のみが膨張 | 例外型代数・対称性の分岐（ $E_8 \to E_6, F_4$ 等）から導出 | 直交射影分解 $P_1+P_2=1$ による観測空間 $P_1$ への射影 |
| **統一・力学の仕組み** | 5つの超弦理論を双対性で1つに統合 | 一般相対性理論のハミルトニアン拘束を量子化 | T双対性と弦の熱力学 | 対称性群（ $F_4, E_6, E_7, E_8$ ）と八元数の代数構造 | 遷移演算子 $\mathcal{M}_n = P_1 U_n P_1$ の分解・非可換位相・ギヤ比（ $3\pi, 2$ ） |
| **観測・検証のアプローチ** | プランクエネルギー付近を要するため直接検証が極めて困難 | CMBの痕跡探索など（モデル依存パラメータあり） | 原始重力波・CMBスペクトルのわずかな特徴 | 素粒子世代数・対称性構造との一致を重視 | 既知の観測比率との構造的整合性テスト（単一 $\kappa$ における $3\pi$ と $2$ の比など） |

> **Scope & License Note / 適用範囲とライセンスに関する注記：**  
> The **CC0 1.0 Universal** license applies solely to the original content, theoretical formulation, code, and diagrams of *Principal Ideal Cosmology*. All referenced external theories, frameworks, and concepts remain the intellectual property of their respective authors and fields.  
> **CC0 1.0 Universal** ライセンスは、本リポジトリ独自の理論構成・コード・図版（*Principal Ideal Cosmology*）にのみ適用されます。表中で言及している外部の理論・枠組み・概念の権利は、それぞれの著者および分野に帰属します。

<br>**Note on Bell's Inequality / ベルの不等式について：**
This framework does not assume a continuous background metric or classical local hidden variables; correlations arise from shared algebraic/cyclic structures ( $P_1 + P_2 = 1$, $C_n$ ) prior to metric separation. A quantitative algebraic derivation of the CHSH bound ( $2\sqrt{2}$), its uni fied origin with single-particle double-slit interference via the norm-preserving $\pm 45^\circ$ ( $\frac{1}{\sqrt{2}}$ ) projection, and numerical verification scripts are published in the companion repository: [MU-300/Non-Metric-Bell-and-Double-Slit](https://github.com/MU-300/Non-Metric-Bell-and-Double-Slit).

本体系は連続的な背景計量や古典的な局所隠れた変数を仮定しておらず、相関は計量的分離の前の共有された代数・巡回構造（ $P_1 + P_2 = 1$、 $C_n$ ）から生じると捉えています。ノルムを保つ  $\pm 45^\circ$ （ $\frac{1}{\sqrt{2}}$ ）の直交射影によって1粒子の二重スリット干渉と2粒子の相関を統一的に扱い、CHSH不等式の上限（ $2\sqrt{2}$ ）を定量的に導出・数値検証したコードおよび図版は、関連リポジトリ [MU-300/Non-Metric-Bell-and-Double-Slit](https://github.com/MU-300/Non-Metric-Bell-and-Double-Slit) にて公開しています。


## Foundational Contrast: Static $`U(1) `$ Gauge vs. Dynamic $` C_n`$ Drive
## 根源的対比：静的な $`U(1) `$ ゲージ対称性 vs. 動的な $` C_n`$ 駆動源

In conventional mathematics and physics, the Hopf fibration ( $`S^1 \hookrightarrow S^3 \to S^2`$) is governed by the continuous circle group $` U(1) `$ . However, modern science treats $` U(1) `$ as a**passive, static symmetry** —a redundant phase degree of freedom to be quotiented out ($` S^3 / U(1) \cong S^2 `$) or discarded upon observation—while delegating all system dynamics to continuous time derivatives ($` \partial / \partial t`$).

標準的な数学や物理学では、ホップ束（ $`S^1 \hookrightarrow S^3 \to S^2 `$ ）の構造群として連続円周群 $` U(1) `$ が置かれます。しかし現代科学では、 $` U(1) `$ を **「受動的かつ静的な対称性」**  ——すなわち観測時に商空間化（ $` S^3 / U(1) \cong S^2 `$ ）して潰す、あるいは切り捨てるべき冗長な位相自由度——として扱い、系の運動や変化の駆動はすべて連続時間微分（ $` \partial / \partial t`$ ）に委ねています。

This series inverts that hierarchy. Rather than presupposing continuous time $`t `$ and treating $` U(1) `$ as a static background gauge, we define the**discrete cyclic frame rate** $` C_n`$ as the active**driving engine** itself.

本シリーズはこの主従関係を根底から逆転させます。連続時間 $`t `$ を前提として $` U(1) `$ を静的な背景ゲージと見なすのではなく、**離散巡回フレームレート** $` C_n`$ そのものを能動的な**駆動エンジン（駆動源）** として定義します。

### Structural Comparison / 構造的対比表

| Dimension / 比較軸 | Conventional Framework: Continuous $`U(1) `$ <br>従来の枠組み：連続群 $`U(1) `$ | Present Series: Discrete Frame Rate $` C_n `$<br>本シリーズ：離散フレームレート $` C_n`$ |
| :--- | :--- | :--- |
|**Primary Driver of Dynamics** <br>ダイナミクスの駆動源 |**Continuous Time ( $`t `$ )** via differential equations (Hamiltonian / Lagrangian flow).<br>**連続時間（ $` t `$ ）** による微分方程式（ハミルトニアン／ラグランジアン発展）。 |**Cyclic Frame Rate ( $` C_n `$ )** via discrete phase-step rotation.<br>**巡回フレームレート（ $` C_n`$ ）** による離散位相ステップ回転。 |
|**Role of the Fiber ( $`S^1 `$ )** <br>ファイバー（ $` S^1 `$ ）の役割 |**Static Gauge Symmetry ( $` U(1) `$ ):** A passive equivalence class collapsed during projection.<br>**静的なゲージ対称性（ $` U(1) `$ ）：** 射影時に同一視して潰される受動的な同値類。 |**Active Rotational Clock ( $` C_n `$ ):** The fundamental generator of synchronization and phase coupling.<br>**能動的な回転クロック（ $` C_n`$ ）：** 同期と位相結合を生み出す根源的な生成子。 |
|**Treatment of Surplus Degrees of Freedom** <br>余剰自由度の扱い |**Ignored / Discarded:** Global $`U(1) `$ phase is treated as unobservable and physically redundant.<br>**無視・破棄：** グローバルな $` U(1) `$ 位相は観測不能で物理的に冗長なものとして切り捨てられる。 |**Orthogonally Separated ( $` P_2 `$ ):** Expelled into the orthogonal complement ($` P_2 = 1 - P_1 `$) via apoptosis while preserving structural invariants in $` P_1 `$.<br>**直交分離（ $` P_2 `$ ）：** 構造不変量を $` P_1 `$ に凝縮する一方、直交補空間（ $` P_2 = 1 - P_1`$ ）へアポトーシスとして分離・保持される。 |
|**Continuity vs. Discreteness** <br>連続性と離散性の関係 | Discreteness is treated as an approximation or discretization of an underlying $`U(1) `$ continuum.<br>離散性は、背後にある連続体 $` U(1) `$ の近似や離散化として扱われる。 | $` C_n `$ is primary; continuous $` U(1) `$ emerges only as an asymptotic limit ($` n \to \infty `$).<br>$` C_n `$ が一次的実体であり、連続的な $` U(1) `$ は漸近極限（ $` n \to \infty`$ ）としてのみ立ち現れる。 |

### Core Takeaway / 核心的結論

In standard physics, $`U(1) `$**is a static geometric cage** attached to a time-driven system. In this architecture, $` C_n `$**is the engine**, and the orthogonal decomposition $` P_1 + P_2 = 1 `$ actively sorts each cyclic step into observable base structure ($` P_1 \subset S^2 `$) and fiber phase evolution ($` P_2 \subset S^1`$).

標準的な物理学において、 $`U(1) `$**は時間駆動系に張り付いた「静的な幾何学的枠組み（ゲージ）」** に過ぎません。対して本アーキテクチャでは、 $` C_n `$**そのものが駆動エンジン** であり、直交射影分解（ $` P_1 + P_2 = 1 `$ ）が各巡回ステップを「観測可能な底空間構造（ $` P_1 \subset S^2 `$ ）」と「ファイバー位相展開（ $` P_2 \subset S^1`$ ）」へと能動的に振り分けます。

## Dual Algebraic Architecture: Principal Ideal Condensation ( $`P_1`$) and Coxeter Group Expansion ( $` P_2`$) via Hopf Fibration
## 双対代数アーキテクチャ：ホップ束を介した単項イデアル凝縮（ $`P_1 `$ ）とコクセター群展開（ $` P_2`$ ）

Across this entire framework, reality is modeled without continuous time or metric units, driven exclusively by a**cyclic base frame rate ( $`C_n `$ )** and partitioned by an**orthogonal projector decomposition ( $` P_1 + P_2 = 1,\ P_1 P_2 = 0 `$ )**. The geometric hinge connecting these two complementary algebraic domains is the **Hopf fibration ( $` S^1 \hookrightarrow S^3 \to S^2`$ )** , which anchors observable base structures to high-dimensional rotational fibers.

本フレームワーク全体を通じて、系は連続時間や計量単位を一切用いず、**巡回ベース・フレームレート（ $`C_n `$ ）** のみによって駆動され、**直交射影分解（ $` P_1 + P_2 = 1,\ P_1 P_2 = 0 `$ ）** によって分割されます。これら2つの相補的な代数領域を結びつける幾何学的な蝶番（ちょうつがい）が **ホップ束（ $` S^1 \hookrightarrow S^3 \to S^2`$ ）**  であり、観測可能な底空間の構造を高次元の回転ファイバーへと大域的に係留します。

### 1. The Dual Roles of $`P_1 `$ and $` P_2 `$ / $` P_1 `$ と $` P_2`$ の双対的役割

Rather than treating $`P_2 `$ as a mere mathematical remainder, this architecture establishes a generative duality between**structural condensation** on the base space ($` P_1 `$) and**reflection-driven expansion** inside the fiber space ($` P_2`$).

本アーキテクチャでは、 $`P_2 `$ を単なる数学的な「余り（剰余）」として切り捨てるのではなく、底空間における**構造の凝縮（ $` P_1 `$ ）** と、ファイバー空間内部における**鏡映駆動の展開（ $` P_2`$ ）** との間に、能動的な双対性を確立しています。

| Projection Sector / 射影領域 | Algebraic Entity / 代数実体 | Geometric & Dynamical Function / 幾何学的・力学的機能 |
| :--- | :--- | :--- |
| $`P_1 `$**: Base Space ( $` S^2`$ )** <br>底空間・観測境界 |**Principal Ideal Condensation** <br>単項イデアルへの構造凝縮 | Rounds symmetry into an invariant kernel anchored by a zero-seat; manifests as observable boundaries, closed-shell matter structures, and holographic surfaces.<br>ゼロ席をアンカーとする不変核へ対称性を丸め込み、観測可能な境界、閉殻の物質構造、ホログラム面として立ち現れる領域。 |
| $`P_2 `$**: Fiber Space ( $` S^1 \subset S^3 `$ )** <br>ファイバー空間・位相展開 |**Coxeter Group Expansion** <br>コクセター群の鏡映・折り畳み・相転移展開 | Expels surplus degrees of freedom via apoptosis and unfolds Coxeter reflection walls, folding pathways ($` E_8 \to H_4 `$, $` D_4 `$ triality), and Gram-matrix curvature transitions ($` K > 0 \to K = 0 \to K < 0 `$).<br>アポトーシスによって排出された余剰自由度が、コクセター鏡映壁、折り畳み経路（ $` E_8 \to H_4 `$ や $` D_4 `$ トライアリティ）、グラム行列の空間曲率相転移（ $` K > 0 \to K = 0 \to K < 0`$ ）を展開する生成舞台。 |

### 2. Coupling Mechanism via $`C_n `$ and Hopf Fibration / $` C_n`$ とホップ束による結合メカニズム

1.**Cyclic Driving Engine ( $`C_n `$ ) / 巡回駆動エンジン（ $` C_n`$ ）**
   Each discrete phase step of $`C_n `$ advances cyclic rotation along $` S^3 `$, replacing static $` U(1)`$ gauge redundancy with an active synchronization clock.
   $`C_n `$ の各離散位相ステップが $` S^3 `$ 上の巡回回転を駆動し、静的な $` U(1)`$ ゲージ冗長性を能動的な同期クロックへと置き換えます。
2.**Reflection-to-Projection Loop / 鏡映から射影への循環ループ**
   Inside $`P_2 `$, successive Coxeter reflections generate recursive dimensional depth (bulk geometry), while algebraic folding and apoptosis compress surplus degrees of freedom back onto the principal ideal boundary $` P_1 `$ ($` S^2`$).
   $`P_2 `$ 内部では、連続的なコクセター鏡映が再帰的な次元の奥行き（バルク幾何学）を生成する一方、代数的な折り畳みとアポトーシスが余剰自由度を底空間の単項イデアル境界 $` P_1 `$ （ $` S^2`$ ）へと射影圧縮します。
3.**Singularity-Free Holographic Closure / 特異点のないホログラフィック閉包**
   Because $`P_1 `$ and $` P_2 `$ remain linked as base and fiber of a Hopf fibration ($` P_1 + P_2 = 1 `$), low-dimensional observables ($` S^2 `$) stay globally anchored to 4D quaternionic fibers ($` S^3`$), preventing coordinate singularities across all scale transitions.
   $`P_1 `$ と $` P_2 `$ がホップ束の底空間とファイバーとして結びついているため（ $` P_1 + P_2 = 1 `$ ）、低次元の観測量（ $` S^2 `$ ）は常に4次元四元数ファイバー（ $` S^3`$ ）へ大域的に係留され、あらゆるスケール相転移を通じて座標特異点を排除します。


All nine public-domain (CC0 1.0) whitepapers in this series are governed by a single, scale-free algebraic mechanism:**orthogonal projector decomposition** ( $`P_1 + P_2 = 1,\ P_1 P_2 = 0`$) driven by a**cyclic base frame rate** ( $` C_n`$) and anchored in**Hopf fibration geometry** ( $` S^1 \hookrightarrow S^3 \to S^2`$). Across every domain—from discrete time and fundamental interactions to spatial modulation, spatial AI, and quantum interference—structural invariants are condensed into the principal ideal ( $` P_1`$), while surplus degrees of freedom are expelled into the orthogonal complement ( $` P_2`$).

本シリーズで公開している9つのパブリックドメイン（CC0 1.0）白書は、すべて単一のスケールフリーな代数機構によって貫かれています。その核となるのは、**巡回フレームレート（ $`C_n `$ ）** のもとでの**直交射影分解（ $` P_1 + P_2 = 1,\ P_1 P_2 = 0 `$ ）** と、**ホップ束幾何学（ $` S^1 \hookrightarrow S^3 \to S^2 `$ ）** です。離散時間や基礎相互作用から、空間変調、空間AI、量子干渉に至るまで、あらゆる階層において構造的不変量は単項イデアル（ $` P_1 `$ ）へと凝縮され、余剰な自由度は直交補空間（ $` P_2`$ ）へと自発的に排出・分離されます。

> **最新検証リポジトリの参照 / Reference to the Latest Verification Repository:**
> * **[`Hopf-Generation-from-A1-Reflection`](https://github.com/MU-300/Hopf-Generation-from-A1-Reflection)** — 最小鏡映生成元 $A_1$ と離散周期 $C_{10}$ から、正600胞体（ $2I$ ・120単元）の12本の10角形軌道（ $12 \times 10 = 120$ ）が生成され、右側セクター（ $P_2$ ・ $\{5/2\}$ ）のキラルひずみによる **位相折り畳み（丸め込み）と位相再展開（巻き戻し）** が生じる数理導出およびPython数値検証コードを公開しています。
> * **[`Hopf-Generation-from-A1-Reflection`](https://github.com/MU-300/Hopf-Generation-from-A1-Reflection)** — Provides the algebraic derivation and numerical verification code showing how the minimal reflection generator $A_1$ and discrete period $C_{10}$ partition the 120 units ($2I$) into 12 decagonal fibers ($12 \times 10 = 120$), driving the bidirectional cycle of **Phase Folding (rolling-up)** and **Phase Unfolding (unwinding)** via chiral distortion in the right sector ($P_2$, $\{5/2\}$).

---

## Hierarchical Projection Unification: Dimensional Reduction Cascade (8D to 0D)
## 階層的射影統一論：次元降下カスケード（8次元から0次元）によるメタ統一

**[English]** Rather than building bottom-up unified theories on continuous manifolds with background metrics ( $g_{\mu\nu}$ ) and ad-hoc compactification, this framework establishes a top-down nested orthogonal projection filtration ( $P_1^{(8)} \supset P_1^{(4)} \supset P_1^{(3)} \supset P_1^{(2)} \supset P_1^{(0)} = 0$ ) coupled with cyclic frame transitions ( $C_n$ ). Across every tier, the single Projection Transition Operator $\mathcal M_n^{(k)} = P_1^{(k)} U_n P_1^{(k)}$ decomposes naturally into symmetric condensation (gravity $G_{ij}^{(k)}$ ) and antisymmetric phase twist (electromagnetism $F_{ij}^{(k)}$ ) without requiring tensor redefinition or artificial $8\text{D} \to 4\text{D}$ compactification. Conventional unification models (GUT, Kaluza-Klein, holography, and quantum gravity) emerge as partial cross-sections of this cascade, while spacetime singularities are resolved smoothly via discrete algebraic apoptosis ( $P_1 \to 0 \implies \mathcal M_n \to 0$ ).

**[日本語]** 背景計量（ $g_{\mu\nu}$ ）や人為的なコンパクト化を伴う連続多様体上でボトムアップ型の統一理論を組み立てるのではなく、本体系は基本フレームレート $C_n$ と結合した入れ子状の直交射影フィルトレーション（ $P_1^{(8)} \supset P_1^{(4)} \supset P_1^{(3)} \supset P_1^{(2)} \supset P_1^{(0)} = 0$ ）をトップダウンに確立する。すべての階層において、単一の射影遷移演算子 $\mathcal M_n^{(k)} = P_1^{(k)} U_n P_1^{(k)}$ が対称凝縮（重力 $G_{ij}^{(k)}$ ）と反対称位相ねじれ（電磁気 $F_{ij}^{(k)}$ ）へと自然にデカルト分解されるため、階層ごとのテンソル再定義や人為的な $8\text{D} \to 4\text{D}$ コンパクト化は一切不要である。従来の各種統一論（GUT、カルツァ＝クライン理論、ホログラフィック原理、量子重力理論）はこのカスケードの部分断面に相当し、時空特異点の問題は離散代数的アポトーシス（ $P_1 \to 0 \implies \mathcal M_n \to 0$ ）によって滑らかに解消される。

>* **Reference Repository / 参照リポジトリ:**  
 [`MU-300/Hierarchical-Projection-Unification`](https://github.com/MU-300/Hierarchical-Projection-Unification)  
 Dimensional reduction cascade (8D to 0D) via nested orthogonal projections ( $P_1 + P_2 = I$ ) and cyclic frame transitions ( $C_n$ ), encompassing GUT, Kaluza-Klein, holography, and singularity resolution without spacetime metrics. (CC0 1.0)*


### 3. Core Axiomatic Invariants Across All Layers
### 全階層を貫く3つの公理的不変量

1.**Scale-Free & Unitless ( $`C_n `$ over Continuous Time $` t `$ ) / スケールフリー・無単位（連続時間 $` t `$ ではなく巡回フレームレート $` C_n`$ ）**
   No metric units (meters, seconds, kilograms) are presupposed. All dynamics emerge purely from cyclic order $`n`$ and algebraic ratios.
   計量単位（メートル、秒、キログラムなどの長さ・時間・質量）は一切前提としません。すべてのダイナミクスは、巡回位数 $`n`$ と代数的な比率のみから創発します。

2.**Orthogonal Projection ( $`P_1 + P_2 = 1,\ P_1 P_2 = 0 `$ ) / 直交射影分解（ $` P_1 + P_2 = 1,\ P_1 P_2 = 0`$ ）**
   Every observation, physical transition, or cognitive abstraction is unified as an idempotent split between structural condensation ( $`P_1`$) and spontaneous elimination/apoptosis of surplus degrees of freedom ( $` P_2`$).
   すべての観測、物理遷移、認知的抽象化は、構造の凝縮（ $`P_1 `$ ）と余剰自由度の自発的消去・アポトーシス（ $` P_2`$ ）による冪等分解として統一的に記述されます。

3.**Hopf Fiber Preservation ( $`S^1 \hookrightarrow S^3 \to S^2 `$ ) / ホップ・ファイバーの保存（ $` S^1 \hookrightarrow S^3 \to S^2`$ ）**
   Apparent 3D/2D observables (base space $`S^2 `$) remain globally anchored to 4D quaternionic rotational fibers ($` S^3`$), eliminating coordinate singularities across all nine domains.
   見かけの3次元・2次元観測量（底空間 $`S^2 `$ ）は、常に4次元四元数の回転ファイバー（ $` S^3`$ ）へ大域的に係留されています。これにより、全9領域を通じて座標特異点（ジンバルロックや発散）が排除されます。

---

## Integrated Architectural Map of Principal Ideal Cosmology (15-Layer CC0 Series)
## 単項イデアル宇宙論・全15階層統合マップ（CC0 1.0 白書群）

All repositories below operate under**Principal Ideal Cosmology** —eliminating spatial/temporal metrics, treating the core parameter as a discrete cyclic frame rate ( $`C_n`$), governing rendering via orthogonal projection ( $` P_1 + P_2 = 1`$), and restricting biological morphogenesis exclusively to**flowering plants and butterflies (花植物・蝶)**.

以下の全リポジトリは**単項イデアル宇宙論** の統一公理——従来の計量（距離・絶対時間）の完全排除、巡回フレームレート（ $`C_n`$ ）による離散更新、直交射影（ $` P_1 + P_2 = 1`$ ）によるレンダリング、および生命考察対象の**花植物・蝶** への限定——のもとで構築されたパブリックドメイン（CC0 1.0）白書群である。

| Layer / 階層 | Algebraic Stage / 代数・幾何ステージ | Repository / リポジトリ | Core Mechanism / 核となる数理機構 |
| :--- | :--- | :--- | :--- |
|**Layer 0** |**Non-Spatial Drive & Projection Engine** <br>非空間的駆動源・射影パイプライン ( $`S^7 \to S^3 \to S^2`$) |**[Non-Spatial-Projection-S3-S2-Geometry](https://github.com/MU-300/Non-Spatial-Projection-S3-S2-Geometry)** | Eliminates naive spatial realism via Hurwitz closure; frames $` S^7 `$ (in $` K=0 `$ affine $` \tilde{E}_8 `$) as non-associative drive source, $` S^3 `$ as crystalline gear, and Hopf base $` S^2 `$ as observer's screen ($` 2+1=3\mathrm{D} `$).<br>フルヴィッツの閉包により空間的実在を排除し、$` S^7 `$（駆動源）$` \to S^3 `$（結晶歯車）$` \to S^2`$（観測者の座）の射影機構を確立。 |
|**Layer 1** |**Discrete Cyclic Frame Rate** <br>離散巡回フレームレート ( $`C_n`$) |**[Discrete-Time-As-Cyclic-Rotation](https://github.com/MU-300/Discrete-Time-As-Cyclic-Rotation)** | Replaces continuous linear time with discrete cyclic phase rotation $` C_n `$ and zero-seat phase synchronization.<br>連続的な線形時間を排し、離散巡回群 $` C_n`$ の位相回転とゼロ座同期によって宇宙の更新を定義。 |
|**Layer 2** |**Orthogonal Projection Architecture** <br>直交射影アーキテクチャ ( $`P_1 + P_2 = 1`$) |**[Discrete-Cosmological-Projection-Architecture](https://github.com/MU-300/Discrete-Cosmological-Projection-Architecture)** | Partitions total algebraic state into $` P_1 `$ (principal-ideal condensation) and $` P_2 `$ (Coxeter fiber unfolding).<br>全代数状態を $` P_1 `$（単項イデアル凝縮）と $` P_2`$（コクセターファイバー展開）へ直交分割する基底設計。 |
|**Layer 3** |**Affine $`\tilde{E}_8 `$ & Higgs Lattice** <br>アフィン $` \tilde{E}_8 `$ とヒッグス格子 ($` K=0 `$) |**[Affine-E8-Higgs-Lattice-Model](https://github.com/MU-300/Affine-E8-Higgs-Lattice-Model)** | Establishes the curvature-zero ($` K=0 `$) affine $` \tilde{E}_8 `$ matrix and discrete mass-locking lattice.<br>曲率ゼロ（$` K=0 `$ ）のアフィン $` \tilde{E}_8`$ 平坦母体と離散質量ロック格子の定式化。 |
|**Layer 4** |**Hopf-Wound $`E_8 `$ Phase Topology** <br>ホップ巻線 $` E_8 `$ 位相結合トポロジー |**[Hopf-Wound-E8-Phase-Coupling-Topology](https://github.com/MU-300/Hopf-Wound-E8-Phase-Coupling-Topology)** | Maps nested Hopf fibrations and Elser–Sloane $` E_8 \to H_4 \oplus \phi H_4 `$ folding across cosmic web scales.<br>多重ホップ束とエルサー＝スローン射影（$` E_8 \to H_4 \oplus \phi H_4`$ ）による宇宙網構造の幾何学的導出。 |
|**Layer 5** | $`D_4 `$**Triality Particle Model** <br>$`D_4 `$ トライアリティ3巡回素粒子モデル |**[D4-Triality-3Cycle-Particle-Model](https://github.com/MU-300/D4-Triality-3Cycle-Particle-Model)** | Derives three fermion generations and gauge charges from $` D_4 `$ triality ($` 8_v, 8_s, 8_c `$) cyclic permutations.<br>$` D_4 `$ トライアリティ（$` 8_v, 8_s, 8_c`$ ）の3巡回対称性から3世代フェルミオンとゲージ構造を導出。 |
| **Layer 5+** | **Metric-Free Reinterpretation of Color Space & Gluons** <br>計量に依存しない色荷空間・グルーオンの再解釈| **[Reinterpretation-of-Color-Space-Gluons](https://github.com/MU-300/Reinterpretation-of-Color-Space-Gluons)** |Reinterprets SU(3) color charge space and the 8 gluons as cross-section degrees of freedom via degeneration from monotopies (xyz=1) to G2 automorphisms.<br>モノトピー（xyz=1）から自己同型 G2・色荷空間 SU(3) への縮退を通じ、8個のグルーオンを媒介粒子ではなく断面上の自由度として再解釈。|
|**Layer 6** |**Higher-Order Phase Coupling** <br>高次位相結合と非線形共鳴 |**[Higher-Order-Phase-Coupling](https://github.com/MU-300/Higher-Order-Phase-Coupling)** | Formalizes multi-body phase locking and discrete harmonic synchronization across Coxeter subgroups.<br>コクセター部分群間における多体位相ロックと離散高調波同期の数理モデル。 |
|**Layer 7** |**Quantum Interference via Phase Averaging** <br>離散位相平均化による量子干渉 |**[Discrete-Phase-Averaging-Quantum-Interference](https://github.com/MU-300/Discrete-Phase-Averaging-Quantum-Interference)** | Reconstructs wave-particle duality and interference fringes purely from cyclic $`C_n `$ phase averaging.<br>巡回位相 $` C_n`$ の離散平均化のみから量子干渉縞と波動・粒子二重性を再構成。 |
|**Layer 8** |**Stellar Core $`pp `$ -Chain Neutrino Phase** <br>恒星中心核 $` pp `$ 連鎖・ニュートリノ位相 |**[Discrete-PP-Chain-Neutrino-Phase-Model](https://github.com/MU-300/Discrete-PP-Chain-Neutrino-Phase-Model)** | Models stellar fusion cycles and neutrino flavor phase locks across $` C_{24} `$ to $` C_{2160} `$.<br>$` C_{24} `$ から $` C_{2160}`$ に至る恒星核融合サイクルとニュートリノ位相ロックの離散モデル。 |
|**Layer 9** |**Solar Position & $`A_4 `$ Phase Absorption** <br>太陽系位置と $` A_4 `$ ホップ位相残差吸収 |**[Solar-A4-Hopf-Phase-Absorption](https://github.com/MU-300/Solar-System-Orthogonal-Projection-Architecture)** *(or related A4/C720 repo)* | Demonstrates zero-residue phase absorption of $` A_4 `$ root geometry under the $` C_{720} `$ cyclic frame.<br>$` C_{720} `$ 巡回フレーム下における $` A_4`$ ルート図形の無残差位相吸収と太陽位置の必然性。 |
|**Layer 10** |**Asteroid Belt & Kirkwood Phase Gaps** <br>小惑星帯とカークウッド空隙の位相共鳴 |**[Asteroid-Belt-Kirkwood-Phase-Gaps](https://github.com/MU-300/Discrete-Asteroid-Belt-Kirkwood-Gaps)** *(or related Kirkwood repo)* | Explains orbital resonances and Kirkwood gaps as discrete phase-exclusion nodes in $`C_n `$.<br>小惑星帯の軌道共鳴とカークウッド空隙を $` C_n`$ 上の離散位相排除ノードとして解明。 |
|**Layer 11** |**Rotating Black Hole Geometric Map** <br>回転ブラックホールの幾何学的写像 |**[Rotating-Black-Hole-Geometric-Map](https://github.com/MU-300/Rotating-Black-Hole-Geometric-Map)** | Maps Kerr horizon and ergosphere symmetries onto discrete quaternionic/octonionic phase boundaries.<br>回転ブラックホールの事象の地平面とエルゴ球を離散四元数・八元数の位相境界へ写像。 |
|**Layer 11+** | Galactic Filaments and Galaxy Formation Geometry<br>銀河フィラメント・ボイドと銀河形成幾何学 |**[Galactic-Filaments-and-Galaxy-Formation-Geometry](https://github.com/MU-300/Galactic-Filaments-and-Galaxy-Formation-Geometry)** | $`E_8 \to H_4 `$ 射影・黄金比・受け入れ窓と巡回ステップ $` C_n`$ による大規模網目・ボイドおよび銀河形態の幾何モデル |
|**Layer 12** |**4D Quaternion Spatial Modulation** <br>4次元四元数空間変調（物理層応用） |**[4d-quaternion-spatial-modulation](https://github.com/MU-300/4d-quaternion-spatial-modulation)** | Applies $`S^3 `$ quaternionic phase constellations to physical-layer signal modulation and interference rejection.<br>$` S^3`$ 四元数位相配置を物理層信号変調および干渉除去へ応用する通信アーキテクチャ。 |
|**Layer 13** |**4D Quaternion Spatial AI Architecture** <br>4次元四元数空間AIアーキテクチャ |**[4d-quaternion-spatial-ai-architecture](https://github.com/MU-300/4d-quaternion-spatial-ai-architecture)** | Implements topological compression and algebraic structure rounding (metacognition) in $`S^3 `$ neural manifolds.<br>$` S^3`$ 多様体上でのトポロジカル圧縮と代数構造の丸め込み（メタ認知）を実装する空間AI基盤。 |
|**Layer 14** |**Algebraic Basis of Matter & Morphogenesis** <br>物質と形態形成の代数格子基盤（花植物・蝶） |**[Algebraic-Lattice-Basis-of-Matter-and-Morphogenesis](https://github.com/MU-300/Dimensional-Descent-And-Geometric-Play)** | Connects Coxeter/golden-ratio projections directly to phyllotaxis in**flowering plants** and wing patterns in**butterflies**.<br>コクセター・黄金比射影を**花植物**の葉序および**蝶**の翅紋様の離散形態形成へ直結させる統合白書。 |

>**Note (`Layer 11+` Placement)**: To preserve numbering correspondence with existing layers (`Layer 12`–`Layer 14`), `Galactic-Filaments-and-Galaxy-Formation-Geometry` is placed immediately after `Layer 11` as `Layer 11+`. It covers galactic filaments, voids, and galaxy formation geometry via $`E_8 \to H_4 `$ projection, golden ratio ($` \tau `$), acceptance windows, and discrete cyclic steps $` C_n`$, under CC0 1.0 Universal.
>
>**注記（`Layer 11+` の位置づけ）** ：既存のレイヤー番号（`Layer 12`〜`Layer 14`）との対応を維持するため、`Galactic-Filaments-and-Galaxy-Formation-Geometry` は `Layer 11`（Rotating Black Hole Geometric Map）の直後に `Layer 11+` として追加配置。本項目は $`E_8 \to H_4 `$ 射影・黄金比（$` \tau `$ ）・受け入れ窓および離散巡回ステップ $` C_n`$ に基づく銀河フィラメント・ボイドと銀河形成幾何学を扱い、公開図版・ドキュメントは CC0 1.0 Universal に準拠。

---


### Note on Dimensional Relations ($E = mc^2 = h\nu$) / 次元付き関係式の扱いについて

**EN:**  
Dimensional equations such as $E = mc^2 = h\nu$ are conversion rules linking units ($\text{kg}$, $\text{J}$, $\text{Hz}$) through empirical constants ($c$, $h$), and therefore lie strictly **outside the scope** of this metric-free framework. However, the underlying structural equivalence they express translates directly into dimensionless algebraic terms:
* **Mass ($m$)** $\leftrightarrow$ Principal-ideal phase-lock constraint/residue stabilized on the $P_1$ projection under a discrete cyclic frame rate $C_n$.
* **Frequency ($\nu$)** $\leftrightarrow$ Discrete rotational frame-stepping cadence of $C_n$ (rather than cycles per continuous second).
* **Equivalence ($E = mc^2 = h\nu$)** $\leftrightarrow$ Both phase-locked inertia and cyclic frame progression are dual manifestations of the same algebraic projection cost under $P_1 + P_2 = 1$ ($P_1 P_2 = 0$).

**JA:**  
$E = mc^2 = h\nu$ のような次元付きの関係式は、単位系（ $\text{kg}$、 $\text{J}$ 、 $\text{Hz}$ ）を経験的定数（ $c$ 、 $h$ ）で結びつける換算規則であるため、計量を排した本体系の **スコープ外** とします。ただし、それが示唆する構造的な等価性そのものは、無次元の代数的表現へと直接翻訳されます。
* **質量（ $m$ ）**  $\leftrightarrow$  離散周期（フレームレート） $C_n$ のもとで $P_1$ 射影上に安定化された単項イデアルの位相ロック拘束・残差
* **振動数（ $\nu$ ）** $\leftrightarrow$ 連続時間あたりの回数ではなく、 $C_n$  における離散的な回転フレームの歩進ペース
* **等価性（ $E = mc^2 = h\nu$ ）** $\leftrightarrow$ 位相ロックされた状態（質量）も、フレームを回す回転の歩進（振動数）も、いずれも直交射影 $P_1 + P_2 = 1$（ $P_1 P_2 = 0$ ）に伴う同一の代数的コストの表れであるという同値関係

---

**Keywords / Topics:**  
bell-ineqaulity, chsh, double-slit, m-theory-comparison, non-metric-cosmology, e8-lattice, dimensional-reduction, g2-symmetry, cosmology, mathematical-physics, theoretical-physics, singularity-avoidance, quaternions, octonions, Coxeter groups, Hopf fibration, alternative cosmology, metric-free-holonomy universe perspective, principal ideal cosmology, discrete algebraic physics, Bohr-Einstein debates
 
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
