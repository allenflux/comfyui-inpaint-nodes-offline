# Inpaint Nodes

简体中文 · [English](README.en.md)

## 简介

围绕局部重绘提供遮罩扩张、收缩、模糊和区域填充。

**主要功能**

- 独立调整遮罩扩张量、模糊强度和模糊方式
- 支持专用重绘模型和 Fooocus 重绘条件
- 颜色匹配可排除指定区域并调整强度

<a name="catalog"></a>

[查看全部 13 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>修复遮罩区域并匹配色调</summary>

先扩张遮罩，让修复范围覆盖物体边缘，再柔化轮廓。修复后如果局部色调与背景有差异，可以用颜色匹配节点调整接缝。

相关节点　[Expand Mask](docs-cn/ports-01.md#node-5) · [Load Inpaint Model](docs-cn/ports-01.md#node-9) · [Inpaint (using Model)](docs-cn/ports-01.md#node-7) · [Color Match (Masked)](docs-cn/ports-01.md#node-3)

![修复遮罩区域并匹配色调](docs-cn/art/workflow.svg)

![Expand Mask 接线图](docs-cn/art/node-005.svg)

</details>

<details>
<summary>中性色填充</summary>

用全覆盖蒙版填充整张图，填充模式设为 `neutral`，边缘衰减设为 `0`。

示例节点　[Fill Masked Area](docs-cn/ports-01.md#node-6)

![中性色填充](docs-cn/art/node-006.svg)

</details>

<details>
<summary>在蒙版区域补绘主体</summary>

![在蒙版区域补绘主体](media/inpaint.png)

</details>

## ComfyUI 工作流

[中性色填充 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/050-inpaint-masked-fill.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-inpaint-nodes-offline@1.4.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Inpaint (using Model)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
