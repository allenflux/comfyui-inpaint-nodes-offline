# Inpaint Nodes · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### inpaint

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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
