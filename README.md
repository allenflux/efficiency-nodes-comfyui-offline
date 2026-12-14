<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Efficiency Nodes · 复用采样配置，生成多组参数对照图"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/120-image-overlay.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

把模型、LoRA 和 ControlNet 组合成可复用的采样配置。用高分辨率修复或 XY 参数对比脚本测试不同配置，减少逐条重接工作流的操作。

## 使用示例

![加载基础模型 → 组合多组微调权重 → 设置横纵轴参数 → 采样生成对照图](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.15**　·　**40** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install efficiency-nodes-comfyui-offline@1.0.15 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Image Overlay**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Image Overlay](docs-cn/ports-01.md#node-1) | `Image Overlay` | 11 / 1 | `IMAGE` |
| [Eff. Loader SDXL](docs-cn/ports-01.md#node-2) | `Eff. Loader SDXL` | 14 / 2 | `SDXL_TUPLE` · `LATENT` · `VAE` … |
| [Efficient Loader](docs-cn/ports-01.md#node-3) | `Efficient Loader` | 13 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [LoRA Stack to String converter](docs-cn/ports-01.md#node-4) | `LoRA Stack to String converter` | 1 / 0 | `STRING` |
| [Pack SDXL Tuple](docs-cn/ports-01.md#node-5) | `Pack SDXL Tuple` | 8 / 0 | `SDXL_TUPLE` |
| [Unpack SDXL Tuple](docs-cn/ports-01.md#node-6) | `Unpack SDXL Tuple` | 1 / 0 | `MODEL` · `CLIP` · `CONDITIONING` |
| [KSampler (Efficient)](docs-cn/ports-01.md#node-7) | `KSampler (Efficient)` | 12 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [KSampler Adv. (Efficient)](docs-cn/ports-01.md#node-8) | `KSampler Adv. (Efficient)` | 15 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [KSampler SDXL (Eff.)](docs-cn/ports-01.md#node-9) | `KSampler SDXL (Eff.)` | 11 / 2 | `SDXL_TUPLE` · `LATENT` · `VAE` … |
| [HighRes-Fix Script](docs-cn/ports-01.md#node-10) | `HighRes-Fix Script` | 15 / 1 | `SCRIPT` |
| [Noise Control Script](docs-cn/ports-02.md#node-11) | `Noise Control Script` | 5 / 1 | `SCRIPT` |
| [Tiled Upscaler Script](docs-cn/ports-02.md#node-12) | `Tiled Upscaler Script` | 9 / 1 | `SCRIPT` |
| [XY Plot](docs-cn/ports-02.md#node-13) | `XY Plot` | 5 / 3 | `SCRIPT` |
| [Evaluate Floats](docs-cn/ports-02.md#node-14) | `Evaluate Floats` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Integers](docs-cn/ports-02.md#node-15) | `Evaluate Integers` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Strings](docs-cn/ports-02.md#node-16) | `Evaluate Strings` | 2 / 3 | `STRING` |
| [Simple Eval Examples](docs-cn/ports-02.md#node-17) | `Simple Eval Examples` | 1 / 0 | 无输出端口 |
| [Apply ControlNet Stack](docs-cn/ports-02.md#node-18) | `Apply ControlNet Stack` | 2 / 1 | `CONDITIONING` |
| [Control Net Stacker](docs-cn/ports-02.md#node-19) | `Control Net Stacker` | 5 / 1 | `CONTROL_NET_STACK` |
| [LoRA Stacker](docs-cn/ports-02.md#node-20) | `LoRA Stacker` | 202 / 1 | `LORA_STACK` |
| [Join XY Inputs of Same Type](docs-cn/ports-03.md#node-21) | `Join XY Inputs of Same Type` | 2 / 0 | `XY` |
| [Manual XY Entry Info](docs-cn/ports-03.md#node-22) | `Manual XY Entry Info` | 1 / 0 | 无输出端口 |
| [XY Input: Add/Return Noise](docs-cn/ports-03.md#node-23) | `XY Input: Add/Return Noise` | 1 / 0 | `XY` |
| [XY Input: Aesthetic Score](docs-cn/ports-03.md#node-24) | `XY Input: Aesthetic Score` | 4 / 0 | `XY` |
| [XY Input: CFG Scale](docs-cn/ports-03.md#node-25) | `XY Input: CFG Scale` | 3 / 0 | `XY` |
| [XY Input: Checkpoint](docs-cn/ports-03.md#node-26) | `XY Input: Checkpoint` | 157 / 0 | `XY` |
| [XY Input: Clip Skip](docs-cn/ports-03.md#node-27) | `XY Input: Clip Skip` | 4 / 0 | `XY` |
| [XY Input: Control Net](docs-cn/ports-03.md#node-28) | `XY Input: Control Net` | 13 / 1 | `XY` |
| [XY Input: Control Net Plot](docs-cn/ports-03.md#node-29) | `XY Input: Control Net Plot` | 12 / 1 | `XY` |
| [XY Input: Denoise](docs-cn/ports-03.md#node-30) | `XY Input: Denoise` | 3 / 0 | `XY` |
| [XY Input: LoRA](docs-cn/ports-04.md#node-31) | `XY Input: LoRA` | 158 / 1 | `XY` |
| [XY Input: LoRA Plot](docs-cn/ports-04.md#node-32) | `XY Input: LoRA Plot` | 13 / 1 | `XY` |
| [XY Input: LoRA Stacks](docs-cn/ports-04.md#node-33) | `XY Input: LoRA Stacks` | 1 / 5 | `XY` |
| [XY Input: Manual XY Entry](docs-cn/ports-04.md#node-34) | `XY Input: Manual XY Entry` | 2 / 0 | `XY` |
| [XY Input: Prompt S/R](docs-cn/ports-04.md#node-35) | `XY Input: Prompt S/R` | 52 / 0 | `XY` |
| [XY Input: Refiner On/Off](docs-cn/ports-04.md#node-36) | `XY Input: Refiner On/Off` | 1 / 0 | `XY` |
| [XY Input: Sampler/Scheduler](docs-cn/ports-04.md#node-37) | `XY Input: Sampler/Scheduler` | 102 / 0 | `XY` |
| [XY Input: Seeds++ Batch](docs-cn/ports-04.md#node-38) | `XY Input: Seeds++ Batch` | 1 / 0 | `XY` |
| [XY Input: Steps](docs-cn/ports-04.md#node-39) | `XY Input: Steps` | 10 / 0 | `XY` |
| [XY Input: VAE](docs-cn/ports-04.md#node-40) | `XY Input: VAE` | 56 / 0 | `XY` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
