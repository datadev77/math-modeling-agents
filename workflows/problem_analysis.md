# 赛题分析工作流

## 阶段目标
从拿到赛题到确定选题，输出选题分析报告。

## 步骤

### Step 1: 赛题解读（30min）
- Manager Agent 读取赛题 PDF
- 提取：背景、问题列表、给定数据、约束条件
- 输出《赛题核心信息提取表》

### Step 2: 可行性分析（30min）
- Modeling Agent 分析每道题适合的模型
- Coding Agent 评估数据是否足够支撑建模
- Manager 汇总打分

### Step 3: 选题决策（20min）
- Manager 给出 A/B 题对比表
- 你（队长）做最终选择
- 锁定选题

### Step 4: 任务拆解（20min）
- Manager 将选定题目拆为子任务
- 分配给各 Agent
- 设定每个任务的预期产出和截止时间
