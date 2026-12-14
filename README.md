<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Inpaint Nodes · 柔化遮罩边缘并匹配修复区域的色调"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/050-inpaint-masked-fill.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

围绕局部重绘提供遮罩扩张、收缩、模糊和区域填充。可接入 Fooocus 重绘条件或专用修复模型，最后用颜色匹配减轻接缝。

## 使用示例

![框选待修复区域 → 扩张并柔化遮罩 → 加载修复模型补全画面 → 匹配修复区域色调](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.4.7**　·　**13** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-inpaint-nodes-offline@1.4.7 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Apply Fooocus Inpaint**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply Fooocus Inpaint](docs-cn/ports-01.md#node-1) | `INPAINT_ApplyFooocusInpaint` | 3 / 0 | `MODEL` |
| [Blur Masked Area](docs-cn/ports-01.md#node-2) | `INPAINT_MaskedBlur` | 4 / 0 | `IMAGE` |
| [Color Match (Masked)](docs-cn/ports-01.md#node-3) | `INPAINT_ColorMatch` | 3 / 1 | `IMAGE` |
| [Denoise to Compositing Mask](docs-cn/ports-01.md#node-4) | `INPAINT_DenoiseToCompositingMask` | 3 / 0 | `MASK` |
| [Expand Mask](docs-cn/ports-01.md#node-5) | `INPAINT_ExpandMask` | 4 / 0 | `MASK` |
| [Fill Masked Area](docs-cn/ports-01.md#node-6) | `INPAINT_MaskedFill` | 4 / 0 | `IMAGE` |
| [Inpaint (using Model)](docs-cn/ports-01.md#node-7) | `INPAINT_InpaintWithModel` | 4 / 1 | `IMAGE` |
| [Load Fooocus Inpaint](docs-cn/ports-01.md#node-8) | `INPAINT_LoadFooocusInpaint` | 2 / 0 | `INPAINT_PATCH` |
| [Load Inpaint Model](docs-cn/ports-01.md#node-9) | `INPAINT_LoadInpaintModel` | 1 / 0 | `INPAINT_MODEL` |
| [Mask Bounding Box](docs-cn/ports-01.md#node-10) | `INPAINT_MaskBoundingBox` | 1 / 0 | `INT` |
| [Shrink Mask](docs-cn/ports-02.md#node-11) | `INPAINT_ShrinkMask` | 4 / 0 | `MASK` |
| [Stabilize Mask](docs-cn/ports-02.md#node-12) | `INPAINT_StabilizeMask` | 2 / 0 | `MASK` |
| [VAE Encode &amp; Inpaint Conditioning](docs-cn/ports-02.md#node-13) | `INPAINT_VAEEncodeInpaintConditioning` | 5 / 0 | `CONDITIONING` · `LATENT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-inpaint-nodes-offline

Offline-ready, memory-guarded repackaging of [comfyui-inpaint-nodes](https://github.com/Acly/comfyui-inpaint-nodes) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`5` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
