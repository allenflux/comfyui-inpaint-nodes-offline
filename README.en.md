# Inpaint Nodes

[简体中文](README.md) · English

## About

Prepare masks, run an inpainting model, and match the repaired region to the colors of the surrounding image.

**Features**

- Control mask growth, blur strength, and blur method independently
- Use dedicated inpainting models or Fooocus conditioning
- Exclude masked regions from color matching and vary its strength

<a name="catalog"></a>

[Browse all 13 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Inpaint a region and match its colors</summary>

1. Mark the damaged area.
2. Expand and soften the mask.
3. Load a model and inpaint.
4. Match the surrounding colors.

Nodes · [Expand Mask](docs-en/ports-01.md#node-5) · [Load Inpaint Model](docs-en/ports-01.md#node-9) · [Inpaint (using Model)](docs-en/ports-01.md#node-7) · [Color Match (Masked)](docs-en/ports-01.md#node-3)

![Inpaint a region and match its colors (Chinese diagram)](docs-cn/art/workflow.svg)

![Expand Mask wiring diagram](docs-cn/art/node-005.svg)

</details>

<details>
<summary>Neutral mask fill</summary>

A full mask covers the image with `fill=neutral` and `falloff=0`.

Example node · [Fill Masked Area](docs-en/ports-01.md#node-6)

![Neutral mask fill](docs-cn/art/node-006.svg)

</details>

<details>
<summary>Inpaint a subject inside a masked region</summary>

![Inpaint a subject inside a masked region](media/inpaint.png)

</details>

## ComfyUI workflow

[Neutral mask fill · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/050-inpaint-masked-fill.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-inpaint-nodes-offline@1.4.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Inpaint (using Model)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
