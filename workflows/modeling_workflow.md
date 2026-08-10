# 建模工作流

## 阶段目标
从任务分配到模型确定，输出完整的模型方案和求解结果。

## 步骤

### Step 1: 子问题建模（并行）
对每个子问题：
1. Modeling Agent 分析问题 → 给出候选模型 + 假设 + 公式
2. 你审核模型选择和假设合理性
3. Modeling Agent 完善推导

### Step 2: Coding Agent 接手（每个子问题）
1. 理解 Modeling Agent 的输出
2. 数据预处理
3. 实现模型 → 输出数值结果
4. 如有偏差，反馈给 Modeling Agent 调整

### Step 3: 模型检验
- Coding Agent 做敏感性分析
- Modeling Agent 评估结果合理性
- 如需调整模型，回到 Step 1

### Step 4: 结果确认
- Manager 汇总所有子问题结果
- 检查逻辑一致性
- 确认可以交付给 Paper Agent
