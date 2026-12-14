# efficiency-nodes-comfyui · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Noise Control Script](#node-11) | `Noise Control Script` | 5 / 1 | `SCRIPT` |
| [Tiled Upscaler Script](#node-12) | `Tiled Upscaler Script` | 9 / 1 | `SCRIPT` |
| [XY Plot](#node-13) | `XY Plot` | 5 / 3 | `SCRIPT` |
| [Evaluate Floats](#node-14) | `Evaluate Floats` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Integers](#node-15) | `Evaluate Integers` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Strings](#node-16) | `Evaluate Strings` | 2 / 3 | `STRING` |
| [Simple Eval Examples](#node-17) | `Simple Eval Examples` | 1 / 0 | 无输出端口 |
| [Apply ControlNet Stack](#node-18) | `Apply ControlNet Stack` | 2 / 1 | `CONDITIONING` |
| [Control Net Stacker](#node-19) | `Control Net Stacker` | 5 / 1 | `CONTROL_NET_STACK` |
| [LoRA Stacker](#node-20) | `LoRA Stacker` | 202 / 1 | `LORA_STACK` |

<a name="node-11"></a>

### Noise Control Script

工作流标识 `Noise Control Script`　·　菜单 `Efficiency Nodes/Scripts`

```mermaid
flowchart LR
    N["Noise Control Script"]
    A["rng_source · COMBO<br/>cfg_denoiser · BOOLEAN<br/>add_seed_noise · BOOLEAN<br/>seed · INT<br/>另有 1 项"] -->|必填| N
    B["script · SCRIPT"] -->|可选| N
    N -->|输出| Z["SCRIPT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `rng_source` | `COMBO` | 下拉选项 |
| 必填 | `cfg_denoiser` | `BOOLEAN` | 布尔值 |
| 必填 | `add_seed_noise` | `BOOLEAN` | 布尔值 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `weight` | `FLOAT` | 0 ～ 1 |
| 可选 | `script` | `SCRIPT` | — |
| 输出 1 | `SCRIPT` | `SCRIPT` | — |

<a name="node-12"></a>

### Tiled Upscaler Script

工作流标识 `Tiled Upscaler Script`　·　菜单 `Efficiency Nodes/Scripts`

```mermaid
flowchart LR
    N["Tiled Upscaler Script"]
    A["upscale_by · FLOAT<br/>tile_size · INT<br/>tiling_strategy · COMBO<br/>tiling_steps · INT<br/>另有 5 项"] -->|必填| N
    B["script · SCRIPT"] -->|可选| N
    N -->|输出| Z["SCRIPT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `upscale_by` | `FLOAT` | 0.01 ～ 8.0 |
| 必填 | `tile_size` | `INT` | 256 ～ 16384 |
| 必填 | `tiling_strategy` | `COMBO` | 下拉选项 |
| 必填 | `tiling_steps` | `INT` | 1 ～ 10000 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `use_controlnet` | `BOOLEAN` | 布尔值 |
| 必填 | `tile_controlnet` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `script` | `SCRIPT` | — |
| 输出 1 | `SCRIPT` | `SCRIPT` | — |

<a name="node-13"></a>

### XY Plot

工作流标识 `XY Plot`　·　菜单 `Efficiency Nodes/Scripts`

```mermaid
flowchart LR
    N["XY Plot"]
    A["grid_spacing · INT<br/>XY_flip · COMBO<br/>Y_label_orientation · COMBO<br/>cache_models · COMBO<br/>另有 1 项"] -->|必填| N
    B["dependencies · DEPENDENCIES<br/>X · XY<br/>Y · XY"] -->|可选| N
    N -->|输出| Z["SCRIPT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `grid_spacing` | `INT` | 0 ～ 500 |
| 必填 | `XY_flip` | `COMBO` | 下拉选项 |
| 必填 | `Y_label_orientation` | `COMBO` | 下拉选项 |
| 必填 | `cache_models` | `COMBO` | 下拉选项 |
| 必填 | `ksampler_output_image` | `COMBO` | 下拉选项 |
| 可选 | `dependencies` | `DEPENDENCIES` | — |
| 可选 | `X` | `XY` | — |
| 可选 | `Y` | `XY` | — |
| 输出 1 | `SCRIPT` | `SCRIPT` | — |

<a name="node-14"></a>

### Evaluate Floats

工作流标识 `Evaluate Floats`　·　菜单 `Efficiency Nodes/Simple Eval`

```mermaid
flowchart LR
    N["Evaluate Floats"]
    A["python_expression · STRING<br/>print_to_console · COMBO"] -->|必填| N
    B["a · FLOAT<br/>b · FLOAT<br/>c · FLOAT"] -->|可选| N
    N -->|输出| Z["INT<br/>FLOAT<br/>STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `python_expression` | `STRING` | 文本 |
| 必填 | `print_to_console` | `COMBO` | 下拉选项 |
| 可选 | `a` | `FLOAT` | 浮点数 |
| 可选 | `b` | `FLOAT` | 浮点数 |
| 可选 | `c` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `STRING` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-15"></a>

### Evaluate Integers

工作流标识 `Evaluate Integers`　·　菜单 `Efficiency Nodes/Simple Eval`

```mermaid
flowchart LR
    N["Evaluate Integers"]
    A["python_expression · STRING<br/>print_to_console · COMBO"] -->|必填| N
    B["a · INT<br/>b · INT<br/>c · INT"] -->|可选| N
    N -->|输出| Z["INT<br/>FLOAT<br/>STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `python_expression` | `STRING` | 文本 |
| 必填 | `print_to_console` | `COMBO` | 下拉选项 |
| 可选 | `a` | `INT` | -48000 ～ 48000 |
| 可选 | `b` | `INT` | -48000 ～ 48000 |
| 可选 | `c` | `INT` | -48000 ～ 48000 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |
| 输出 3 | `STRING` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-16"></a>

### Evaluate Strings

工作流标识 `Evaluate Strings`　·　菜单 `Efficiency Nodes/Simple Eval`

```mermaid
flowchart LR
    N["Evaluate Strings"]
    A["python_expression · STRING<br/>print_to_console · COMBO"] -->|必填| N
    B["a · STRING<br/>b · STRING<br/>c · STRING"] -->|可选| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `python_expression` | `STRING` | 文本 |
| 必填 | `print_to_console` | `COMBO` | 下拉选项 |
| 可选 | `a` | `STRING` | 文本 |
| 可选 | `b` | `STRING` | 文本 |
| 可选 | `c` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-17"></a>

### Simple Eval Examples

工作流标识 `Simple Eval Examples`　·　菜单 `Efficiency Nodes/Simple Eval`

```mermaid
flowchart LR
    N["Simple Eval Examples"]
    A["models_text · STRING"] -->|必填| N
    N --> Z["无数据输出端口"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `models_text` | `STRING` | 文本 |

<a name="node-18"></a>

### Apply ControlNet Stack

工作流标识 `Apply ControlNet Stack`　·　菜单 `Efficiency Nodes/Stackers`

```mermaid
flowchart LR
    N["Apply ControlNet Stack"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING"] -->|必填| N
    B["cnet_stack · CONTROL_NET_STACK"] -->|可选| N
    N -->|输出| Z["CONDITIONING+ · CONDITIONING<br/>CONDITIONING- · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `CONDITIONING+` | `CONDITIONING` | 条件数据 |
| 输出 2 | `CONDITIONING-` | `CONDITIONING` | 条件数据 |

<a name="node-19"></a>

### Control Net Stacker

工作流标识 `Control Net Stacker`　·　菜单 `Efficiency Nodes/Stackers`

```mermaid
flowchart LR
    N["Control Net Stacker"]
    A["control_net · CONTROL_NET<br/>image · IMAGE<br/>strength · FLOAT<br/>start_percent · FLOAT<br/>另有 1 项"] -->|必填| N
    B["cnet_stack · CONTROL_NET_STACK"] -->|可选| N
    N -->|输出| Z["CNET_STACK · CONTROL_NET_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net` | `CONTROL_NET` | 控制网络 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-20"></a>

### LoRA Stacker

工作流标识 `LoRA Stacker`　·　菜单 `Efficiency Nodes/Stackers`

```mermaid
flowchart LR
    N["LoRA Stacker"]
    A["input_mode · COMBO<br/>lora_count · INT<br/>lora_name_1 · COMBO<br/>lora_wt_1 · FLOAT<br/>另有 198 项"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["LORA_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `lora_count` | `INT` | 0 ～ 50 |
| 必填 | `lora_name_1` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_2` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_3` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_4` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_5` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_6` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_6` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_6` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_6` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_7` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_7` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_7` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_7` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_8` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_8` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_8` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_8` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_9` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_9` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_9` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_9` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_10` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_10` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_10` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_10` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_11` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_11` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_11` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_11` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_12` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_12` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_12` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_12` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_13` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_13` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_13` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_13` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_14` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_14` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_14` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_14` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_15` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_15` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_15` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_15` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_16` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_16` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_16` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_16` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_17` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_17` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_17` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_17` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_18` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_18` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_18` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_18` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_19` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_19` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_19` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_19` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_20` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_20` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_20` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_20` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_21` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_21` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_21` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_21` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_22` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_22` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_22` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_22` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_23` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_23` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_23` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_23` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_24` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_24` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_24` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_24` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_25` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_25` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_25` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_25` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_26` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_26` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_26` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_26` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_27` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_27` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_27` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_27` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_28` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_28` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_28` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_28` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_29` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_29` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_29` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_29` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_30` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_30` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_30` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_30` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_31` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_31` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_31` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_31` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_32` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_32` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_32` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_32` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_33` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_33` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_33` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_33` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_34` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_34` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_34` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_34` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_35` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_35` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_35` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_35` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_36` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_36` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_36` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_36` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_37` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_37` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_37` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_37` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_38` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_38` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_38` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_38` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_39` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_39` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_39` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_39` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_40` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_40` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_40` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_40` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_41` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_41` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_41` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_41` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_42` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_42` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_42` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_42` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_43` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_43` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_43` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_43` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_44` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_44` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_44` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_44` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_45` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_45` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_45` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_45` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_46` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_46` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_46` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_46` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_47` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_47` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_47` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_47` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_48` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_48` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_48` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_48` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_49` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_49` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_49` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_49` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_50` | `COMBO` | 下拉选项 |
| 必填 | `lora_wt_50` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `model_str_50` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_50` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
