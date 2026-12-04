# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

### Removed

- `fiction/`（番茄连载机制）迁至 quanttide-insight-of-fiction-production

- `market/index.md`：白话总结——我们在商业上关心的四件事与他们是一件事（无路径引用）；myst toc 同步为全量新目录（六域 21 篇）
- `work/` 分拆收口：`business.md`（业务）与 `visibility-and-emergence.md`（库存可见性）移入 `market/`，README、index 同步
- 目录重组：`default/` 十篇归位——`math/` 新建收 meta、math 两篇，`org/` 收 qtfounder-think、self-reward，`work/` 收四篇，`market/` 新建收 business-security、friction-as-baseline；人机分工创新、商业安全感、商业模式与摩擦感三个中文文件名改英文；README 改为主线＋域导航，index 改为四步论证读法（20 篇全收录）
- `default/显性化与系统涌现.md` → `default/visibility-and-emergence.md`（改英文名）并重写：纠正次序（先调用后日志），收进次序与边界，结论落到「拆一件旧作品当案例」

- `default/显性化与系统涌现.md` 归位，自 context 待归位区迁入

### Added

- `default/` 四篇（qtfounder-think、人机分工创新、商业安全感、商业模式与摩擦感）与 `fiction/番茄连载机制.md`：自 `data/context` 按资产契约迁入

### Removed

- `qtgame-war/` 分区（game/ 玩法 1 篇 + code/ 系统设计 13 篇）迁出为独立仓 `quanttide-insight-of-war-gaming`；index、README 与 `myst.yml` 目录同步

### 新增

- `default/math.md`、`default/meta.md`：10-29 日志分诊出的两条洞察（数学学习策略、分类与定义的思维方式），自 `data/context/default/insight/` 由 `qtfounder asset maintain` 迁入
- `default/`：`self-reward-origin.md`、`random-extraction-mechanism.md`、`reflection-quality.md` 三条，自 `data/context` 分诊后由 `qtfounder asset maintain` 迁入

### 移除

- `qtgame-war/code/roadmap.md`：开发顺序归路线图仓，洞察层不再承载近景排法

### 变更

- `org/` 三篇改为成篇体例：背景与问题、判断、机制、边界、结论；不再按已确认/假说分节，判断的可信度写进「边界」
- `work/` 三篇与 `qtgame-war/game/index.md` 同步改为成篇体例，全仓不再保留按假说分节的洞察
- 移除 `work/ai.md`：内容已吸收进论文《人机协作：从生产转向治理》，洞察层不再重复展开

### 新增

- `life/pressure-and-decision.md`：压力是报警器——反复出现的压力模式指向流程、授权或沟通机制的漏洞；自 `data/context/life/insight/` 提炼，按成篇体例改写
- `life/work-life-balance.md`：边界问题源于身份未分——困难不在时间分配，在创始人与个体两种身份同时在场；自 `data/context/life/insight/` 提炼，按成篇体例改写
- `work/language.md`：语言——词的错在语境归属，不在词本身；契约标词的领域，文档头声明自己的领域，规则就能机判
- 新增 `org/`：组织洞察三篇（创始人角色、开源公司与复制组织、消除摩擦的平台），自个人日志集的洞察底稿提炼，只留可被推翻的命题
- 新增 `qtgame-war/code/index.md`：游戏《迷雾中的司令部》的六条机制判断（确定性、档案、认知层、驱动层、大模型边界、界面不直读真相），内容自路线图稿件中抽出，只留能被推翻的认识
- 初始化洞察仓库：`README.md`、`index.md`（入口，待补充）、`myst.yml`
- 迁入 `work/`：工作主线洞察四篇（AI、业务、创作、平台），源自 `data/context/work/insight/`；其中 AI 篇的内容已并入论文《人机协作：从生产转向治理》
