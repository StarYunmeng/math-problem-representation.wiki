# 快速开始 (Quick Start)

零依赖复现全部实验，并跑起 3D 世界。

---

## 1. 理论实验（无需任何第三方依赖）

```bash
cd mathstorage/src
python theory_test.py     # 验证 P1–P5（核心命题）
python bytecode_vm.py     # 生成式字节码 VM 突破 P3（LCG 684.9×）
```

- 纯 Python 标准库（`decimal / zlib / bz2 / lzma / random / json`）
- Python 3.8+，固定种子 `20260904`，可逐字节复现
- 输出控制台表格 + `../results/theory_results.json` + `../results/bytecode_results.json`
- 单次运行 < 1 秒

---

## 2. 3D 可交互世界

```bash
cd mathstorage/systems/3d-demo
node server.js            # 默认 http://localhost:8081
```

浏览器打开 `http://localhost:8081`（开两个标签页即多人联机）：
- 点击体素放置 / 擦除 → 自动编码为"数学题"模板 → 实时中继
- 拖动相机穿越 chunk 边界 → 范围受限流式加载
- 整块涂同色 → 由 LIT 自动升 SOLID（编辑即自我精化）
- 关页重开 → 世界仍在（跨会话记忆，落盘 `world3d.json`）

服务端纯 Node `http` + SSE；客户端 Three.js 走 CDN（首次加载需联网）。

---

## 3. 阅读顺序建议

| 你想… | 先看 |
|---|---|
| 一句话了解框架 | [[Home]] |
| 搞懂"数学题"到底是什么 | [[Core-Concept]] |
| 知道哪些能做到 / 做不到 | [[Information-Theory]] |
| 看真实数据 | [[Experiments]] |
| 看怎么突破固定库 | [[Bytecode-VM]] |
| 看能跑的系统 | [[3D-System]] |
| 知道边界与竞品 | [[Applications-and-Boundaries]] |
| 知道下一步往哪走 | [[Roadmap]] |

---

## 4. 本地 git 复现（若从 GitHub clone）

```bash
git clone https://github.com/StarYunmeng/math-problem-representation.git
cd math-problem-representation
cd src && python theory_test.py && python bytecode_vm.py
```

回到 [[Home]]
