# 数学建模模型知识库

## 使用说明
每个模型一个 markdown 文件，放在对应分类目录下。随着学习不断补充。模板见 `templates/model_template.md`。

## 模型分类

### 预测模型 `prediction/`
根据历史数据推断未来趋势。

| 模型 | 文件 | 学习状态 |
|------|------|---------|
| 线性回归 | `linear_regression.md` | ⬜ |
| 多元回归 | `multiple_regression.md` | ⬜ |
| ARIMA | `arima.md` | ⬜ |
| 灰色预测 GM(1,1) | `gm11.md` | ⬜ |
| LSTM | `lstm.md` | ⬜ |

### 机理模型 `mechanism/`
探究系统内在因果关系和变化规律（A题核心）。

| 模型 | 文件 | 学习状态 |
|------|------|---------|
| Logistic 增长 | `logistic.md` | ⬜ |
| SIR 传染病 | `sir.md` | ⬜ |
| 微分方程（ODE/PDE） | `ode_pde.md` | ⬜ |

### 评价模型 `evaluation/`
多指标综合打分、排名、决策。

| 模型 | 文件 | 学习状态 |
|------|------|---------|
| 层次分析法（AHP） | `ahp.md` | ✅ |
| 熵权法 | `entropy_weight.md` | ⬜ |
| TOPSIS | `topsis.md` | ⬜ |

### 优化模型 `optimization/`
在约束下求最优解（B题核心）。

| 模型 | 文件 | 学习状态 |
|------|------|---------|
| 线性规划 | `linear_programming.md` | ⬜ |
| 整数规划 | `integer_programming.md` | ⬜ |
| 遗传算法（GA） | `genetic_algorithm.md` | ⬜ |
| 粒子群算法（PSO） | `pso.md` | ⬜ |
| 蚁群算法（ACO） | `ant_colony.md` | ⬜ |
| 模拟退火（SA） | `simulated_annealing.md` | ⬜ |

> ⬜ 待学习 &nbsp;&nbsp; 🔄 学习中 &nbsp;&nbsp; ✅ 已完成
