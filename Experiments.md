# 实验与数据 (Experiments)

本页汇总理论验证实验（`src/theory_test.py`，纯标准库、固定种子、可复现）。所有数字与论文 §6、报告 `report/results_report.md` 同源。

---

## 实验设计

- **基准**：20000 位十进制数字序列，理想原始体积 $\text{RAW} = N\log_2 10 = \mathbf{66438.6\ bit}$。
- **题型库**：Machin 公式 + `Decimal` 高精度计算 $\pi$(1600) 与 $e$(1600)，提取所有 8-gram 建字典（规模 3216）。
- **方案**：贪心最长匹配 + 只存块长（索引税最优） + 字面量理想位宽 $\log_2 10$。
- **对照**：`zlib / bz2 / lzma`。
- **指标**：表示体积、压缩率、命中率、块数、索引税占比、二级压缩增益。

## 数据集

| 数据集 | 含义 | 代表 |
|---|---|---|
| RANDOM | 真随机 | 信息论不可压 |
| MATH | 上界（语料 8-gram 长重复） | 数据极度有结构 |
| SENSOR | 半规律 + 10% 噪声 | 最接近真实传感器/时序 |
| LCG | 线性同余序列 | 库外强规律 |

---

## 核心结果（RAW = 66438.6 bit）

| 数据集 | 方案(bit) | 方案× | 命中率 | 索引税 | lzma× | 判定 |
|---|---|---|---|---|---|---|
| RANDOM | 66438.6 | 1.00× | 0.0% | 0% | 0.94× | 双方都没辙（P1） |
| MATH | 6050.0 | **10.98×** | 100% | 32.6% | 5.26× | 框架碾压（P2 命中率幻觉） |
| SENSOR | 39342.0 | 1.69× | 79.8% | 5.1% | 1.88× | 框架略输 lzma |
| LCG | 66438.6 | 1.00× | 0.0% | 0% | **76.9×** | 固定库天花板（P3） |

**3D 体素**：$8^3=512$ 原始 2048 bit；SOLID 模板 6 bit = **341.3×**；CHECKER 9 bit = 227.6×；LIT 1.0×。

---

## 五命题如何被印证

- **P1**：RANDOM 方案 1.00×、命中 0%。
- **P2**：MATH 命中 100% 但索引税 32.6%，压缩率有限——"命中率幻觉"实锤。
- **P3**：LCG 方案 1.00×，lzma 76.9×——固定库失效，指向字节码 VM。
- **P4**：二级压缩 MATH 0.71×、SENSOR 0.78×（小样本负增益）。
- **P5**：3D SOLID 341.3×。

---

## 图表

![压缩率对比](https://raw.githubusercontent.com/StarYunmeng/math-problem-representation/main/report/chart_compression.svg)

![命中率≠压缩率（索引税）](https://raw.githubusercontent.com/StarYunmeng/math-problem-representation/main/report/chart_index_tax.svg)

---

## 诚实声明

- MATH 数据集由语料直接拼接（最乐观上界），不代表通用数据。
- SENSOR 噪声 10%，命中率如实反映"段长度"而非"命中率"决定索引税。
- LCG 行 lzma 压到 864 bit **不是 bug**：LCG 末位短周期被通用机捕获，固定题型库完全失效——反而更深刻证明 P3。
- 二级压缩负增益如实保留，不编造正收益。

复现命令见 [[Quick-Start]]。下一页 [[Bytecode-VM]]。
