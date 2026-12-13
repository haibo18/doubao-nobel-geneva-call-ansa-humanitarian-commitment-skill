# Geneva Call（日内瓦呼吁）：与非国家武装行为体签署承诺书以保护平民

- **日期（Asia/Shanghai）**：2026-12-13 21:10
- **学科**：和平（Peace）
- **状态**：Open — formal statement, NOT proved（开放命题，未完成证明）
- **课题类型**：和平建设 / 人道接触（humanitarian engagement）组织追踪
- **仓库**：`haibo18/doubao-nobel-geneva-call-ansa-humanitarian-commitment-skill`

> 诚实边界：本仓库是"本年度有望获得诺贝尔奖"的候选课题调研档案。"有望获奖"是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 一、研究背景

1997 年签署、1999 年生效的《关于禁止使用、储存、生产和转让杀伤人员地雷及销毁此种地雷的公约》（俗称《渥太华禁雷公约》/AP Mine Ban Convention）只对**国家**具有约束力，而当代武装冲突中，反步兵地雷与简易爆炸装置（IED）的主要使用者往往是**武装非国家行为体**（armed non-State actors，简称 ANSAs，官网现称 AGDAs：armed groups and *de facto* authorities），它们无法加入国家间公约。

**Geneva Call（日内瓦呼吁）** 是一家总部位于瑞士日内瓦的中立、独立、公正的非营利人道 NGO。组织于 1998 年创立，2000 年 1 月由瑞士禁雷运动（Swiss Campaign to Ban Landmines）组织的"Engaging Non-State Actors in a Landmine Ban"会议正式启动；联合创始人 Élisabeth Decrey Warner 领导组织至 2017 年底，现任总监为 Alain Délétroz（2018 年起）。其核心方法是绕过"国家缔约"框架，直接与武装团体事实当局进行多年信任接触，邀请其以政治与军事领导人身份在日内瓦公开仪式上签署《承诺书》（Deed of Commitment），由日内瓦共和国与州政府作为保管方存档、Geneva Call 作为见证会签并持续监督履约。整个工作依据 1949 年《日内瓦四公约》共同第 3 条展开，且不以改变武装团体法律地位为目的。

## 二、里程碑与事实（可追溯）

- **1998**：Geneva Call 创立，初衷是补全《渥太华禁雷公约》无法覆盖非国家武装方的空白。
- **2000-01**：瑞士禁雷运动在日内瓦举办首个专门面向非国家行为体的禁雷会议，Geneva Call 正式启动。
- **2001**：推出首份《完全禁止杀伤人员地雷承诺书》（first Deed of Commitment to totally ban landmines）。
- **2004 起**：开展消除武装冲突中性暴力与性别歧视的工作。
- **2010-01**：推出第二份《保护武装冲突中儿童与教育承诺书》。
- **2012**：发起《禁止性暴力与消除性别歧视承诺书》。
- **2018**：启动保护武装冲突中卫生保健的接触并推出相应承诺书。
- **2021**：发起《防止饥饿与处理冲突相关食物不安全承诺书》。
- **累计规模（官网专题页）**：迄今已有 70 个 AGDAs 在四个专题签署承诺书；分项为——禁止杀伤人员地雷 54 个、保护儿童与教育 31 个、禁止性暴力与性别歧视 25 个、保护卫生保健 5 个；2000 年起在二十多个国家开展工作；在部分案例中，武装团体的承诺为其所在国家加入《渥太华禁雷公约》创造了条件。
- **履约监督**：签署后配套实施计划与定期报告，Geneva Call 通过实地存在、自我报告与第三方交叉核验；仅在最严重且穷尽其他途径时才考虑中止对话并公开报告，官网称此情形迄今未发生。

## 三、待解命题（Open statement）

本课题为和平建设/人道接触组织追踪，无自然的数学形式化表述；`Topic.lean` 中 `candidateStatement : Prop := True` 仅为占位开放目标。可将"如何使无法缔约的非国家武装行为体自愿承担并履行国际人道规范"作为待研究的制度设计命题，留待后续讨论，本仓不给出证明。

## 四、预期贡献

- 系统记录一种独特的和平建设机制：把"国家间条约"无法覆盖的武装团体作为接触对象，以自愿公开承诺 + 监督履约推动行为改变。
- 为追踪和平奖候选提供可核验的组织史、方法与量化签署数据。
- 与已建档的国家缔约型裁军/人道机制形成对照，澄清主体边界。

## 五、局限与风险

- Geneva Call 是民间 NGO，其承诺对武装团体无法律强制力，履约依赖持续接触与监督，个别违约需个案核验。
- 本仓未检索到可公开核实的诺贝尔和平奖正式提名记录；组织迄今未获诺贝尔和平奖。
- 部分签署计数随官网版本更新，以官网最新页面为准。
- 政治敏感：本仓仅客观记录组织活动与公开数据，不对任何冲突方的政治立场作评价。

## 六、与已建档方向的划界

- 与 **ICBL/《渥太华禁雷公约》（1997 年诺贝尔和平奖）** 区分：ICBL 推动**国家**缔约，Geneva Call 面向**无法缔约的非国家武装方**。
- 与 **ICRC（1917/1944/1963 已获奖）、Amnesty International（1977）、ICAN（2017）** 等已获奖或已建档组织区分，主体与方法不同。
- 与本账号已建档的 1949 日内瓦四公约/IHL 制度追踪库、HD Centre 私人调解库相区分，三者为不同对象。

## 七、关键资料 References

- Geneva Call — How we work（方法、历史、承诺书机制、共同第3条）：https://www.genevacall.org/how-we-work
- Geneva Call — Thematic areas（签署分项计数、各 Deed 年份）：https://www.genevacall.org/areas-of-intervention/
- Deed of Commitment — Banning anti-personnel mines（PDF）：https://www.genevacall.org/wp-content/uploads/2023/07/Official-DoC-Banning-anti-personnel-mines.pdf
- Deed of Commitment — Protecting children in armed conflict（PDF）：https://www.genevacall.org/wp-content/uploads/2023/07/Official-DoC-Protecting-children-in-armed-conflict.pdf
- Deed of Commitment — Prohibiting sexual violence and gender discrimination（PDF）：https://www.genevacall.org/wp-content/uploads/2023/07/Official-DoC-Prohibiting-sexual-violence-and-gender-discrimination.pdf
- Deed of Commitment — Protecting health care in armed conflict（PDF）：https://www.genevacall.org/wp-content/uploads/2023/07/Official-DoC-Protecting-health-care-in-armed-conflict.pdf
- Deed of Commitment — Preventing starvation and addressing conflict-related food insecurity（PDF）：https://www.genevacall.org/wp-content/uploads/2023/07/Official-DoC-Preventing-Starvation-And-Adressing-Conflict-Related-Food-Insecurity.pdf
- 国际禁雷运动 ICBL（渥太华公约主体）：https://www.icbl.org
- 诺贝尔和平奖官方名录：https://www.nobelprize.org/prizes/peace/

## 八、仓库结构

```
.
├── README.md        # 本文件（中文摘要）
├── README.en.md    # 英文摘要（与中文章节逐条对齐）
├── Topic.lean      # Lean 4 开放命题 stub（sorry，未证明）
├── lakefile.toml   # Lake 构建配置（lean_lib 名 NobelDaily）
├── lean-toolchain  # leanprover/lean4:v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md    # 0.1.0 初始条目（中英双语）
```

## 九、许可

本仓库内容以 Apache-2.0 许可发布。选题档案仅作研究与跟踪用途，不代表任何官方立场。
