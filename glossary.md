# 术语表（Glossary）

> 覆盖两本书核心术语，中英对照 + 简明定义。第 1 书（Bard & Faulkner）术语见各分组；第 2 书（电解质/界面/界相）术语见文末「电解质/电池」分组。

## 电极与池结构
- **三电极体系 Three-electrode cell** — 工作电极(WE)/对电极(CE)/参比电极(RE)；WE 接地虚地，RE 反馈控电位，CE 承载电流。
- **参比电极 Reference electrode** — 提供稳定已知电势（SCE、Ag/AgCl、NHE、Fc/Fc⁺）。
- **未补偿电阻 Uncompensated resistance (iRu)** — 参比尖端到 WE 间的溶液电阻，造成控制误差 = i·Ru（见 ch15）。
- **光透电极 Optically Transparent Electrode (OTE)** — SnO₂/In₂O₃ 膜或微栅网，允许光穿过做光谱电化学（ch17）。
- **化学修饰电极 Chemically Modified Electrode (CME)** — 在导电基底上覆电活性单层/厚膜的电极（ch14）。

## 热力学
- **电化学势 Electrochemical potential (μ̃)** — μ̃_i = μ_i + z_i F φ；界面两侧相等即平衡。
- **Nernst 方程** — E = E°′ + (RT/nF) ln(a_O/a_R)。
- **标准电势 E°′** — 形式标准电势（含活度系数、介质修正）。
- **液接电势 Liquid junction potential** — 两种电解质界面因离子迁移率不同产生的电势差。

## 动力学
- **Butler–Volmer 方程** — i = i₀[exp(αnFη/RT) − exp(−(1−α)nFη/RT)]；η = E − E_eq。
- **交换电流密度 Exchange current density i₀** — 平衡时正/反向绝对电流密度，衡量本征反应快慢。
- **传递系数 Transfer coefficient α** — 0–1，通常表示能垒对称度（常≈0.5）。
- **标准速率常数 k⁰** — 单位 cm/s（金属电极）；半导体用 k′_f (cm⁴·s⁻¹) 另含载流子密度（ch18）。
- **Tafel 方程** — η = a + b log|i|；b = 2.303RT/(αnF)（阴极）。
- **Marcus 理论 / 翻转区 Inverted region** — 电子转移速率随放热增大先增后减；ECL 是其直接实验证据（ch18）。
- **准可逆 / 完全不可逆 QR / IR** — 依 k⁰ 与实验时间窗比较的动力学区。

## 传质
- **扩散 Diffusion** — Fick 定律；Cottrell i = nFAC*√(D/πt)。
- **迁移 Migration** — 电场驱动离子运动；加支持电解质抑制。
- **对流 Convection** — 搅拌/RDE 强制对流；Levich i_l = 0.62 nFAC*D^{2/3}ω^{1/2}ν^{−1/6}。
- **扩散层近似 Diffusion-layer approximation** — 将浓度梯度简化为线性区，便于解析。

## 方法
- **CV / LSV** — 循环/线性扫描伏安；峰电流、峰位、ip_a/ip_c 诊断可逆性。
- **计时电流/电量 Chronoamperometry/Chronocoulometry** — 电位阶跃；Cottrell、Anson 方程；测吸附量。
- **计时电位 Chronopotentiometry** — 恒电流；Sand 方程 τ^{1/2} ∝ C*。
- **RDE / RRDE** — 旋转圆盘/环盘；Levich、Koutecký–Levich、收集效率 N。
- **EIS** — 电化学阻抗谱；Nyquist/Bode；Randles 等效电路、Warburg 扩散阻抗。
- **薄层电量 Thin-layer coulometry** — 40 μm 缝隙，测不可逆吸附、n_app。

## 机理分类（偶合反应，ch12）
- **CE** — 前置化学平衡产生 O 再 ET（动力学电流）。
- **EC** — ET 后产物 R 发生化学转化（E₁/₂ 正移，i_lim 不变）。
- **EC′ / 催化** — R + Z → O + Y，O 再生，i_lim 增大。
- **ECE** — 两步 ET 间夹化学步（ΔE°≥180 mV 时 C 更易还原）。
- **DISP** — 表面附近 B 还原 C 的歧化路径。

