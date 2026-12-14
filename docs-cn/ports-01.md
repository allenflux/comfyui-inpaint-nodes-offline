# comfyui-inpaint-nodes · 接线图册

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

```mermaid
flowchart LR
    N["Apply Fooocus Inpaint"]
    A["model · MODEL<br/>patch · INPAINT_PATCH<br/>latent · LATENT"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `patch` | `INPAINT_PATCH` | — |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### Blur Masked Area

工作流标识 `INPAINT_MaskedBlur`　·　菜单 `inpaint`

```mermaid
flowchart LR
    N["Blur Masked Area"]
    A["image · IMAGE<br/>mask · MASK<br/>blur · INT<br/>falloff · INT"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Color Match (Masked)"]
    A["target · IMAGE<br/>reference · IMAGE<br/>strength · FLOAT"] -->|必填| N
    B["exclude_mask · MASK"] -->|可选| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Denoise to Compositing Mask"]
    A["mask · MASK<br/>offset · FLOAT<br/>threshold · FLOAT"] -->|必填| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `offset` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `threshold` | `FLOAT` | 0.01 ～ 1.0 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-5"></a>

### Expand Mask

工作流标识 `INPAINT_ExpandMask`　·　菜单 `inpaint`

```mermaid
flowchart LR
    N["Expand Mask"]
    A["mask · MASK<br/>grow · INT<br/>blur · INT<br/>blur_type · COMBO"] -->|必填| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Fill Masked Area"]
    A["image · IMAGE<br/>mask · MASK<br/>fill · COMBO<br/>falloff · INT"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Inpaint (using Model)"]
    A["inpaint_model · INPAINT_MODEL<br/>image · IMAGE<br/>mask · MASK<br/>seed · INT"] -->|必填| N
    B["optional_upscale_model · UPSCALE_MODEL"] -->|可选| N
    N -->|输出| Z["inpainted image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Load Fooocus Inpaint"]
    A["head · COMBO<br/>patch · COMBO"] -->|必填| N
    N -->|输出| Z["inpaint patch · INPAINT_PATCH"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `head` | `COMBO` | 下拉选项 |
| 必填 | `patch` | `COMBO` | 下拉选项 |
| 输出 1 | `inpaint patch` | `INPAINT_PATCH` | — |

<a name="node-9"></a>

### Load Inpaint Model

工作流标识 `INPAINT_LoadInpaintModel`　·　菜单 `inpaint`

```mermaid
flowchart LR
    N["Load Inpaint Model"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["inpaint model · INPAINT_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `inpaint model` | `INPAINT_MODEL` | — |

<a name="node-10"></a>

### Mask Bounding Box

工作流标识 `INPAINT_MaskBoundingBox`　·　菜单 `inpaint`

```mermaid
flowchart LR
    N["Mask Bounding Box"]
    A["mask · MASK"] -->|必填| N
    N -->|输出| Z["x · INT<br/>y · INT<br/>width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `x` | `INT` | 整数 |
| 输出 2 | `y` | `INT` | 整数 |
| 输出 3 | `width` | `INT` | 整数 |
| 输出 4 | `height` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
