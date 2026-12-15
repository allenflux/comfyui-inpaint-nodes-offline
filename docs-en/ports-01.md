# Inpaint Nodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Fooocus Inpaint](#node-1) | `INPAINT_ApplyFooocusInpaint` | 3 / 0 | `MODEL` |
| [Blur Masked Area](#node-2) | `INPAINT_MaskedBlur` | 4 / 0 | `IMAGE` |
| [Color Match (Masked)](#node-3) | `INPAINT_ColorMatch` | 3 / 1 | `IMAGE` |
| [Denoise to Compositing Mask](#node-4) | `INPAINT_DenoiseToCompositingMask` | 3 / 0 | `MASK` |
| [Expand Mask](#node-5) | `INPAINT_ExpandMask` | 4 / 0 | `MASK` |
| [Fill Masked Area](#node-6) | `INPAINT_MaskedFill` | 4 / 0 | `IMAGE` |
| [Inpaint (using Model)](#node-7) | `INPAINT_InpaintWithModel` | 4 / 1 | `IMAGE` |
| [Load Fooocus Inpaint](#node-8) | `INPAINT_LoadFooocusInpaint` | 2 / 0 | `INPAINT_PATCH` |
| [Load Inpaint Model](#node-9) | `INPAINT_LoadInpaintModel` | 1 / 0 | `INPAINT_MODEL` |
| [Mask Bounding Box](#node-10) | `INPAINT_MaskBoundingBox` | 1 / 0 | `INT` |

<a name="node-1"></a>

### Apply Fooocus Inpaint

Workflow ID `INPAINT_ApplyFooocusInpaint` · Menu `inpaint`

![Apply Fooocus Inpaint · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `patch` | `INPAINT_PATCH` | — |
| Required | `latent` | `LATENT` | Latent samples |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-2"></a>

### Blur Masked Area

Workflow ID `INPAINT_MaskedBlur` · Menu `inpaint`

![Blur Masked Area · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `blur` | `INT` | 3 to 8191 |
| Required | `falloff` | `INT` | 0 to 8191 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-3"></a>

### Color Match (Masked)

Workflow ID `INPAINT_ColorMatch` · Menu `inpaint`

![Color Match (Masked) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target` | `IMAGE` | Image batch |
| Required | `reference` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `exclude_mask` | `MASK` | Mask |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-4"></a>

### Denoise to Compositing Mask

Workflow ID `INPAINT_DenoiseToCompositingMask` · Menu `inpaint`

![Denoise to Compositing Mask · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `offset` | `FLOAT` | 0.0 to 1.0 |
| Required | `threshold` | `FLOAT` | 0.01 to 1.0 |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-5"></a>

### Expand Mask

Workflow ID `INPAINT_ExpandMask` · Menu `inpaint`

![Expand Mask · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `grow` | `INT` | 0 to 8096 |
| Required | `blur` | `INT` | 0 to 8096 |
| Required | `blur_type` | `COMBO` | Dropdown |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-6"></a>

### Fill Masked Area

Workflow ID `INPAINT_MaskedFill` · Menu `inpaint`

![Fill Masked Area · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `fill` | `COMBO` | Dropdown |
| Required | `falloff` | `INT` | 0 to 8191 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-7"></a>

### Inpaint (using Model)

Workflow ID `INPAINT_InpaintWithModel` · Menu `inpaint`

![Inpaint (using Model) · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `inpaint_model` | `INPAINT_MODEL` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `seed` | `INT` | Integer |
| Optional | `optional_upscale_model` | `UPSCALE_MODEL` | — |
| Output 1 | `inpainted image` | `IMAGE` | Image batch |

<a name="node-8"></a>

### Load Fooocus Inpaint

Workflow ID `INPAINT_LoadFooocusInpaint` · Menu `inpaint`

![Load Fooocus Inpaint · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `head` | `COMBO` | Dropdown |
| Required | `patch` | `COMBO` | Dropdown |
| Output 1 | `inpaint patch` | `INPAINT_PATCH` | — |

<a name="node-9"></a>

### Load Inpaint Model

Workflow ID `INPAINT_LoadInpaintModel` · Menu `inpaint`

![Load Inpaint Model · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `inpaint model` | `INPAINT_MODEL` | — |

<a name="node-10"></a>

### Mask Bounding Box

Workflow ID `INPAINT_MaskBoundingBox` · Menu `inpaint`

![Mask Bounding Box · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Output 1 | `x` | `INT` | Integer |
| Output 2 | `y` | `INT` | Integer |
| Output 3 | `width` | `INT` | Integer |
| Output 4 | `height` | `INT` | Integer |

[Node index](nodes.md) · [Next](ports-02.md)