## 界面
- **双电层 Electric double layer** — 电极/溶液电荷分离层。
- **PZC** — 零电荷电势（电容极小/电毛细极大）。
- **GCS 模型** — Gouy–Chapman–Stern；紧密层 + 扩散层串联电容。
- **特性吸附 Specific adsorption** — 短程化学键合（如阴离子在 Hg 上），区别于非特性（静电）。
- **φ₂ 效应 / Frumkin 效应** — 扩散层电势 φ₂ 改变反应物在 OHP 处感受到的电势，使表观 k⁰ 依赖支持电解质（ch13）。
- **SEI / 界相** — 固体电解质界面相（电池）；见文末「电解质/电池」分组的界相条目。

## 表征（ch16/ch17）
- **STM** — 扫描隧道显微镜；隧道电流 i_tun ∝ exp(−2βx)，导体原子级分辨。
- **AFM** — 原子力显微镜；悬臂偏转，适用绝缘体。
- **SECM** — 扫描电化学显微镜；渐近曲线 IT(L)、反馈/收集(TG/SC、SG/TC)模式。
- **SERS** — 表面增强拉曼；Ag/Au 粗糙表面增强。
- **IRRAS / SNIFTIRS** — 红外反射吸附/电位差谱。
- **QCM** — 石英晶体微天平；Sauerbrey Δf ∝ −Δm。
- **ECL** — 电致化学发光；自由基离子湮灭产生激发态发光。

## 半导体光电（ch18）
- **能带 Band** — 价带 VB / 导带 CB / 带隙 Eg。
- **空间电荷区 Space-charge region** — 5–200 nm，电场分离 e⁻–h⁺ 对。
- **平带电势 Flat-band potential E_fb** — 由 Mott–Schottky 求。
- **光阳极/光阴极** — n 型光照促氧化；p 型促还原。

## 电解质/电池（第 2 书 chB01–chB18）
- **电解质 Electrolyte** — 通过离子（而非电子）传导电荷的物质；电池中连接两电极、支撑离子传输的介质（chB01）。
- **离子学 Ionics vs 电极学 Electrodics** — 前者研究离子在电解质本体中的传导；后者研究界面电子转移，两者通过界面耦合（chB03/chB07）。
- **离子氛 / 德拜长度 Ionic atmosphere / Debye length (1/κ)** — Debye–Hückel 理论中围绕中心离子的反号离子云；1/κ 为电荷屏蔽的特征长度，随浓度↑、温度↓而缩短（chB04）。
- **活度系数 Activity coefficient γ** — 修正浓溶液非理想性；Debye–Hückel 极限律 log γ± = −A|z₊z₋|√I（chB04）。
- **离子强度 Ionic strength I** — I = ½Σ cᵢ zᵢ²，衡量溶液中电荷密度（chB04）。
- **迁移率 Mobility uᵢ** — 单位电场下离子漂移速度；与扩散系数 Dᵢ 由 Nernst–Einstein 关联（chB05）。
- **电导率 Conductivity κ** — κ = F Σ |zᵢ| cᵢ uᵢ；与浓度呈钟形（低浓↑、高浓因黏度/离子缔合↓）（chB05）。
- **迁移数 Transference number tᵢ** — 离子 i 携带电流的比例；t₊+t₋=1；锂电池理想 t₊→1（chB05/chB14）。
- **离子性 Ionicity** — 电解质中自由离子（而非离子对/聚集体）占比，决定有效导电与迁移数（chB14）。
- **溶剂化 Solvation** — 离子被溶剂分子配位包围；配位数 n、溶剂化自由能决定去溶剂化难易与 SEI 生成（chB12）。
- **电化学稳定窗口 Electrochemical stability window (ESW)** — 电解质 HOMO–LUMO 或氧化/还原分解电势之间的电压范围，决定可用电压（chB11/chB13）。
- **界相 Interphase** — 电极与电解质间因电化学分解形成的、区别于本体电解质的薄相；负极为 SEI、正极为 CEI（chB08/chB16）。
- **SEI** — 固体电解质界面相（负极）；电子绝缘、离子导通，抑制持续分解但贡献界面阻抗（chB08/chB16）。
- **CEI** — 正极电解质界面相（cathode electrolyte interphase）（chB16）。
- **相图 Phase diagram** — 液态电解质组成–温度–相态关系；共晶点决定低温可用性与盐/溶剂配伍（chB11）。
- **静态稳定性 Static stability** — 电解质在储存/静置下的热力学与化学稳定性（区别于动态循环稳定性）（chB13）。
- **人工/动态界相 Artificial/Dynamic interphase** — 人为预成膜或原位动态修复的界面相策略（chB17）。
- **超浓电解质 Super-concentrated / 水系 Water-in-salt** — 高盐浓度改变溶剂化与稳定窗口的新型电解质体系（chB17）。
