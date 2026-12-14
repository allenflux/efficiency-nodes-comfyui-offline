# Efficiency Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `Image Overlay`　·　菜单 `Efficiency Nodes/Image`

![Image Overlay · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_image` | `IMAGE` | 图像批次 |
| 必填 | `overlay_image` | `IMAGE` | 图像批次 |
| 必填 | `overlay_resize` | `COMBO` | 下拉选项 |
| 必填 | `resize_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` |
| 必填 | `rescale_factor` | `FLOAT` | 0.01 ～ 16.0 |
| 必填 | `width` | `INT` | 0 ～ 16384 |
| 必填 | `height` | `INT` | 0 ～ 16384 |
| 必填 | `x_offset` | `INT` | -48000 ～ 48000 |
| 必填 | `y_offset` | `INT` | -48000 ～ 48000 |
| 必填 | `rotation` | `INT` | -180 ～ 180 |
| 必填 | `opacity` | `FLOAT` | 0 ～ 100 |
| 可选 | `optional_mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-2"></a>

### Eff. Loader SDXL

工作流标识 `Eff. Loader SDXL`　·　菜单 `Efficiency Nodes/Loaders`

![Eff. Loader SDXL · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_ckpt_name` | `COMBO` | 下拉选项 |
| 必填 | `base_clip_skip` | `INT` | -24 ～ -1 |
| 必填 | `refiner_ckpt_name` | `COMBO` | 下拉选项 |
| 必填 | `refiner_clip_skip` | `INT` | -24 ～ -1 |
| 必填 | `positive_ascore` | `FLOAT` | 0.0 ～ 1000.0 |
| 必填 | `negative_ascore` | `FLOAT` | 0.0 ～ 1000.0 |
| 必填 | `vae_name` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `STRING` | 文本 |
| 必填 | `negative` | `STRING` | 文本 |
| 必填 | `token_normalization` | `COMBO` | 下拉选项 |
| 必填 | `weight_interpretation` | `COMBO` | 下拉选项 |
| 必填 | `empty_latent_width` | `INT` | 64 ～ 16384 |
| 必填 | `empty_latent_height` | `INT` | 64 ～ 16384 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `SDXL_TUPLE` | `SDXL_TUPLE` | — |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `VAE` | `VAE` | 图像编解码器 |
| 输出 4 | `DEPENDENCIES` | `DEPENDENCIES` | — |

<a name="node-3"></a>

### Efficient Loader

工作流标识 `Efficient Loader`　·　菜单 `Efficiency Nodes/Loaders`

![Efficient Loader · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 必填 | `vae_name` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip` | `INT` | -24 ～ -1 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `lora_model_strength` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_clip_strength` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `positive` | `STRING` | 文本 |
| 必填 | `negative` | `STRING` | 文本 |
| 必填 | `token_normalization` | `COMBO` | 下拉选项 |
| 必填 | `weight_interpretation` | `COMBO` | 下拉选项 |
| 必填 | `empty_latent_width` | `INT` | 64 ～ 16384 |
| 必填 | `empty_latent_height` | `INT` | 64 ～ 16384 |
| 必填 | `batch_size` | `INT` | 1 ～ 262144 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CONDITIONING+` | `CONDITIONING` | 条件数据 |
| 输出 3 | `CONDITIONING-` | `CONDITIONING` | 条件数据 |
| 输出 4 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 5 | `VAE` | `VAE` | 图像编解码器 |
| 输出 6 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 7 | `DEPENDENCIES` | `DEPENDENCIES` | — |

<a name="node-4"></a>

### LoRA Stack to String converter

工作流标识 `LoRA Stack to String converter`　·　菜单 `Efficiency Nodes/Misc`

![LoRA Stack to String converter · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LoRA string` | `STRING` | 文本 |

<a name="node-5"></a>

### Pack SDXL Tuple

工作流标识 `Pack SDXL Tuple`　·　菜单 `Efficiency Nodes/Misc`

![Pack SDXL Tuple · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_model` | `MODEL` | 扩散模型 |
| 必填 | `base_clip` | `CLIP` | 文本编码器 |
| 必填 | `base_positive` | `CONDITIONING` | 条件数据 |
| 必填 | `base_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `refiner_model` | `MODEL` | 扩散模型 |
| 必填 | `refiner_clip` | `CLIP` | 文本编码器 |
| 必填 | `refiner_positive` | `CONDITIONING` | 条件数据 |
| 必填 | `refiner_negative` | `CONDITIONING` | 条件数据 |
| 输出 1 | `SDXL_TUPLE` | `SDXL_TUPLE` | — |

<a name="node-6"></a>

### Unpack SDXL Tuple

工作流标识 `Unpack SDXL Tuple`　·　菜单 `Efficiency Nodes/Misc`

![Unpack SDXL Tuple · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sdxl_tuple` | `SDXL_TUPLE` | — |
| 输出 1 | `BASE_MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `BASE_CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `BASE_CONDITIONING+` | `CONDITIONING` | 条件数据 |
| 输出 4 | `BASE_CONDITIONING-` | `CONDITIONING` | 条件数据 |
| 输出 5 | `REFINER_MODEL` | `MODEL` | 扩散模型 |
| 输出 6 | `REFINER_CLIP` | `CLIP` | 文本编码器 |
| 输出 7 | `REFINER_CONDITIONING+` | `CONDITIONING` | 条件数据 |
| 输出 8 | `REFINER_CONDITIONING-` | `CONDITIONING` | 条件数据 |

<a name="node-7"></a>

### KSampler (Efficient)

工作流标识 `KSampler (Efficient)`　·　菜单 `Efficiency Nodes/Sampling`

![KSampler (Efficient) · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `preview_method` | `COMBO` | 下拉选项 |
| 必填 | `vae_decode` | `COMBO` | 下拉选项 |
| 可选 | `optional_vae` | `VAE` | 图像编解码器 |
| 可选 | `script` | `SCRIPT` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CONDITIONING+` | `CONDITIONING` | 条件数据 |
| 输出 3 | `CONDITIONING-` | `CONDITIONING` | 条件数据 |
| 输出 4 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 5 | `VAE` | `VAE` | 图像编解码器 |
| 输出 6 | `IMAGE` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-8"></a>

### KSampler Adv. (Efficient)

工作流标识 `KSampler Adv. (Efficient)`　·　菜单 `Efficiency Nodes/Sampling`

![KSampler Adv. (Efficient) · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `add_noise` | `COMBO` | 下拉选项 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `start_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `end_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `return_with_leftover_noise` | `COMBO` | 下拉选项 |
| 必填 | `preview_method` | `COMBO` | 下拉选项 |
| 必填 | `vae_decode` | `COMBO` | 下拉选项 |
| 可选 | `optional_vae` | `VAE` | 图像编解码器 |
| 可选 | `script` | `SCRIPT` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CONDITIONING+` | `CONDITIONING` | 条件数据 |
| 输出 3 | `CONDITIONING-` | `CONDITIONING` | 条件数据 |
| 输出 4 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 5 | `VAE` | `VAE` | 图像编解码器 |
| 输出 6 | `IMAGE` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-9"></a>

### KSampler SDXL (Eff.)

工作流标识 `KSampler SDXL (Eff.)`　·　菜单 `Efficiency Nodes/Sampling`

![KSampler SDXL (Eff.) · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sdxl_tuple` | `SDXL_TUPLE` | — |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `start_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `refine_at_step` | `INT` | -1 ～ 10000 |
| 必填 | `preview_method` | `COMBO` | 下拉选项 |
| 必填 | `vae_decode` | `COMBO` | 下拉选项 |
| 可选 | `optional_vae` | `VAE` | 图像编解码器 |
| 可选 | `script` | `SCRIPT` | — |
| 输出 1 | `SDXL_TUPLE` | `SDXL_TUPLE` | — |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `VAE` | `VAE` | 图像编解码器 |
| 输出 4 | `IMAGE` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-10"></a>

### HighRes-Fix Script

工作流标识 `HighRes-Fix Script`　·　菜单 `Efficiency Nodes/Scripts`

![HighRes-Fix Script · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `upscale_type` | `COMBO` | 下拉选项 |
| 必填 | `hires_ckpt_name` | `COMBO` | 下拉选项 |
| 必填 | `latent_upscaler` | `COMBO` | 下拉选项 |
| 必填 | `pixel_upscaler` | `COMBO` | 下拉选项 |
| 必填 | `upscale_by` | `FLOAT` | 0.01 ～ 8.0 |
| 必填 | `use_same_seed` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `hires_steps` | `INT` | 1 ～ 10000 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `iterations` | `INT` | 0 ～ 5 |
| 必填 | `use_controlnet` | `COMBO` | 下拉选项 |
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `preprocessor` | `COMBO` | 下拉选项 |
| 必填 | `preprocessor_imgs` | `BOOLEAN` | 布尔值 |
| 可选 | `script` | `SCRIPT` | — |
| 输出 1 | `SCRIPT` | `SCRIPT` | — |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
