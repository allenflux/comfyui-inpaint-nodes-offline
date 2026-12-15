# Inpaint Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Shrink Mask](#node-11) | `INPAINT_ShrinkMask` | 4 / 0 | `MASK` |
| [Stabilize Mask](#node-12) | `INPAINT_StabilizeMask` | 2 / 0 | `MASK` |
| [VAE Encode &amp; Inpaint Conditioning](#node-13) | `INPAINT_VAEEncodeInpaintConditioning` | 5 / 0 | `CONDITIONING` · `LATENT` |

<a name="node-11"></a>

### Shrink Mask

Workflow ID `INPAINT_ShrinkMask` · Menu `inpaint`

![Shrink Mask · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `shrink` | `INT` | 0 to 8096 |
| Required | `blur` | `INT` | 0 to 8096 |
| Required | `blur_type` | `COMBO` | Dropdown |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-12"></a>

### Stabilize Mask

Workflow ID `INPAINT_StabilizeMask` · Menu `inpaint`

![Stabilize Mask · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `epsilon` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-13"></a>

### VAE Encode &amp; Inpaint Conditioning

Workflow ID `INPAINT_VAEEncodeInpaintConditioning` · Menu `inpaint`

![VAE Encode & Inpaint Conditioning · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `pixels` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent inpaint` | `LATENT` | Latent samples |
| Output 4 | `latent samples` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-01.md)
