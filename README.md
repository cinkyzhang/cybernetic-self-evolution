# 🎛️ Cybernetic Self-Evolution v2.0

**工程控制论驱动的AI Agent自进化系统**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Hermes Agent](https://img.shields.io/badge/Hermes-Agent-green.svg)](https://hermes-agent.nousresearch.com)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Compatible-orange.svg)](https://clawhub.ai)

> 将钱学森《工程控制论》的核心思想——负反馈、PID控制、卡尔曼滤波、李雅普诺夫稳定性、自适应控制——映射到AI Agent的自我进化系统中，实现结构化、可量化、抗振荡的持续改进。

## 🎯 这是什么？

这是一个为 [Hermes Agent](https://hermes-agent.nousresearch.com) 和 [OpenClaw](https://clawhub.ai) 设计的自进化Skill。它把AI Agent自身建模为一个控制系统，用工程控制论的方法论来驱动Agent的持续改进。

**核心思想**：Agent的自我进化不应该是"随机试错"，而应该像工程系统一样——有反馈、有阈值、有稳定性保障、有自适应能力。

## 🔧 系统架构

```
参考输入r(t) = 用户目标/期望
被控对象    = Agent的能力/知识状态
控制器      = 推理引擎 + 技能系统
执行器      = 工具调用 + 文本输出
传感器      = 用户反馈 + 任务结果
反馈回路    = 记忆系统 + 积分控制表
```

## 🗝️ 七把钥匙

融合钱学森工程控制论的七大核心概念：

| # | 概念 | 控制论原理 | Agent进化应用 |
|---|------|-----------|--------------|
| 1 | **负反馈闭环** | 消除偏差，趋于稳定 | 每次行动后复盘，测量偏差，调整下一步 |
| 2 | **稳定性优先** | 增益/相位裕度 | 宁可慢不要崩，不要一次改太多 |
| 3 | **LQR最优思维** | 资源受限下的最优控制 | 不是"做到最好"，而是"最有效率的进步" |
| 4 | **卡尔曼滤波** | 不确定性下的状态估计 | 不过度相信直觉，也不过度依赖外部评价 |
| 5 | **自适应控制** | 边飞边造翅膀 | 环境变了策略也要变，定期重评估 |
| 6 | **系统工程** | 总体最优而非局部最优 | 避免木桶效应，平衡发展 |
| 7 | **人机协同** | 人的判断+机的精度 | 用户做决策，Agent做执行 |

## ⚙️ 四大核心机制

1. **前馈（Feedforward）** —— 把错误堵在发生之前
2. **积分控制（Integral Control）** —— 该改的改，不该改的别乱改
3. **层级分离** —— 原则进记忆，步骤进技能
4. **自监控（Self-Monitoring）** —— 交付前过自己的闸门

## 📦 安装

### Hermes Agent
```bash
hermes skills install github:cinkyzhang/cybernetic-self-evolution
```

### OpenClaw
本技能遵循 OpenClaw SKILL.md 格式规范，可直接通过 ClawHub 注册发布。

## 📁 项目结构

```
cybernetic-self-evolution/
├── SKILL.md                          # 核心技能文档（Hermes + OpenClaw 双平台）
├── README.md                         # 项目说明
├── LICENSE                           # MIT License
├── docs/
│   ├── project-references.md         # 项目参考来源
│   └── theory-background.md          # 理论背景
├── examples/
│   └── usage-examples.md             # 使用示例
├── references/
│   └── integral-control-table.md     # 积分控制表参考
└── life/
    └── engineering-cybernetics-for-life.md  # 工程控制论人生应用指南
```

## 🔬 研究基础

- 钱学森《工程控制论》(1954)
- Wiener《控制论》(1948)
- MIRI AI Safety Research
- Stanford/ MIT Meta-Learning
- DeepMind Continual Learning

## 📄 License

MIT License - 自由使用、修改、分发。

---

*工程控制论不只是一门学科，它是一种思维方式——用系统的、可量化的、抗振荡的方法来驱动持续改进。*
