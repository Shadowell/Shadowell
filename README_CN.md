## 关于我 &nbsp;·&nbsp; <sub><a href="README.md">English</a> | <strong>简体中文</strong></sub>

<p>
  <a href="https://platform.worldquantbrain.com/profile/public/FJ90804"><img src="https://img.shields.io/badge/WorldQuant_BRAIN-FJ90804-002D62?style=flat-square" alt="WorldQuant BRAIN"/></a>
  <a href="https://huggingface.co/Shadowell"><img src="https://img.shields.io/badge/HuggingFace-Shadowell-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="HuggingFace"/></a>
  <a href="https://www.kaggle.com/shadowell888"><img src="https://img.shields.io/badge/Kaggle-Competitions_Expert-7B61FF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle Competitions Expert"/></a>
</p>

我是一名专注于**端到端量化研究基础设施、大数据管道与 AI 驱动交易系统**的**大数据开发工程师**。

> **终极目标与核心理念**：依托自主推理与控制（ARC）的核心理念，我的最高目标是打造具备自演进能力的自主 Agent 系统，使其能够在极其复杂的金融环境中实现独立的环境探索、持续的策略探索与稳健的交易执行。

### 核心基础设施与技术栈

<p>
  <img src="https://img.shields.io/badge/Apache%20Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white" alt="Flink"/>
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka"/>
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Spark"/>
  <img src="https://img.shields.io/badge/Apache%20Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black" alt="Hive"/>
  <img src="https://img.shields.io/badge/Apache%20Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black" alt="Hadoop"/>
  <img src="https://img.shields.io/badge/Apache%20HBase-900000?style=flat-square&logo=apache&logoColor=white" alt="HBase"/>
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/ClickHouse-FFCC00?style=flat-square&logo=clickhouse&logoColor=black" alt="ClickHouse"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Scala-DC322F?style=flat-square&logo=scala&logoColor=white" alt="Scala"/>
</p>

- **实时流处理**：Tick/Bar 实时流处理 · Flink SQL · 大状态 Checkpoint 调优
- **PB 级离线数仓**：`ODS ➔ DWD ➔ DWS` 分层建模与批处理
- **任务调度与链路治理**：自研分布式调度系统 · 千级任务 DAG 依赖治理 · SLA 保障与自动补算/重跑
- **量化执行**：执行网关 · 实时风控

---

## 🏆 成就

- 🥇 **[WorldQuant Challenge®](https://platform.worldquantbrain.com/profile/public/FJ90804)** — **金牌荣誉 (Gold Level)**（10,000+ 积分）
  - 在 WorldQuant BRAIN 持续构建高夏普、低相关性的市场中性量化 Alpha 因子，获得 **Research Consultant（研究顾问）** 签约资格。
  <br/>
  <img src="./assets/worldquant-challenge-gold-level.png" alt="WorldQuant Challenge 金牌证书" width="600" />

- 🟣 **[Kaggle Competitions Expert（竞赛专家）](https://www.kaggle.com/shadowell888)**（`shadowell888`）— 加入 Kaggle 仅 4 个月即跨领域斩获 **2 枚竞赛铜牌**晋升。

- 🥉 **[ARC Prize 2026 - ARC-AGI-2 (Kaggle)](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2)** — **Kaggle 铜牌 (Bronze Medal)**（最终排名 **178** / 3,543，前 **5.02%**）
  - 面向通用流体智能与抽象推理程序合成的 ARC Prize 2026 核心基准竞赛。
  <br/>
  <img src="./assets/kaggle-arc-agi-2-bronze-certificate.png" alt="Kaggle ARC Prize 2026 - ARC-AGI-2 铜牌证书" width="600" />

- 🥉 **[RSNA Knee Abnormality Detection (Kaggle)](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection)** — **Kaggle 铜牌 (Bronze Medal)**（最终排名 **558** / 6,299，前 **8.86%**）
  - 多模态 3D 膝关节 MRI 12 类临床异常检测；依托多实例学习（MIL）与集成策略在 Private 榜实现 **+248 位跃升**（806 → 558）。
  <br/>
  <img src="./assets/kaggle-rsna-bronze-certificate.png" alt="Kaggle RSNA 铜牌证书" width="600" />

---

## 我在构建与探索的有趣项目

### 自主 AI Agent 与程序合成

#### [HyperTrade](https://github.com/Shadowell/HyperTrade)

面向多资产量化研究与策略孵化的受治理 Agent Runtime，由通用 **ARC (Autonomous Research Core)** 控制内核驱动，实现从自然语言目标到自演进策略研发与模拟盘自动上线的全流程闭环：

- **MCTS & MAP-Elites 搜寻引擎**：基于蒙特卡洛树搜索与质量-多样性（Quality-Diversity）网格，在策略代码 AST 节点树上高维探索解空间，防止早熟收敛。
- **红蓝对抗博弈 (Adversarial Red-Teaming)**：蓝队生成策略与代码突变，红队施加黑天鹅、流动性踩踏与宽止损陷阱攻防测试，确保策略健壮性。
- **多 Regime 定量因果归因 & Reflexion 账本**：拆解牛熊震荡市场下的性能表现，提取结构化否定约束注入进化 Prompt。
- **Voyager 技能蒸馏与模拟盘孵化**：自动提取优良子函数注册为不可变技能库，通过攻防测试的策略自动部署上线模拟盘运行。

#### [HyperARC](https://github.com/Shadowell/HyperARC) · 私有研究

**竞赛项目：** [ARC-AGI-2 (Kaggle)](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2) · [ARC-AGI-3 (Kaggle)](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3) · [ARC Prize 2026](https://arcprize.org/competitions/2026)

面向 ARC-AGI-1/2/3 全系列基准的自主程序合成与交互式 Agent 推理系统：

- **网格变换 DSL 与并行 MCTS 求解**：自研 2D 空间图形算子原语（`rotate_90`、`flip_horizontal`、`replace_color`、`crop_bounding_box` 等），结合多线程 AST 树搜索引擎（`HyperARCParallelMCTSEngine`）。
- **自愈控制架与 100% 像素精确匹配**：具备自愈错误恢复机制（`HyperARCHarness`），要求合成程序在训练集上达成 100% 像素级精确匹配后方可预测测试集。
- **视觉状态抽象与轨迹评估**：结合视觉状态抽象、行动历史回溯、技能路由与轨迹评估。

### 量化策略与基础设施

- **BitPro** · 私有项目（[在线访客链接](https://bitpro.notenap.com/#visitor=0a11ef31098804c281b6c490508480df85a071ce321a7aa49043d7688b5a22c9)）— 量化数据平台与原生策略进化引擎，统一行情同步、同构回测、模拟与实盘执行及原生源码进化验证流程。
- **[Alpha](https://github.com/Shadowell/Alpha)** — 开源自演进 A 股选股系统，结合 Kronos K 线预测模型、Hermes Agent 循环与多阶段漏斗筛选流程。
- **[StockPro](https://github.com/Shadowell/StockPro)** — A 股研究与监控平台，涵盖实时行情接入、AI 股票评估、因子研究、策略研发与模拟交易。
- **[QuantBase](https://github.com/Shadowell/QuantBase)** — 开源量化研究工作台，专注于真实市场数据分析、稳健的回测引擎、模拟交易验证、信号审计与风控优先策略开发。
