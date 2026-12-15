# Efficiency Nodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Image Overlay](#node-1) | `Image Overlay` | 11 / 1 | `IMAGE` |
| [Eff. Loader SDXL](#node-2) | `Eff. Loader SDXL` | 14 / 2 | `SDXL_TUPLE` · `LATENT` · `VAE` … |
| [Efficient Loader](#node-3) | `Efficient Loader` | 13 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [LoRA Stack to String converter](#node-4) | `LoRA Stack to String converter` | 1 / 0 | `STRING` |
| [Pack SDXL Tuple](#node-5) | `Pack SDXL Tuple` | 8 / 0 | `SDXL_TUPLE` |
| [Unpack SDXL Tuple](#node-6) | `Unpack SDXL Tuple` | 1 / 0 | `MODEL` · `CLIP` · `CONDITIONING` |
| [KSampler (Efficient)](#node-7) | `KSampler (Efficient)` | 12 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [KSampler Adv. (Efficient)](#node-8) | `KSampler Adv. (Efficient)` | 15 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [KSampler SDXL (Eff.)](#node-9) | `KSampler SDXL (Eff.)` | 11 / 2 | `SDXL_TUPLE` · `LATENT` · `VAE` … |
| [HighRes-Fix Script](#node-10) | `HighRes-Fix Script` | 15 / 1 | `SCRIPT` |

<a name="node-1"></a>

### Image Overlay

Workflow ID `Image Overlay` · Menu `Efficiency Nodes/Image`

![Image Overlay · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_image` | `IMAGE` | Image batch |
| Required | `overlay_image` | `IMAGE` | Image batch |
| Required | `overlay_resize` | `COMBO` | Dropdown |
| Required | `resize_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` |
| Required | `rescale_factor` | `FLOAT` | 0.01 to 16.0 |
| Required | `width` | `INT` | 0 to 16384 |
| Required | `height` | `INT` | 0 to 16384 |
| Required | `x_offset` | `INT` | -48000 to 48000 |
| Required | `y_offset` | `INT` | -48000 to 48000 |
| Required | `rotation` | `INT` | -180 to 180 |
| Required | `opacity` | `FLOAT` | 0 to 100 |
| Optional | `optional_mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-2"></a>

### Eff. Loader SDXL

Workflow ID `Eff. Loader SDXL` · Menu `Efficiency Nodes/Loaders`

![Eff. Loader SDXL · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_ckpt_name` | `COMBO` | Dropdown |
| Required | `base_clip_skip` | `INT` | -24 to -1 |
| Required | `refiner_ckpt_name` | `COMBO` | Dropdown |
| Required | `refiner_clip_skip` | `INT` | -24 to -1 |
| Required | `positive_ascore` | `FLOAT` | 0.0 to 1000.0 |
| Required | `negative_ascore` | `FLOAT` | 0.0 to 1000.0 |
| Required | `vae_name` | `COMBO` | Dropdown |
| Required | `positive` | `STRING` | Text |
| Required | `negative` | `STRING` | Text |
| Required | `token_normalization` | `COMBO` | Dropdown |
| Required | `weight_interpretation` | `COMBO` | Dropdown |
| Required | `empty_latent_width` | `INT` | 64 to 16384 |
| Required | `empty_latent_height` | `INT` | 64 to 16384 |
| Required | `batch_size` | `INT` | 1 to 64 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `SDXL_TUPLE` | `SDXL_TUPLE` | — |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `VAE` | `VAE` | VAE |
| Output 4 | `DEPENDENCIES` | `DEPENDENCIES` | — |

<a name="node-3"></a>

### Efficient Loader

Workflow ID `Efficient Loader` · Menu `Efficiency Nodes/Loaders`

![Efficient Loader · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Required | `vae_name` | `COMBO` | Dropdown |
| Required | `clip_skip` | `INT` | -24 to -1 |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `lora_model_strength` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_clip_strength` | `FLOAT` | -10.0 to 10.0 |
| Required | `positive` | `STRING` | Text |
| Required | `negative` | `STRING` | Text |
| Required | `token_normalization` | `COMBO` | Dropdown |
| Required | `weight_interpretation` | `COMBO` | Dropdown |
| Required | `empty_latent_width` | `INT` | 64 to 16384 |
| Required | `empty_latent_height` | `INT` | 64 to 16384 |
| Required | `batch_size` | `INT` | 1 to 262144 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CONDITIONING+` | `CONDITIONING` | Conditioning |
| Output 3 | `CONDITIONING-` | `CONDITIONING` | Conditioning |
| Output 4 | `LATENT` | `LATENT` | Latent samples |
| Output 5 | `VAE` | `VAE` | VAE |
| Output 6 | `CLIP` | `CLIP` | Text encoder |
| Output 7 | `DEPENDENCIES` | `DEPENDENCIES` | — |

<a name="node-4"></a>

### LoRA Stack to String converter

Workflow ID `LoRA Stack to String converter` · Menu `Efficiency Nodes/Misc`

![LoRA Stack to String converter · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `LoRA string` | `STRING` | Text |

<a name="node-5"></a>

### Pack SDXL Tuple

Workflow ID `Pack SDXL Tuple` · Menu `Efficiency Nodes/Misc`

![Pack SDXL Tuple · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_model` | `MODEL` | Diffusion model |
| Required | `base_clip` | `CLIP` | Text encoder |
| Required | `base_positive` | `CONDITIONING` | Conditioning |
| Required | `base_negative` | `CONDITIONING` | Conditioning |
| Required | `refiner_model` | `MODEL` | Diffusion model |
| Required | `refiner_clip` | `CLIP` | Text encoder |
| Required | `refiner_positive` | `CONDITIONING` | Conditioning |
| Required | `refiner_negative` | `CONDITIONING` | Conditioning |
| Output 1 | `SDXL_TUPLE` | `SDXL_TUPLE` | — |

<a name="node-6"></a>

### Unpack SDXL Tuple

Workflow ID `Unpack SDXL Tuple` · Menu `Efficiency Nodes/Misc`

![Unpack SDXL Tuple · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sdxl_tuple` | `SDXL_TUPLE` | — |
| Output 1 | `BASE_MODEL` | `MODEL` | Diffusion model |
| Output 2 | `BASE_CLIP` | `CLIP` | Text encoder |
| Output 3 | `BASE_CONDITIONING+` | `CONDITIONING` | Conditioning |
| Output 4 | `BASE_CONDITIONING-` | `CONDITIONING` | Conditioning |
| Output 5 | `REFINER_MODEL` | `MODEL` | Diffusion model |
| Output 6 | `REFINER_CLIP` | `CLIP` | Text encoder |
| Output 7 | `REFINER_CONDITIONING+` | `CONDITIONING` | Conditioning |
| Output 8 | `REFINER_CONDITIONING-` | `CONDITIONING` | Conditioning |

<a name="node-7"></a>

### KSampler (Efficient)

Workflow ID `KSampler (Efficient)` · Menu `Efficiency Nodes/Sampling`

![KSampler (Efficient) · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `preview_method` | `COMBO` | Dropdown |
| Required | `vae_decode` | `COMBO` | Dropdown |
| Optional | `optional_vae` | `VAE` | VAE |
| Optional | `script` | `SCRIPT` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CONDITIONING+` | `CONDITIONING` | Conditioning |
| Output 3 | `CONDITIONING-` | `CONDITIONING` | Conditioning |
| Output 4 | `LATENT` | `LATENT` | Latent samples |
| Output 5 | `VAE` | `VAE` | VAE |
| Output 6 | `IMAGE` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-8"></a>

### KSampler Adv. (Efficient)

Workflow ID `KSampler Adv. (Efficient)` · Menu `Efficiency Nodes/Sampling`

![KSampler Adv. (Efficient) · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `add_noise` | `COMBO` | Dropdown |
| Required | `noise_seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `start_at_step` | `INT` | 0 to 10000 |
| Required | `end_at_step` | `INT` | 0 to 10000 |
| Required | `return_with_leftover_noise` | `COMBO` | Dropdown |
| Required | `preview_method` | `COMBO` | Dropdown |
| Required | `vae_decode` | `COMBO` | Dropdown |
| Optional | `optional_vae` | `VAE` | VAE |
| Optional | `script` | `SCRIPT` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CONDITIONING+` | `CONDITIONING` | Conditioning |
| Output 3 | `CONDITIONING-` | `CONDITIONING` | Conditioning |
| Output 4 | `LATENT` | `LATENT` | Latent samples |
| Output 5 | `VAE` | `VAE` | VAE |
| Output 6 | `IMAGE` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-9"></a>

### KSampler SDXL (Eff.)

Workflow ID `KSampler SDXL (Eff.)` · Menu `Efficiency Nodes/Sampling`

![KSampler SDXL (Eff.) · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sdxl_tuple` | `SDXL_TUPLE` | — |
| Required | `noise_seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `start_at_step` | `INT` | 0 to 10000 |
| Required | `refine_at_step` | `INT` | -1 to 10000 |
| Required | `preview_method` | `COMBO` | Dropdown |
| Required | `vae_decode` | `COMBO` | Dropdown |
| Optional | `optional_vae` | `VAE` | VAE |
| Optional | `script` | `SCRIPT` | — |
| Output 1 | `SDXL_TUPLE` | `SDXL_TUPLE` | — |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `VAE` | `VAE` | VAE |
| Output 4 | `IMAGE` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-10"></a>

### HighRes-Fix Script

Workflow ID `HighRes-Fix Script` · Menu `Efficiency Nodes/Scripts`

![HighRes-Fix Script · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `upscale_type` | `COMBO` | Dropdown |
| Required | `hires_ckpt_name` | `COMBO` | Dropdown |
| Required | `latent_upscaler` | `COMBO` | Dropdown |
| Required | `pixel_upscaler` | `COMBO` | Dropdown |
| Required | `upscale_by` | `FLOAT` | 0.01 to 8.0 |
| Required | `use_same_seed` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Required | `hires_steps` | `INT` | 1 to 10000 |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `iterations` | `INT` | 0 to 5 |
| Required | `use_controlnet` | `COMBO` | Dropdown |
| Required | `control_net_name` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `preprocessor` | `COMBO` | Dropdown |
| Required | `preprocessor_imgs` | `BOOLEAN` | Boolean |
| Optional | `script` | `SCRIPT` | — |
| Output 1 | `SCRIPT` | `SCRIPT` | — |

[Node index](nodes.md) · [Next](ports-02.md)
