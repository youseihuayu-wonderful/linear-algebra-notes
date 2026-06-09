# 线性代数学习框架（PhD 预备级）

> **目标读者**：零基础起步，目标 Master's → PhD。
> **完成标准**：能读懂研究生数学教材中的线性代数应用，能独立写证明，能在 NumPy/Python 中实现核心算法。
> **总时长**：约 **16–20 周**（每周 8–12 小时投入）。

---

## 🎯 学习哲学

每一个概念必须经过三层：

```mermaid
graph LR
    A[Intuition 直觉<br/>几何/可视化] --> B[Definition 定义<br/>严谨陈述]
    B --> C[Proof 证明<br/>推导定理]
    C --> D[Computation 计算<br/>手算 + NumPy]
    D --> E[Application 应用<br/>跨领域联系]
```

**铁律：**
- ❌ 不允许"会算但不知道为什么"
- ❌ 不允许跳过证明
- ✅ 每个定理要么自己证一遍，要么完整读懂证明
- ✅ 每周做 ≥ 10 道习题（含 ≥ 3 道证明题）

---

## 📚 三本主教材分工

| 教材 | 角色 | 怎么用 |
|---|---|---|
| **3Blue1Brown — Essence of Linear Algebra** (YouTube) | 直觉引擎 | 每个新概念**先看视频** |
| **Gilbert Strang — Introduction to Linear Algebra (5th ed.)** | 主线 | 系统学习 + 计算练习；配套 MIT 18.06 视频 |
| **Sheldon Axler — Linear Algebra Done Right (4th ed.)** | 证明提升 | 主教材每章学完后，读 Axler 对应章节，做证明题 |

**辅助：**
- **Hoffman & Kunze — Linear Algebra**（高级参考，PhD 必备的严谨度）
- **Trefethen & Bau — Numerical Linear Algebra**（后期数值方向时用）

---

## 🗺️ 完整路线图（10 个阶段 / 16 周）

```mermaid
graph TD
    subgraph 第一部分 基础 [4周]
        S1[Week 1-2<br/>Stage 1: 向量与向量空间]
        S2[Week 3-4<br/>Stage 2: 线性方程组与矩阵]
    end
    subgraph 第二部分 结构 [4周]
        S3[Week 5-6<br/>Stage 3: 线性变换]
        S4[Week 7-8<br/>Stage 4: 子空间/基/维数]
    end
    subgraph 第三部分 不变量 [4周]
        S5[Week 9<br/>Stage 5: 行列式]
        S6[Week 10-11<br/>Stage 6: 特征值与特征向量]
        S7[Week 12<br/>Stage 7: 内积空间与正交性]
    end
    subgraph 第四部分 高级 [4周]
        S8[Week 13-14<br/>Stage 8: 对角化与谱定理]
        S9[Week 15<br/>Stage 9: SVD 与二次型]
        S10[Week 16<br/>Stage 10: 抽象向量空间 + Jordan 标准型]
    end
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10
    S10 --> Next[进阶方向：<br/>泛函分析 / 数值线代 / 表示论]
```

---

## Stage 1: 向量与向量空间（Week 1-2）

### 直觉目标
- 向量的三种视角：箭头 / 数列 / 抽象元素
- 向量加法 = 平行四边形法则
- 数乘 = 缩放

### 必须掌握的定义
- 向量空间的 **8 条公理**
- 域（field） $\mathbb{R}, \mathbb{C}$
- 子空间（subspace）的判定（封闭性 + 含零元）

### 必须会证的定理
1. 零元唯一性
2. 加法逆元唯一性
3. $0 \cdot v = 0$
4. $(-1) \cdot v = -v$
5. 子空间判定定理

### 教材
- Strang Ch.1
- Axler Ch.1, 1.A–1.C

### 计算练习
- $\mathbb{R}^n$ 中的向量运算
- 用 NumPy 验证公理

