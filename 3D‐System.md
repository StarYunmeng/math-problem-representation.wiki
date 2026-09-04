# 可运行 3D 世界 (3D System)

本页讲 `systems/3d-demo/`——把前面所有抽象概念落成一个**真能跑的 3D voxel 世界**。它不是玩具截图，而是框架五项机制的端到端证据。

---

## 它证明了什么

| 框架机制 | 系统落点 | 实测 |
|---|---|---|
| 数学题即存储 | 服务端 `world` 仅存 chunk 模板（SOLID/CHECKER/BORDER/LIT），空块零成本 | 惰性建块 |
| 范围受限流式 | 相机穿 chunk 边界自动重订阅 SSE，只加载视野半径内 | r=0 回 1 块 / r=1 全回 |
| 编辑即自我精化 | 每次编辑重算模板，整块同色自动 LIT→SOLID，精度计数递增 | 填同色→6 bit |
| 跨会话记忆 | `world3d.json` 周期落盘，重启保留 | 已验证 |
| 多人中继 | `POST /edit` → `broadcastEdit`，双客户端实时同步 | 已验证 |

---

## 核心数字

填满一个 $8^3$ chunk：模板仅 **6 bit**，相对原始 2048 bit = **341.3×**（与论文 P5 一致）。

---

## 架构

```
客户端（Three.js + OrbitControls + InstancedMesh）
  │  点击体素 → POST /edit（x,y,z,color）
  ▼
服务端（纯 Node http + SSE）
  │  deriveTemplate(chunk) → 只存模板
  │  broadcastEdit() → SSE 推送给视野内客户端
  │  snapshotFor(cx,cy,cz,r) → 范围受限下发
  ▼
world3d.json（周期落盘 = 跨会话记忆）
```

- **服务端只存"题"**：不存任何顶点。传输体积随引用数而非几何精度增长。
- **客户端解码即渲染**：收到模板 → 本地物化 chunk → 提交 GPU。

---

## 怎么玩

```bash
cd systems/3d-demo
node server.js            # http://localhost:8081
```

浏览器开两个标签页即多人联机：
1. 乱点方块 → 题标 `LIT`（每体素 13 bit）
2. 整块涂同色 → 自动升 `SOLID`（6 bit，绿），压缩 341.3×
3. 拖动相机穿 chunk 边界 → 自动流式加载（范围受限）
4. 关页重开 → 世界还在（落盘记忆）

---

## 诚实边界

- 模板库只有 4 种 = 固定库天花板（LCG 类仍压不动）→ 升级路径见 [[Bytecode-VM]]。
- `deferred` 精度参数 / `CYLINDER(segs=?)` 尚未实现，当前是等精度 voxel。
- "自我学习 / 自扩展"是原型级（精度计数 + 边界校验），无自动 `tick()`。
- 客户端 Three.js 走 CDN，首次加载需联网。

回到 [[Home]] · 下一页 [[Quick-Start]]
