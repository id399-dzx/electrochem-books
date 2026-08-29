# electrochem-books

把两本电化学经典书籍整理成的 AI 技能（Skill）——一个可被 AI 检索、引用、作答的**结构化知识库**，内置「以书为据」的回答纪律。

## 涵盖的两本书

| 书 | 内容 | 章节文件 |
|----|------|---------|
| 《电化学方法：原理和应用》（Bard & Faulkner） | 电极过程、热力学、动力学、传质、CV、极谱、RDE/RRDE、EIS、双电层、修饰电极、仪器、STM/AFM/SECM、光谱电化学、光电化学与 ECL | `chapters/ch01–ch18.md` |
| 《电解质、界面和界相基础知识及在电池中的应用》（许康 Kang Xu 等） | 电解质概念与分类、Debye–Hückel、离子传输、界面与界相（SEI/CEI）、离子溶剂化、相图、稳定性、迁移数、锂金属/锂离子电池、超浓/固态电解质 | `chapters/chB01–chB18.md` |

> 第二本原为扫描件，已通过 OCR（tesseract + chi_sim）提取并做逐章精校；每章末尾附「精校说明」记录纠错痕迹。

## 核心能力：回答纪律

本 Skill 的设计目标是——当用户问电化学/电池问题时，**用书上的内容可靠作答，而非网上无依据的拼凑**。为此在 `SKILL.md` 中内置了强约束：

- **先查书再作答**，每条关键结论/公式/数据**标注章节出处**（如「据 ch13」「据书2 chB16」）
- **不编造**公式、数值、人名、年份、文献
- **区分「书中内容」与「模型补充」**，书中未覆盖处明确说明
- 详见 `SKILL.md` 的「回答纪律」章节

## 快速开始

1. 下载本仓库（Clone 或 Download ZIP）
2. 把整个目录（或 `SKILL.md` + 全部 `.md` 文件）放进你的 AI 工具的 skills 目录，例如 `~/.workbuddy/skills/electrochem-books/`
3. 直接提问，例如：
   - 「怎么判断电池首圈 SEI 是否成膜良好」
   - 「设计一个区分 CE、EC 和催化 EC′ 的 CV 实验」
   - 「锂离子迁移数怎么测、为什么重要」

## 结构

```
.
├── SKILL.md            # 入口：双书索引 + 回答纪律 + 章节导航
├── glossary.md         # 术语表（中英对照）
├── patterns.md         # 机理诊断与实验设计模式
├── cheatsheet.md       # 速查公式与常数表
├── chapters/
│   ├── ch01–ch18.md    # 第 1 书 18 章逐章摘要
│   └── chB01–chB18.md  # 第 2 书 18 章逐章摘要
└── docs/
    └── 制作流程说明.md  # 完整制作流程（8 步）+ 工具链 + 避坑清单
```

每章摘要统一模板：**角色 / 核心概念 / 关键关系与公式 / 主要方法 / 典型装置 / 易错点 / 关联章节 / 精校说明**。

## 制作方法

想了解这个 Skill 是怎么做出来的（含 PDF 提取、扫描件 OCR、章节切分、LLM 领域纠错全流程），见 [`docs/制作流程说明.md`](docs/制作流程说明.md)。方法本身可复用到任何「把书做成 Skill」的场景。

## 来源与致谢

内容整理自 Bard & Faulkner《Electrochemical Methods: Fundamentals and Applications》与许康（Kang Xu）《Electrolytes, Interfaces and Interphases: Fundamentals and Applications in Batteries》的中文译本。

## 联系作者

这是由 **费思量** 整理维护的 Skill。如果你在使用过程中有问题、建议，或想交流相关知识，欢迎通过小红书联系我。

- **小红书号**：303191645
- 扫描二维码，在小红书找到我：

![费思量小红书二维码](assets/xiaohongshu-qr.jpg)
