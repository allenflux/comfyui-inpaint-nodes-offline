# Inpaint Nodes · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### inpaint

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply Fooocus Inpaint](ports-01.md#node-1) | `INPAINT_ApplyFooocusInpaint` | 3 / 0 | `MODEL` |
| [Blur Masked Area](ports-01.md#node-2) | `INPAINT_MaskedBlur` | 4 / 0 | `IMAGE` |
| [Color Match (Masked)](ports-01.md#node-3) | `INPAINT_ColorMatch` | 3 / 1 | `IMAGE` |
| [Denoise to Compositing Mask](ports-01.md#node-4) | `INPAINT_DenoiseToCompositingMask` | 3 / 0 | `MASK` |
| [Expand Mask](ports-01.md#node-5) | `INPAINT_ExpandMask` | 4 / 0 | `MASK` |
| [Fill Masked Area](ports-01.md#node-6) | `INPAINT_MaskedFill` | 4 / 0 | `IMAGE` |
| [Inpaint (using Model)](ports-01.md#node-7) | `INPAINT_InpaintWithModel` | 4 / 1 | `IMAGE` |
| [Load Fooocus Inpaint](ports-01.md#node-8) | `INPAINT_LoadFooocusInpaint` | 2 / 0 | `INPAINT_PATCH` |
| [Load Inpaint Model](ports-01.md#node-9) | `INPAINT_LoadInpaintModel` | 1 / 0 | `INPAINT_MODEL` |
| [Mask Bounding Box](ports-01.md#node-10) | `INPAINT_MaskBoundingBox` | 1 / 0 | `INT` |
| [Shrink Mask](ports-02.md#node-11) | `INPAINT_ShrinkMask` | 4 / 0 | `MASK` |
| [Stabilize Mask](ports-02.md#node-12) | `INPAINT_StabilizeMask` | 2 / 0 | `MASK` |
| [VAE Encode &amp; Inpaint Conditioning](ports-02.md#node-13) | `INPAINT_VAEEncodeInpaintConditioning` | 5 / 0 | `CONDITIONING` · `LATENT` |
