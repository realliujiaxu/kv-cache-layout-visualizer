# KV Cache Layout Visualizer

交互式可视化展示 **Step 5** 在 **vLLM-Ascend (`LBNHC + Envelope Alias`)** 与 **上游 vLLM (`BLNHC`)** 下的 KV Cache 物理显存排布对比。

## 特性

- **零依赖纯静态单页**：纯 HTML + CSS + 原生 JavaScript，无需构建、无需外网 CDN，双击 `index.html` 即可离线打开，也支持直接部署到 GitHub Pages。
- **双布局一键对比**：
  - **Ascend 实际 (`LBNHC + Alias`)**：每层连续存储（`block_stride = page_size`），`G0 (DSA+Summary)`、`G1~G3 (3 个 SWA 组)` 与 `G4 (CSA Tail Ring)` 从 `offset = 0` 按 96 KiB 网格共享同一块 envelope backing，尾部独占给 4 KiB FP8 Summary。
  - **BLNHC (vllm)**：block-outermost 排布（`block_stride = envelope`），单个 `block_id` 的全层数据在物理上紧密连续，主层单页内按 `[N, H, 2D]` 逐 `(token, head)` 交错打包 `K|V`。
- **悬停精确检查**：鼠标悬停任意物理/逻辑色块即可查看精确字节区间 `[start, end)`、`layer_stride`、`block_stride` 以及单页内部主层 `K|V` / Summary / Tail Ring 结构。
- **自动适配亮/暗色主题**：跟随系统外观，并支持右上角一键切换。

## 在线预览

- https://realliujiaxu.github.io/kv-cache-layout-visualizer/

每次推送到 `main` 分支后，会由 `.github/workflows/deploy-pages.yml` 自动构建并发布到 GitHub Pages。

## 本地使用

```bash
# 直接在浏览器中打开
open index.html
```
