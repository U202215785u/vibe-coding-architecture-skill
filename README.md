# Vibe Coding 架构思维 Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> Kimi Code CLI 的 Skill 扩展，提供 Vibe Coding 架构思维的提示词模板、实战案例与检查清单。

## 简介

本 Skill 基于《Vibe Coding 第二讲：像架构师一样用 AI 做复杂产品》的四大核心架构思维：

1. **模块化拆分** — 将复杂系统分解为独立、高内聚、低耦合的功能模块
2. **三层防御** — 构建界面层、逻辑层、数据层的三级防护机制
3. **先画蓝图再动手** — 编码前先设计系统架构图、流程图和数据流图
4. **签对接合同** — 明确输入输出格式、字段定义和边界条件

## 适用场景

- 从零规划系统架构
- 模块化拆分项目
- 设计防御体系
- 绘制技术蓝图
- 定义接口契约
- AI 辅助编程与代码审查
- 系统重构与 API 设计

## 目录结构

```
vibe-coding-architecture-skill/
├── SKILL.md                          # Skill 主文件（元数据 + 概述）
├── references/
│   ├── prompt-templates.md           # 12 个可直接复制的提示词模板
│   ├── practical-cases.md            # 任务管理系统完整实战案例
│   ├── common-traps.md               # 10 个典型架构陷阱与对策
│   └── checklists.md                 # 4 张可打印的快速检查清单
└── README.md                         # 本文件
```

## 使用方法

### 在 Kimi Code CLI 中使用

1. 将本仓库克隆到 Kimi 的 skills 目录：
   ```bash
   # macOS / Linux
   git clone https://github.com/YOUR_USERNAME/vibe-coding-architecture-skill.git \
     ~/.config/kimi/skills/vibe-coding-architecture

   # Windows
   git clone https://github.com/YOUR_USERNAME/vibe-coding-architecture-skill.git \
     %APPDATA%\Code\User\globalStorage\moonshot-ai.kimi-code\bin\kimi_internal\kimi_cli\skills\vibe-coding-architecture
   ```

2. 在 Kimi Code CLI 中通过 `@vibe-coding-architecture` 调用本 Skill。

### 直接阅读参考

- **新项目启动**：先阅读 [`references/practical-cases.md`](references/practical-cases.md)，按步骤 1-5 执行
- **具体任务**：按任务类型阅读 [`references/prompt-templates.md`](references/prompt-templates.md)，复制对应模板
- **代码审查**：阅读 [`references/common-traps.md`](references/common-traps.md)，逐条排查
- **提交/上线前**：阅读 [`references/checklists.md`](references/checklists.md)，逐项勾选

## 核心内容速览

### 提示词模板（12 个）

| 方法 | 场景 | 模板数量 |
|------|------|----------|
| 模块化拆分 | 新项目规划 / 现有项目重构 / AI 自检质量 | 3 |
| 三层防御 | 从零搭建 / 补全防御 / 测试用例生成 | 3 |
| 蓝图先行 | 项目启动 / 增量迭代 / Mermaid 架构图 | 3 |
| 接口合同 | API 规范 / AI 代码生成合同 / 模块间通信契约 | 3 |

### 实战案例

以"任务管理系统"为例，完整演示四大思维串联运用：

1. **画蓝图** → 模块划分、数据流、状态管理、技术栈
2. **模块化拆分** → 生成目录结构与类型定义
3. **签接口合同** → TaskService 接口、错误码、边界条件
4. **三层防御** → 界面层 + 逻辑层 + 数据层防御代码
5. **一键串联** → 万能提示词实战版

### 常见陷阱（10 个）

全栈耦合、防御真空、蓝图缺失、合同模糊、过度设计、忽视可观测性、状态爆炸、安全后补、单点依赖、文档负债

### 快速检查清单（4 张）

- 项目启动前（6 项）
- 功能迭代前（6 项）
- 代码提交前（6 项）
- 上线前（6 项）

## 贡献

欢迎提交 Issue 和 Pull Request 来完善提示词模板、补充实战案例或修正陷阱对策。

## 许可证

MIT License
