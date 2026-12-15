# Efficiency Nodes

[简体中文](README.md) · English

## About

Combine checkpoints, LoRAs, and ControlNet settings in reusable sampling workflows. Compare parameter combinations side by side in an XY plot.

**Features**

- Stackable LoRAs with independent model and CLIP weights
- XY plots for sampler, CFG and checkpoint comparisons
- Optional model caching with `cache_models`

<details>
<summary>Supported options for common parameters</summary>

- [Efficient Loader](docs-en/ports-01.md#node-3) · `weight_interpretation`  
  `comfy` · `A1111` · `compel` · `comfy++` · `down_weight`
- [LoRA Stacker](docs-en/ports-02.md#node-20) · `input_mode`  
  `simple` · `advanced`
- [KSampler (Efficient)](docs-en/ports-01.md#node-7) · `scheduler`  
  `simple` · `sgm_uniform` · `karras` · `exponential` · `ddim_uniform` · `beta` · `normal` · `linear_quadratic` · `kl_optimal` · `AYS SD1` · `AYS SDXL` · `AYS SVD` · `GITS`
- [KSampler (Efficient)](docs-en/ports-01.md#node-7) · `preview_method`  
  `auto` · `latent2rgb` · `taesd` · `vae_decoded_only` · `none`

</details>

<a name="catalog"></a>

[Browse all 40 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Compare sampling settings in an XY grid</summary>

1. Load the base model.
2. Combine multiple LoRA weights.
3. Set the horizontal and vertical parameters.
4. Sample the comparison grid.

Nodes · [Efficient Loader](docs-en/ports-01.md#node-3) · [LoRA Stacker](docs-en/ports-02.md#node-20) · [XY Plot](docs-en/ports-02.md#node-13) · [KSampler (Efficient)](docs-en/ports-01.md#node-7)

![Compare sampling settings in an XY grid (Chinese diagram)](docs-cn/art/workflow.svg)

![Efficient Loader wiring diagram](docs-cn/art/node-003.svg)

</details>

<details>
<summary>Overlay a translucent square</summary>

A `32 × 32` square overlays the base image at `(16, 8)` with `50%` opacity.

Example node · [Image Overlay](docs-en/ports-01.md#node-1)

![Overlay a translucent square](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Compare LoRA model and CLIP strengths on an XY grid</summary>

![Compare LoRA model and CLIP strengths on an XY grid](workflows/XYPlot%20-%20LoRA%20Model%20vs%20Clip%20Strengths.png)

</details>

<details>
<summary>Upscale a seascape illustration in tiles</summary>

![Upscale a seascape illustration in tiles](workflows/Tiled%20Upscaler%20Script.png)

</details>

## ComfyUI workflow

[Overlay a translucent square · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/120-image-overlay.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install efficiency-nodes-comfyui-offline@1.0.15 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `XY Plot`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
