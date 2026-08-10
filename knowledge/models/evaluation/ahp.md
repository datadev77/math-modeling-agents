# 层次分析法（AHP）

## 模型类别
- 评价模型

## 解决什么问题
将主观的多因素比较转化为定量权重，用于多方案择优或多指标综合评价。

## 数学思想
两两比较代替直接打分——人对"两样东西谁更重要"的判断比"直接给权重"更可靠。构建判断矩阵 → 求特征向量 → 得到权重 → 一致性检验确保不自相矛盾。

## 核心公式

**判断矩阵 A**（n×n，a_ij 表示 i 比 j 的重要程度，1-9标度）：

| 标度 | 含义 |
|------|------|
| 1 | 同等重要 |
| 3 | 稍微重要 |
| 5 | 明显重要 |
| 7 | 强烈重要 |
| 9 | 极端重要 |
| 2,4,6,8 | 中间值 |

**权重向量**：A·w = λ_max·w，w 为特征向量归一化后即权重

**一致性检验**：CI = (λ_max - n)/(n-1)，CR = CI / RI < 0.1 通过

## 适用场景
- 多方案选择（选址、选供应商、选方案）
- 多指标综合评价（绩效、风险评估）
- 与其他评价模型（TOPSIS）配合确定权重

## 不适用场景
- 指标过多（n>9 时两两比较工作量爆炸，改用熵权法或CRITIC）
- 有客观数据可用时（直接用熵权法更客观）
- 专家意见高度不一致（改用模糊综合评价）

## 优点
- 简单直观，评审老师容易理解
- 一致性检验保证判断不自相矛盾
- 国赛中使用成熟，不会被认为方法不当

## 缺点
- 主观性强（依赖专家打分）
- 指标数量受限
- 标度选择影响结果

## 国赛案例
| 年份 | 题号 | 题目 | 如何使用该模型 |
|------|------|------|---------------|
| - | - | 待补充 | - |

## Python 实现
```python
import numpy as np

def ahp(judgment_matrix):
    """AHP层次分析法
    Args:
        judgment_matrix: n×n判断矩阵
    Returns:
        weights: 权重向量
        cr: 一致性比率
    """
    n = judgment_matrix.shape[0]
    
    # 特征值和特征向量
    eigenvalues, eigenvectors = np.linalg.eig(judgment_matrix)
    max_eigenvalue = np.max(eigenvalues.real)
    max_eigenvector = eigenvectors[:, np.argmax(eigenvalues.real)].real
    
    # 归一化得到权重
    weights = max_eigenvector / np.sum(max_eigenvector)
    
    # 一致性检验
    RI = [0, 0, 0.58, 0.90, 1.12, 1.24, 1.32, 1.41, 1.45, 1.49]  # n=1~10
    CI = (max_eigenvalue - n) / (n - 1)
    CR = CI / RI[n - 1] if n <= 10 else CI / 1.49
    
    return weights, CR

# 使用示例
A = np.array([[1, 3, 5],
              [1/3, 1, 2],
              [1/5, 1/2, 1]])
weights, cr = ahp(A)
print(f"权重: {weights}")
print(f"CR: {cr:.4f}, {'通过' if cr < 0.1 else '不通过'}")
```

## 注意事项
- 判断矩阵必须互反（a_ij = 1/a_ji）
- CR > 0.1 必须调整判断矩阵，不能强行使用
- 1-9标度不是绝对的，5标度或7标度也可以
- 论文中必须展示判断矩阵和一致性检验结果
