# Inpaint Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Shrink Mask](#node-11) | `INPAINT_ShrinkMask` | 4 / 0 | `MASK` |
| [Stabilize Mask](#node-12) | `INPAINT_StabilizeMask` | 2 / 0 | `MASK` |
| [VAE Encode &amp; Inpaint Conditioning](#node-13) | `INPAINT_VAEEncodeInpaintConditioning` | 5 / 0 | `CONDITIONING` · `LATENT` |

<a name="node-11"></a>

### Shrink Mask

工作流标识 `INPAINT_ShrinkMask`　·　菜单 `inpaint`

![Shrink Mask · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `shrink` | `INT` | 0 ～ 8096 |
| 必填 | `blur` | `INT` | 0 ～ 8096 |
| 必填 | `blur_type` | `COMBO` | 下拉选项 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-12"></a>

### Stabilize Mask

工作流标识 `INPAINT_StabilizeMask`　·　菜单 `inpaint`

![Stabilize Mask · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `epsilon` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-13"></a>

### VAE Encode &amp; Inpaint Conditioning

工作流标识 `INPAINT_VAEEncodeInpaintConditioning`　·　菜单 `inpaint`

![VAE Encode & Inpaint Conditioning · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `pixels` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent inpaint` | `LATENT` | 潜空间样本 |
| 输出 4 | `latent samples` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)