### 里程碑测试
> 不看书，独立写出 8 条公理并证明 5 条基本性质。

---

## Stage 2: 线性方程组与矩阵（Week 3-4）

### 直觉目标
- 解方程组 = 求多个超平面的交点
- 矩阵乘法 = 复合线性映射（先学这个，再学列乘法）

### 必须掌握的定义
- 矩阵、行向量、列向量
- 矩阵乘法（**两种视角**：行×列点积 / 列的线性组合）
- 高斯消元（Gaussian elimination）、行简化阶梯形（RREF）
- LU 分解
- 矩阵的逆、初等矩阵

### 必须会证的定理
1. RREF 的唯一性
2. $(AB)^{-1} = B^{-1}A^{-1}$
3. 方程 $Ax = b$ 有解 $\iff b \in \text{Col}(A)$

### 教材
- Strang Ch.2, Ch.3
- MIT 18.06 Lectures 1-7

### 计算练习
- 手算高斯消元（至少 5 题）
- 手算矩阵求逆（伴随矩阵 / 增广矩阵两种方法）
- NumPy: `np.linalg.solve`, `np.linalg.inv`

### 里程碑测试
> 给一个 $3 \times 3$ 系统，手算 RREF + 解 + 验证。

---

## Stage 3: 线性变换（Week 5-6）

### 直觉目标
- 矩阵 = 线性变换在某组基下的"坐标表示"
- 3Blue1Brown Ep.3-4 是黄金内容，反复看

### 必须掌握的定义
- 线性映射 $T: V \to W$ 的定义（保加法、保数乘）
- 核（kernel）= 零空间（null space）
- 像（image）= 列空间（column space）
- 同构（isomorphism）
- 复合映射 = 矩阵乘法

### 必须会证的定理
1. **秩-零度定理**：$\dim(\ker T) + \dim(\text{im } T) = \dim V$
2. $T$ 是同构 $\iff$ $T$ 既单射又满射
3. 有限维向量空间中：单射 $\iff$ 满射（当 $\dim V = \dim W$）

### 教材
- Strang Ch.8
- **Axler Ch.3（重点！）** — 这一章是 Axler 的精华

### 里程碑测试
> 独立证明秩-零度定理。

---

## Stage 4: 子空间、基、维数（Week 7-8）

### 直觉目标
- 基 = 最小的"积木"集合
- 维数 = 自由度的数量
- 四个基本子空间（Strang 的"big picture"）

### 必须掌握的定义
- 线性组合、张成空间（span）
- 线性无关 / 线性相关
- 基（basis）、维数（dimension）
- 坐标 / 基变换矩阵
- **四个基本子空间**：$\text{Col}(A), \text{Null}(A), \text{Row}(A), \text{Null}(A^T)$

### 必须会证的定理
1. **替换定理**（Steinitz exchange lemma）
2. 同一向量空间的任意两组基大小相同（→ 维数良定义）
3. 任意子空间都有基
4. **基本子空间正交关系**：$\text{Row}(A) \perp \text{Null}(A)$，$\text{Col}(A) \perp \text{Null}(A^T)$

### 教材
- Strang Ch.3.4, Ch.4
- Axler Ch.2

### 里程碑测试
> 给定矩阵 $A$，找出四个基本子空间的基和维数。

---

## Stage 5: 行列式（Week 9）

### 直觉目标
- 行列式 = 线性变换对**有向体积**的缩放因子
- $\det = 0 \iff$ 变换把空间压扁了

### 必须掌握的定义
- 行列式的三个公理（多重线性、交替性、$\det I = 1$）
- 余子式展开（Laplace expansion）
- 排列定义 $\det A = \sum_\sigma \text{sgn}(\sigma) \prod a_{i,\sigma(i)}$

### 必须会证的定理
1. $\det(AB) = \det(A)\det(B)$
2. $\det(A^T) = \det(A)$
3. Cramer 法则
4. $A$ 可逆 $\iff \det A \neq 0$

