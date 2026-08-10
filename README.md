# 数学建模竞赛 AI Agent 工作流系统

## 系统概述

本系统为数学建模国赛（主攻B题，备选A题）设计的多Agent协作工作流。由人类建模手担任队长和最终决策者，4个AI Agent担任助手，各司其职。

## 团队结构

```
你（建模手/队长）
    │
    ├── Manager Agent（总控）
    │     ├── 任务分配
    │     ├── 进度管控
    │     ├── 质量审核
    │     └── 决策支持
    │
    ├── Modeling Agent（建模）
    │     ├── 问题抽象
    │     ├── 模型选择
    │     ├── 公式推导
    │     └── 假设论证
    │
    ├── Coding Agent（编程）
    │     ├── 数据处理
    │     ├── 模型实现
    │     ├── 结果可视化
    │     └── 敏感性分析
    │
    └── Paper Agent（论文）
          ├── 文献整理
          ├── 论文撰写
          ├── 格式规范
          └── 质量检查
```

## 项目目录

```
数模国赛/
├── agents/                      # Agent角色定义
│   ├── manager_agent.md         # 总控Agent
│   ├── modeling_agent.md        # 建模Agent
│   ├── coding_agent.md          # 编程Agent
│   └── paper_agent.md           # 论文Agent
├── knowledge/                   # 知识库
│   ├── models/                  # 数学模型知识卡片
│   ├── papers/                  # 国赛优秀论文
│   ├── past_problems/           # 历年赛题分析
│   └── notes/                   # 个人建模笔记
├── workflows/                   # 工作流定义
│   ├── problem_analysis.md      # 赛题分析流程
│   ├── modeling_workflow.md     # 建模流程
│   └── paper_workflow.md        # 论文流程
├── templates/                   # 文档模板
│   ├── model_template.md        # 模型文档模板
│   └── paper_outline.md         # 论文大纲模板
├── data/                        # 比赛数据
├── code/                        # 代码目录
├── output/                      # 输出结果
└── README.md                    # 本文件
```

## 使用方式

### 赛前训练期（现在）
1. 积累模型知识到 `knowledge/models/`
2. 分析和收藏优秀论文到 `knowledge/papers/`
3. 在 `knowledge/notes/` 写个人心得
4. 用历年赛题演练完整工作流

### 比赛期间（3天）
1. 拿到赛题 → 触发 `workflows/problem_analysis.md`
2. 确定选题 → 触发 `workflows/modeling_workflow.md`
3. 模型完成 → 触发 `workflows/paper_workflow.md`

### 命令约定
在对话中直接说：
- "开始赛题分析" → Manager 启动选题流程
- "建模 Agent 分析问题一" → 直接调用 Modeling Agent
- "编程 Agent 实现这个模型" → 直接调用 Coding Agent
- "论文 Agent 写摘要" → 直接调用 Paper Agent
- "保存记忆" → 将本次对话关键内容存档
