# Efficiency Nodes · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [Efficiency Nodes/Image](#group-1) (1)
- [Efficiency Nodes/Loaders](#group-2) (2)
- [Efficiency Nodes/Misc](#group-3) (3)
- [Efficiency Nodes/Sampling](#group-4) (3)
- [Efficiency Nodes/Scripts](#group-5) (4)
- [Efficiency Nodes/Simple Eval](#group-6) (4)
- [Efficiency Nodes/Stackers](#group-7) (3)
- [Efficiency Nodes/XY Inputs](#group-8) (20)

</details>

<a name="group-1"></a>

### Efficiency Nodes/Image

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Image Overlay](ports-01.md#node-1) | `Image Overlay` | 11 / 1 | `IMAGE` |

<a name="group-2"></a>

### Efficiency Nodes/Loaders

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Eff. Loader SDXL](ports-01.md#node-2) | `Eff. Loader SDXL` | 14 / 2 | `SDXL_TUPLE` · `LATENT` · `VAE` … |
| [Efficient Loader](ports-01.md#node-3) | `Efficient Loader` | 13 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |

<a name="group-3"></a>

### Efficiency Nodes/Misc

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [LoRA Stack to String converter](ports-01.md#node-4) | `LoRA Stack to String converter` | 1 / 0 | `STRING` |
| [Pack SDXL Tuple](ports-01.md#node-5) | `Pack SDXL Tuple` | 8 / 0 | `SDXL_TUPLE` |
| [Unpack SDXL Tuple](ports-01.md#node-6) | `Unpack SDXL Tuple` | 1 / 0 | `MODEL` · `CLIP` · `CONDITIONING` |

<a name="group-4"></a>

### Efficiency Nodes/Sampling

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [KSampler (Efficient)](ports-01.md#node-7) | `KSampler (Efficient)` | 12 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [KSampler Adv. (Efficient)](ports-01.md#node-8) | `KSampler Adv. (Efficient)` | 15 / 2 | `MODEL` · `CONDITIONING` · `LATENT` … |
| [KSampler SDXL (Eff.)](ports-01.md#node-9) | `KSampler SDXL (Eff.)` | 11 / 2 | `SDXL_TUPLE` · `LATENT` · `VAE` … |

<a name="group-5"></a>

### Efficiency Nodes/Scripts

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [HighRes-Fix Script](ports-01.md#node-10) | `HighRes-Fix Script` | 15 / 1 | `SCRIPT` |
| [Noise Control Script](ports-02.md#node-11) | `Noise Control Script` | 5 / 1 | `SCRIPT` |
| [Tiled Upscaler Script](ports-02.md#node-12) | `Tiled Upscaler Script` | 9 / 1 | `SCRIPT` |
| [XY Plot](ports-02.md#node-13) | `XY Plot` | 5 / 3 | `SCRIPT` |

<a name="group-6"></a>

### Efficiency Nodes/Simple Eval

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Evaluate Floats](ports-02.md#node-14) | `Evaluate Floats` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Integers](ports-02.md#node-15) | `Evaluate Integers` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Strings](ports-02.md#node-16) | `Evaluate Strings` | 2 / 3 | `STRING` |
| [Simple Eval Examples](ports-02.md#node-17) | `Simple Eval Examples` | 1 / 0 | 无输出端口 |

<a name="group-7"></a>

### Efficiency Nodes/Stackers

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply ControlNet Stack](ports-02.md#node-18) | `Apply ControlNet Stack` | 2 / 1 | `CONDITIONING` |
| [Control Net Stacker](ports-02.md#node-19) | `Control Net Stacker` | 5 / 1 | `CONTROL_NET_STACK` |
| [LoRA Stacker](ports-02.md#node-20) | `LoRA Stacker` | 202 / 1 | `LORA_STACK` |

<a name="group-8"></a>

### Efficiency Nodes/XY Inputs

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Join XY Inputs of Same Type](ports-03.md#node-21) | `Join XY Inputs of Same Type` | 2 / 0 | `XY` |
| [Manual XY Entry Info](ports-03.md#node-22) | `Manual XY Entry Info` | 1 / 0 | 无输出端口 |
| [XY Input: Add/Return Noise](ports-03.md#node-23) | `XY Input: Add/Return Noise` | 1 / 0 | `XY` |
| [XY Input: Aesthetic Score](ports-03.md#node-24) | `XY Input: Aesthetic Score` | 4 / 0 | `XY` |
| [XY Input: CFG Scale](ports-03.md#node-25) | `XY Input: CFG Scale` | 3 / 0 | `XY` |
| [XY Input: Checkpoint](ports-03.md#node-26) | `XY Input: Checkpoint` | 157 / 0 | `XY` |
| [XY Input: Clip Skip](ports-03.md#node-27) | `XY Input: Clip Skip` | 4 / 0 | `XY` |
| [XY Input: Control Net](ports-03.md#node-28) | `XY Input: Control Net` | 13 / 1 | `XY` |
| [XY Input: Control Net Plot](ports-03.md#node-29) | `XY Input: Control Net Plot` | 12 / 1 | `XY` |
| [XY Input: Denoise](ports-03.md#node-30) | `XY Input: Denoise` | 3 / 0 | `XY` |
| [XY Input: LoRA](ports-04.md#node-31) | `XY Input: LoRA` | 158 / 1 | `XY` |
| [XY Input: LoRA Plot](ports-04.md#node-32) | `XY Input: LoRA Plot` | 13 / 1 | `XY` |
| [XY Input: LoRA Stacks](ports-04.md#node-33) | `XY Input: LoRA Stacks` | 1 / 5 | `XY` |
| [XY Input: Manual XY Entry](ports-04.md#node-34) | `XY Input: Manual XY Entry` | 2 / 0 | `XY` |
| [XY Input: Prompt S/R](ports-04.md#node-35) | `XY Input: Prompt S/R` | 52 / 0 | `XY` |
| [XY Input: Refiner On/Off](ports-04.md#node-36) | `XY Input: Refiner On/Off` | 1 / 0 | `XY` |
| [XY Input: Sampler/Scheduler](ports-04.md#node-37) | `XY Input: Sampler/Scheduler` | 102 / 0 | `XY` |
| [XY Input: Seeds++ Batch](ports-04.md#node-38) | `XY Input: Seeds++ Batch` | 1 / 0 | `XY` |
| [XY Input: Steps](ports-04.md#node-39) | `XY Input: Steps` | 10 / 0 | `XY` |
| [XY Input: VAE](ports-04.md#node-40) | `XY Input: VAE` | 56 / 0 | `XY` |
