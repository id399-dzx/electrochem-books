# 速查公式与常数表（Cheatsheet）

> 数值公式以 SI 单位为准；温度默认 25℃（298 K）。含第 2 书（电解质/电池）公式，见文末「电解质/电池」分组。

## 常用常数
- F = 96485 C/mol
- R = 8.314 J/(mol·K)
- RT/F = 0.02569 V（25℃）；2.303 RT/F = 0.05916 V
- 单电子可逆 ΔEp = 59.2/n mV（25℃）

## 传质与暂态（ch04/ch05）
- **Fick 第二定律**：∂C/∂t = D ∂²C/∂x²
- **Cottrell（计时电流）**：i = nFAC* √(D/πt)
- **Anson（计时电量，无吸附）**：Q = 2nFAC* √(D t/π) + Q_dl
- **平板超微电极稳态**：i_ss = 4nFDC*r₀（圆盘 ≈ 4nFDC*a，a 为半径）
- 扩散层近似厚度 δ ≈ √(πDt)（暂态）或 δ = D/m（稳态，m 传质系数）

## 伏安（ch06）
- **Randles–Ševčík（可逆峰电流）**：
  i_p = 2.69×10⁵ n^{3/2} A D^{1/2} C* v^{1/2} （i_p 单位 A，A cm²，D cm²/s，v V/s，C* mol/cm³）
- **不可逆峰**：E_p = E°′ + (RT/αF) ln(RT/αF · k⁰/v)；ΔE_{p,1/2} = 2.44 RT/(αF) = 62.5/α mV(25℃)
- **Nicholson（准可逆求 k⁰）**：由 ΔEp 查 ψ 表，k⁰ = ψ (π D n F v / RT)^{1/2}

## 恒电流（ch08）
- **Sand 方程**：τ^{1/2} = nFAC* √D / (2 i)（过渡时间 τ；C* mol/cm³）
- 多步/偶合反应：τ 比给出反应类型信息。

## 流体动力学（ch09）
- **Levich（RDE 极限电流）**：i_l = 0.62 nFAC* D^{2/3} ω^{1/2} ν^{−1/6}
- **Koutecký–Levich**：1/i_l = 1/i_A + 1/i_F（拆传质与动力学限速）
- **RRDE 收集效率 N** = i_ring / i_disk（理论值由几何定；实测比可判 EC vs EC′）

## 阻抗 EIS（ch10）
- **Randles 等效电路**：R_s + (C_dl ∥ [R_ct + Z_W])
- **Warburg（半无限扩散）**：Z_W = σ ω^{−1/2} − j σ ω^{−1/2}
- **求 R_u、C_dl**：无法拉第区小阶跃 i(t) = (ΔE/R_u) exp(−t/(R_u C_dl))

## 本体电解/电量（ch11/ch14）
- **n_app**：n_app = Q(t) F V / [C*O(0) − C*O(t)] （V 体积）
- **薄层池**：体积 V ≈ A·(缝隙厚，如 40 μm)

## 偶合反应（ch12）
- 一级寿命 t′ = 1/k；二级 t₂′ = 1/(k C_i)
- 无量纲 λ：LSV λ = k t（t≈RT/nFv）；RDE λ = k/ω
- 区域：DP λ<0.1，KP λ>5
- **催化 EC′ 极限电流**：i∞ = nFAC*O (D k′ C*Z)^{1/2}（与 v 无关）
- **RDE 反应层厚度**：μ = (D/k)^{1/2}

## 双电层/吸附（ch13）
- 电毛细：σ_M = −(∂γ/∂E)；微分电容 C_d = (∂σ_M/∂E)
- GCS 串联：1/C_d = 1/C_H + 1/C_diff；1/κ = 德拜长度
- **Langmuir**：θ/(1−θ) = β C，β = exp(−ΔG°_ads/RT)
- **Frumkin φ₂ 校正**：k⁰_t = k⁰ exp[−(αn − z)F φ₂/RT]

## 修饰电极（ch14）
- 吸附量（计时电量截距）：nFA Γ_O = Q_f − 2nFAC*O√(DO t/π) − Q_dl
- 电子隧穿：k_et ∝ exp(−β d)

## 仪器（ch15）
- 电流跟随器：e_o ≈ −i_in R_f
- 积分器：e_o = −(1/C)∫ i dt
- 恒电势：e_WR(相对 RE) = 输入和；真实 = 输入和 − i·R_u
- 正反馈补偿：误差 = i(R_u − f R_f)

## 扫描探针（ch16）
- 隧道电流：i_tun = V / R_tun，R_tun 10⁹–10¹¹ Ω；i_tun ∝ exp(−2βx)，β≈0.1 nm⁻¹
- SECM 渐近曲线（绝缘）：IT(L) = [0.292 + 1.5151/L + 0.6553 exp(−2.4035/L)]⁻¹，L = d/a

## 光谱电化学（ch17）
- Beer–Lambert：A = ε b c
- **QCM Sauerbrey**：Δf = −C_f Δm（5 MHz 晶体 C_f≈42 Hz/μg；灵敏度 ∝ f₀²）

## 光电化学/ECL（ch18）
- 半导体还原电流：i = nFA k′_f n_S C_O(0)（k′_f 单位 cm⁴·s⁻¹）
- 空间电荷区厚度：L₁ ≈ 1.1×10⁶·Δφ^{1/2}/(N_D ε)^{1/2}（cm）
- ECL：R⁻· + TMPD⁺· → ¹R* + TMPD → R + hν
- 电子光发射：由 Q(E) 曲线得 E°′_{R/R⁻}

## 电解质/电池（第 2 书 chB03–chB15）
- **离子强度**：I = ½ Σ cᵢ zᵢ²
- **Debye–Hückel 极限律**：log γ± = −A|z₊z₋|√I（稀溶液，25℃ 水中 A≈0.509）
- **德拜长度**：1/κ = (ε₀ ε_r RT / 2F² I)^{1/2}（≈ 3.04×10⁻¹⁰·(ε_r T / I)^{1/2} m，I 单位 mol/m³）
- **Nernst–Einstein**：Dᵢ = uᵢ RT/(|zᵢ|F)
- **摩尔电导率**：Λ_m = κ / c；强电解质极限 Λ₀（Kohlrausch 定律 Λ_m = Λ₀ − K√c）
- **总电导率**：κ = F Σ |zᵢ| cᵢ uᵢ
- **迁移数**：t₊ = u₊/(u₊ + u₋)（无限稀释，由极限摩尔电导率比求）；一般 tᵢ = |zᵢ| cᵢ uᵢ / Σ|zⱼ| cⱼ uⱼ
- **Bruce–Vincent（稳态法测 t₊）**：t₊ = I_s(ΔV − I₀ R₀⁰) / [I₀(ΔV − I_s R_s^ss)]（I₀ 初始、I_s 稳态电流）
- **Haven 比 / 离子性**：H_R = D_σ / D_NMR（电导扩散 vs 自扩散之比，衡量离子缔合）
- **电化学稳定窗口（ESW）**：约等于电解质 HOMO（氧化限）到 LUMO（还原限）的电势差
- **电池理论比容量**：Q = nF/(3.6 M)（mAh/g，M 摩尔质量 g/mol）
- **电池能量密度**：E = Q·V（Wh/kg，V 平均电压）
