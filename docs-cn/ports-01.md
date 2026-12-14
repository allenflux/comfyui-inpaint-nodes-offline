# Inpaint Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `INPAINT_ApplyFooocusInpaint`　·　菜单 `inpaint`

![Apply Fooocus Inpaint · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `patch` | `INPAINT_PATCH` | — |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### Blur Masked Area

工作流标识 `INPAINT_MaskedBlur`　·　菜单 `inpaint`

![Blur Masked Area · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `blur` | `INT` | 3 ～ 8191 |
| 必填 | `falloff` | `INT` | 0 ～ 8191 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Color Match (Masked)

工作流标识 `INPAINT_ColorMatch`　·　菜单 `inpaint`

![Color Match (Masked) · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target` | `IMAGE` | 图像批次 |
| 必填 | `reference` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `exclude_mask` | `MASK` | 遮罩 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Denoise to Compositing Mask

工作流标识 `INPAINT_DenoiseToCompositingMask`　·　菜单 `inpaint`

![Denoise to Compositing Mask · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `offset` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `threshold` | `FLOAT` | 0.01 ～ 1.0 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-5"></a>

### Expand Mask

工作流标识 `INPAINT_ExpandMask`　·　菜单 `inpaint`

![Expand Mask · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `grow` | `INT` | 0 ～ 8096 |
| 必填 | `blur` | `INT` | 0 ～ 8096 |
| 必填 | `blur_type` | `COMBO` | 下拉选项 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-6"></a>

### Fill Masked Area

工作流标识 `INPAINT_MaskedFill`　·　菜单 `inpaint`

![Fill Masked Area · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `fill` | `COMBO` | 下拉选项 |
| 必填 | `falloff` | `INT` | 0 ～ 8191 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Inpaint (using Model)

工作流标识 `INPAINT_InpaintWithModel`　·　菜单 `inpaint`

![Inpaint (using Model) · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `inpaint_model` | `INPAINT_MODEL` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `seed` | `INT` | 整数 |
| 可选 | `optional_upscale_model` | `UPSCALE_MODEL` | — |
| 输出 1 | `inpainted image` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Load Fooocus Inpaint

工作流标识 `INPAINT_LoadFooocusInpaint`　·　菜单 `inpaint`

![Load Fooocus Inpaint · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `head` | `COMBO` | 下拉选项 |
| 必填 | `patch` | `COMBO` | 下拉选项 |
| 输出 1 | `inpaint patch` | `INPAINT_PATCH` | — |

<a name="node-9"></a>

### Load Inpaint Model

工作流标识 `INPAINT_LoadInpaintModel`　·　菜单 `inpaint`

![Load Inpaint Model · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `inpaint model` | `INPAINT_MODEL` | — |

<a name="node-10"></a>

### Mask Bounding Box

工作流标识 `INPAINT_MaskBoundingBox`　·　菜单 `inpaint`

![Mask Bounding Box · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `x` | `INT` | 整数 |
| 输出 2 | `y` | `INT` | 整数 |
| 输出 3 | `width` | `INT` | 整数 |
| 输出 4 | `height` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