### 教材
- Strang Ch.5
- Axler Ch.9（Axler 把行列式放后面，可以暂跳）

### ⚠️ 警告
行列式在 PhD 阶段会被**淡化**，但定义要熟。

---

## Stage 6: 特征值与特征向量（Week 10-11）

### 直觉目标
- 特征向量 = 变换下方向不变的向量
- 特征值 = 沿那个方向被拉伸的倍数

### 必须掌握的定义
- 特征值 $\lambda$、特征向量 $v$：$Av = \lambda v$
- 特征多项式 $p_A(\lambda) = \det(A - \lambda I)$
- 代数重数 vs. 几何重数
- 相似矩阵（similar matrices）

### 必须会证的定理
1. 相似矩阵有相同特征值
2. 不同特征值对应的特征向量线性无关
3. **Cayley-Hamilton 定理**：$p_A(A) = 0$

### 教材
- Strang Ch.6
- Axler Ch.5（极其推荐 Axler 的 determinant-free 证法）

### 里程碑测试
> 手算 $3 \times 3$ 矩阵的特征值和特征向量；证明 Cayley-Hamilton（$2 \times 2$ 情况）。

---

## Stage 7: 内积空间与正交性（Week 12）

### 直觉目标
- 内积 = 引入"角度"和"长度"
- 正交 = 90 度
- Gram-Schmidt = 把任意基"摆正"

### 必须掌握的定义
- 内积（inner product）的 4 条公理
- 范数（norm）、距离
- 正交（orthogonal）、正交补（orthogonal complement）
- 正交基、标准正交基（orthonormal basis）
- **正交投影**（projection）
- Gram-Schmidt 过程
- QR 分解

### 必须会证的定理
1. **柯西-施瓦茨不等式**：$|\langle u, v \rangle| \leq \|u\| \|v\|$
2. 三角不等式
3. 勾股定理（毕达哥拉斯）
4. 正交分解：$V = W \oplus W^\perp$

### 教材
- Strang Ch.4
- **Axler Ch.6（重点！）**

### 里程碑测试
> 用 Gram-Schmidt 把 $\mathbb{R}^3$ 中三个向量正交化。

---

## Stage 8: 对角化与谱定理（Week 13-14）

### 直觉目标
- 对角化 = 找到一组基，使变换"看起来"只是缩放
- 谱定理 = 对称矩阵总能对角化，而且基是正交的

### 必须掌握的定义
- 可对角化矩阵：$A = PDP^{-1}$
- 对称矩阵 / Hermitian 矩阵
- 正交矩阵 / 酉矩阵
- 正规矩阵（normal matrix）

### 必须会证的定理
1. $A$ 可对角化 $\iff$ 有 $n$ 个线性无关的特征向量
2. **谱定理**（实对称）：$A = Q\Lambda Q^T$，$Q$ 正交
3. **谱定理**（复正规）：$A = U\Lambda U^*$，$U$ 酉
4. 实对称矩阵的特征值都是实数

### 教材
- Strang Ch.6
- **Axler Ch.7（重点！）**

### 里程碑测试
> 独立证明：实对称矩阵的特征值都是实数。

---

## Stage 9: SVD 与二次型（Week 15）

### 直觉目标
- SVD = 任意矩阵都能分解成「旋转 → 缩放 → 旋转」
- 二次型 = 度量"形状"的工具

### 必须掌握的定义
- **奇异值分解**：$A = U\Sigma V^T$
- 奇异值、左/右奇异向量
- 二次型 $Q(x) = x^T A x$
- 正定 / 半正定 / 负定矩阵
- 主轴定理（principal axis theorem）

### 必须会证的定理
1. **SVD 存在性定理**（任意矩阵）
2. $A$ 正定 $\iff$ 所有特征值 > 0
3. $A$ 正定 $\iff$ 所有顺序主子式 > 0（Sylvester 准则）

