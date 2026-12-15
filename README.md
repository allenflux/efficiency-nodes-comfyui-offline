# Efficiency Nodes

简体中文 · [English](README.en.md)

## 简介

把模型、LoRA 和 ControlNet 组合成可复用的采样配置。

**主要功能**

- 叠加多个 LoRA，分别调节模型与 CLIP 权重
- 用 XY 图对比采样器、CFG 或不同模型的结果
- 通过 `cache_models` 控制模型缓存

<details>
<summary>常用参数的可选值</summary>

- [Efficient Loader](docs-cn/ports-01.md#node-3) · `weight_interpretation`  
  `comfy` · `A1111` · `compel` · `comfy++` · `down_weight`
- [LoRA Stacker](docs-cn/ports-02.md#node-20) · `input_mode`  
  `simple` · `advanced`
- [KSampler (Efficient)](docs-cn/ports-01.md#node-7) · `scheduler`  
  `simple` · `sgm_uniform` · `karras` · `exponential` · `ddim_uniform` · `beta` · `normal` · `linear_quadratic` · `kl_optimal` · `AYS SD1` · `AYS SDXL` · `AYS SVD` · `GITS`
- [KSampler (Efficient)](docs-cn/ports-01.md#node-7) · `preview_method`  
  `auto` · `latent2rgb` · `taesd` · `vae_decoded_only` · `none`

</details>

<a name="catalog"></a>

[查看全部 40 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用网格比较采样参数</summary>

把基础模型、微调权重和控制网络组合成一组采样配置。用横轴改变采样步数、纵轴改变引导强度，在同一张对照图中查看组合效果。

相关节点　[Efficient Loader](docs-cn/ports-01.md#node-3) · [LoRA Stacker](docs-cn/ports-02.md#node-20) · [XY Plot](docs-cn/ports-02.md#node-13) · [KSampler (Efficient)](docs-cn/ports-01.md#node-7)

![用网格比较采样参数](docs-cn/art/workflow.svg)

![Efficient Loader 接线图](docs-cn/art/node-003.svg)

</details>

<details>
<summary>叠加半透明色块</summary>

在底图的 `(16, 8)` 位置叠加一个 `32 × 32` 色块，不透明度为 `50%`。

示例节点　[Image Overlay](docs-cn/ports-01.md#node-1)

![叠加半透明色块](docs-cn/art/node-001.svg)

</details>

<details>
<summary>用 XY 图对比 LoRA 模型与 CLIP 权重</summary>

![用 XY 图对比 LoRA 模型与 CLIP 权重](workflows/XYPlot%20-%20LoRA%20Model%20vs%20Clip%20Strengths.png)

</details>

<details>
<summary>分块放大海景插画</summary>

![分块放大海景插画](workflows/Tiled%20Upscaler%20Script.png)

</details>

## ComfyUI 工作流

[叠加半透明色块 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/120-image-overlay.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install efficiency-nodes-comfyui-offline@1.0.15 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `XY Plot`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# efficiency-nodes-comfyui-offline

Offline-ready, memory-guarded repackaging of [efficiency-nodes-comfyui](https://github.com/jags111/efficiency-nodes-comfyui) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`7` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `1` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