### 教材
- Strang Ch.7
- Trefethen Ch.4-5

### 应用
- 主成分分析 PCA
- 低秩近似
- 最小二乘

### 里程碑测试
> 手算 $2 \times 3$ 矩阵的 SVD。

---

## Stage 10: 抽象向量空间 + Jordan 标准型（Week 16）

### 直觉目标
- 跳出 $\mathbb{R}^n$，进入函数空间、算子空间
- 不可对角化矩阵也有"几乎对角"的标准型

### 必须掌握的定义
- 商空间（quotient space）
- 对偶空间（dual space） $V^*$
- 不变子空间（invariant subspace）
- **Jordan 标准型**（Jordan canonical form）
- 极小多项式（minimal polynomial）

### 必须会证的定理
1. 任意复矩阵都有 Jordan 标准型
2. 极小多项式整除特征多项式
3. **Cayley-Hamilton 的代数证明**

### 教材
- Axler Ch.8
- **Hoffman & Kunze Ch.6-7**（这才是 PhD 级深度）

### 里程碑测试
> 给一个不可对角化矩阵，找出它的 Jordan 标准型。

---

## 📊 周计划模板

每周固定节奏：

| 时间 | 任务 |
|---|---|
| **周一 (2h)** | 看 3Blue1Brown + Strang 视频引入新概念 |
| **周二 (2h)** | 精读 Strang 教材正文 + 摘抄定义 |
| **周三 (2h)** | 计算练习（Strang 章末题，做 5–8 道） |
| **周四 (2h)** | 读 Axler 同章节，建立严谨视角 |
| **周五 (2h)** | 证明题（Axler 章末题，做 3–5 道） |
| **周六 (2h)** | NumPy 实践：写代码验证本周概念 |
| **周日 (2h)** | 复习 + 整理笔记 push 到 GitHub |

---

## ✅ 阶段性自检清单

每完成一个 Stage 后，问自己：

- [ ] 能不看书复述所有核心**定义**吗？
- [ ] 能独立证明 ≥ 50% 的核心**定理**吗？
- [ ] 能向一个完全不懂的人讲清楚**直觉**吗？
- [ ] 能用 **NumPy** 实现核心算法吗？
- [ ] 笔记是否已 commit 到 GitHub？

5 项至少完成 4 项才算过关。

---

## 🚀 完成 16 周后

你将具备：
1. 读懂任何 ML / 统计 / 优化 教材中的线性代数部分
2. 进入**泛函分析**（functional analysis）、**抽象代数**（abstract algebra）、**数值线代**任一方向的能力
3. 应对研究生入学考试 / qualifying exam 的线代部分

### 推荐的进阶方向

```mermaid
graph LR
    LA[线性代数完成] --> FA[泛函分析<br/>Rudin/Kreyszig]
    LA --> NLA[数值线代<br/>Trefethen]
    LA --> AA[抽象代数<br/>Dummit & Foote]
    LA --> RT[表示论<br/>Fulton & Harris]
    LA --> OPT[凸优化<br/>Boyd & Vandenberghe]
```

---

## 📝 进度跟踪

| Stage | 开始日期 | 完成日期 | 自检通过 | 笔记 commit |
|---|---|---|---|---|
| 1. 向量与向量空间 | 2026-06-08 | | | [01](./01-vectors-and-vector-spaces.md) ✅ |
| 2. 线性方程组与矩阵 | | | | |
| 3. 线性变换 | | | | |
| 4. 子空间、基、维数 | | | | |
| 5. 行列式 | | | | |
| 6. 特征值与特征向量 | | | | |
| 7. 内积空间与正交性 | | | | |
| 8. 对角化与谱定理 | | | | |
| 9. SVD 与二次型 | | | | |
| 10. 抽象向量空间 + Jordan | | | | |

---

*Last updated: 2026-06-08*
