# efficiency-nodes-comfyui · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [XY Input: LoRA](#node-31) | `XY Input: LoRA` | 158 / 1 | `XY` |
| [XY Input: LoRA Plot](#node-32) | `XY Input: LoRA Plot` | 13 / 1 | `XY` |
| [XY Input: LoRA Stacks](#node-33) | `XY Input: LoRA Stacks` | 1 / 5 | `XY` |
| [XY Input: Manual XY Entry](#node-34) | `XY Input: Manual XY Entry` | 2 / 0 | `XY` |
| [XY Input: Prompt S/R](#node-35) | `XY Input: Prompt S/R` | 52 / 0 | `XY` |
| [XY Input: Refiner On/Off](#node-36) | `XY Input: Refiner On/Off` | 1 / 0 | `XY` |
| [XY Input: Sampler/Scheduler](#node-37) | `XY Input: Sampler/Scheduler` | 102 / 0 | `XY` |
| [XY Input: Seeds++ Batch](#node-38) | `XY Input: Seeds++ Batch` | 1 / 0 | `XY` |
| [XY Input: Steps](#node-39) | `XY Input: Steps` | 10 / 0 | `XY` |
| [XY Input: VAE](#node-40) | `XY Input: VAE` | 56 / 0 | `XY` |

<a name="node-31"></a>

### XY Input: LoRA

工作流标识 `XY Input: LoRA`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  LoRA"]
    A["input_mode · COMBO<br/>batch_path · STRING<br/>subdirectories · BOOLEAN<br/>batch_sort · COMBO<br/>另有 154 项"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `batch_path` | `STRING` | 文本 |
| 必填 | `subdirectories` | `BOOLEAN` | 布尔值 |
| 必填 | `batch_sort` | `COMBO` | 下拉选项 |
| 必填 | `batch_max` | `INT` | -1 ～ 50 |
| 必填 | `lora_count` | `INT` | 0 ～ 50 |
| 必填 | `model_strength` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_strength` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_1` | `COMBO` | 下拉选项 |
| 必填 | `model_str_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_2` | `COMBO` | 下拉选项 |
| 必填 | `model_str_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_3` | `COMBO` | 下拉选项 |
| 必填 | `model_str_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_4` | `COMBO` | 下拉选项 |
| 必填 | `model_str_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_5` | `COMBO` | 下拉选项 |
| 必填 | `model_str_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_6` | `COMBO` | 下拉选项 |
| 必填 | `model_str_6` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_6` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_7` | `COMBO` | 下拉选项 |
| 必填 | `model_str_7` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_7` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_8` | `COMBO` | 下拉选项 |
| 必填 | `model_str_8` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_8` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_9` | `COMBO` | 下拉选项 |
| 必填 | `model_str_9` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_9` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_10` | `COMBO` | 下拉选项 |
| 必填 | `model_str_10` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_10` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_11` | `COMBO` | 下拉选项 |
| 必填 | `model_str_11` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_11` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_12` | `COMBO` | 下拉选项 |
| 必填 | `model_str_12` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_12` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_13` | `COMBO` | 下拉选项 |
| 必填 | `model_str_13` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_13` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_14` | `COMBO` | 下拉选项 |
| 必填 | `model_str_14` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_14` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_15` | `COMBO` | 下拉选项 |
| 必填 | `model_str_15` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_15` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_16` | `COMBO` | 下拉选项 |
| 必填 | `model_str_16` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_16` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_17` | `COMBO` | 下拉选项 |
| 必填 | `model_str_17` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_17` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_18` | `COMBO` | 下拉选项 |
| 必填 | `model_str_18` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_18` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_19` | `COMBO` | 下拉选项 |
| 必填 | `model_str_19` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_19` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_20` | `COMBO` | 下拉选项 |
| 必填 | `model_str_20` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_20` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_21` | `COMBO` | 下拉选项 |
| 必填 | `model_str_21` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_21` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_22` | `COMBO` | 下拉选项 |
| 必填 | `model_str_22` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_22` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_23` | `COMBO` | 下拉选项 |
| 必填 | `model_str_23` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_23` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_24` | `COMBO` | 下拉选项 |
| 必填 | `model_str_24` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_24` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_25` | `COMBO` | 下拉选项 |
| 必填 | `model_str_25` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_25` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_26` | `COMBO` | 下拉选项 |
| 必填 | `model_str_26` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_26` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_27` | `COMBO` | 下拉选项 |
| 必填 | `model_str_27` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_27` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_28` | `COMBO` | 下拉选项 |
| 必填 | `model_str_28` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_28` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_29` | `COMBO` | 下拉选项 |
| 必填 | `model_str_29` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_29` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_30` | `COMBO` | 下拉选项 |
| 必填 | `model_str_30` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_30` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_31` | `COMBO` | 下拉选项 |
| 必填 | `model_str_31` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_31` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_32` | `COMBO` | 下拉选项 |
| 必填 | `model_str_32` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_32` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_33` | `COMBO` | 下拉选项 |
| 必填 | `model_str_33` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_33` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_34` | `COMBO` | 下拉选项 |
| 必填 | `model_str_34` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_34` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_35` | `COMBO` | 下拉选项 |
| 必填 | `model_str_35` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_35` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_36` | `COMBO` | 下拉选项 |
| 必填 | `model_str_36` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_36` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_37` | `COMBO` | 下拉选项 |
| 必填 | `model_str_37` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_37` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_38` | `COMBO` | 下拉选项 |
| 必填 | `model_str_38` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_38` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_39` | `COMBO` | 下拉选项 |
| 必填 | `model_str_39` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_39` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_40` | `COMBO` | 下拉选项 |
| 必填 | `model_str_40` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_40` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_41` | `COMBO` | 下拉选项 |
| 必填 | `model_str_41` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_41` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_42` | `COMBO` | 下拉选项 |
| 必填 | `model_str_42` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_42` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_43` | `COMBO` | 下拉选项 |
| 必填 | `model_str_43` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_43` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_44` | `COMBO` | 下拉选项 |
| 必填 | `model_str_44` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_44` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_45` | `COMBO` | 下拉选项 |
| 必填 | `model_str_45` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_45` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_46` | `COMBO` | 下拉选项 |
| 必填 | `model_str_46` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_46` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_47` | `COMBO` | 下拉选项 |
| 必填 | `model_str_47` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_47` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_48` | `COMBO` | 下拉选项 |
| 必填 | `model_str_48` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_48` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_49` | `COMBO` | 下拉选项 |
| 必填 | `model_str_49` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_49` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_name_50` | `COMBO` | 下拉选项 |
| 必填 | `model_str_50` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_str_50` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-32"></a>

### XY Input: LoRA Plot

工作流标识 `XY Input: LoRA Plot`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  LoRA Plot"]
    A["input_mode · COMBO<br/>lora_name · COMBO<br/>model_strength · FLOAT<br/>clip_strength · FLOAT<br/>另有 9 项"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["X · XY<br/>Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `model_strength` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_strength` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `X_batch_count` | `INT` | 0 ～ 50 |
| 必填 | `X_batch_path` | `STRING` | 文本 |
| 必填 | `X_subdirectories` | `BOOLEAN` | 布尔值 |
| 必填 | `X_batch_sort` | `COMBO` | 下拉选项 |
| 必填 | `X_first_value` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `X_last_value` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `Y_batch_count` | `INT` | 0 ～ 50 |
| 必填 | `Y_first_value` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `Y_last_value` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `X` | `XY` | — |
| 输出 2 | `Y` | `XY` | — |

<a name="node-33"></a>

### XY Input: LoRA Stacks

工作流标识 `XY Input: LoRA Stacks`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  LoRA Stacks"]
    A["node_state · COMBO"] -->|必填| N
    B["lora_stack_1 · LORA_STACK<br/>lora_stack_2 · LORA_STACK<br/>lora_stack_3 · LORA_STACK<br/>lora_stack_4 · LORA_STACK<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `node_state` | `COMBO` | 下拉选项 |
| 可选 | `lora_stack_1` | `LORA_STACK` | — |
| 可选 | `lora_stack_2` | `LORA_STACK` | — |
| 可选 | `lora_stack_3` | `LORA_STACK` | — |
| 可选 | `lora_stack_4` | `LORA_STACK` | — |
| 可选 | `lora_stack_5` | `LORA_STACK` | — |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-34"></a>

### XY Input: Manual XY Entry

工作流标识 `XY Input: Manual XY Entry`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Manual XY Entry"]
    A["plot_type · COMBO<br/>plot_value · STRING"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `plot_type` | `COMBO` | 下拉选项 |
| 必填 | `plot_value` | `STRING` | 文本 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-35"></a>

### XY Input: Prompt S/R

工作流标识 `XY Input: Prompt S/R`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Prompt S/R"]
    A["target_prompt · COMBO<br/>search_txt · STRING<br/>replace_count · INT<br/>replace_1 · STRING<br/>另有 48 项"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_prompt` | `COMBO` | 下拉选项 |
| 必填 | `search_txt` | `STRING` | 文本 |
| 必填 | `replace_count` | `INT` | 0 ～ 49 |
| 必填 | `replace_1` | `STRING` | 文本 |
| 必填 | `replace_2` | `STRING` | 文本 |
| 必填 | `replace_3` | `STRING` | 文本 |
| 必填 | `replace_4` | `STRING` | 文本 |
| 必填 | `replace_5` | `STRING` | 文本 |
| 必填 | `replace_6` | `STRING` | 文本 |
| 必填 | `replace_7` | `STRING` | 文本 |
| 必填 | `replace_8` | `STRING` | 文本 |
| 必填 | `replace_9` | `STRING` | 文本 |
| 必填 | `replace_10` | `STRING` | 文本 |
| 必填 | `replace_11` | `STRING` | 文本 |
| 必填 | `replace_12` | `STRING` | 文本 |
| 必填 | `replace_13` | `STRING` | 文本 |
| 必填 | `replace_14` | `STRING` | 文本 |
| 必填 | `replace_15` | `STRING` | 文本 |
| 必填 | `replace_16` | `STRING` | 文本 |
| 必填 | `replace_17` | `STRING` | 文本 |
| 必填 | `replace_18` | `STRING` | 文本 |
| 必填 | `replace_19` | `STRING` | 文本 |
| 必填 | `replace_20` | `STRING` | 文本 |
| 必填 | `replace_21` | `STRING` | 文本 |
| 必填 | `replace_22` | `STRING` | 文本 |
| 必填 | `replace_23` | `STRING` | 文本 |
| 必填 | `replace_24` | `STRING` | 文本 |
| 必填 | `replace_25` | `STRING` | 文本 |
| 必填 | `replace_26` | `STRING` | 文本 |
| 必填 | `replace_27` | `STRING` | 文本 |
| 必填 | `replace_28` | `STRING` | 文本 |
| 必填 | `replace_29` | `STRING` | 文本 |
| 必填 | `replace_30` | `STRING` | 文本 |
| 必填 | `replace_31` | `STRING` | 文本 |
| 必填 | `replace_32` | `STRING` | 文本 |
| 必填 | `replace_33` | `STRING` | 文本 |
| 必填 | `replace_34` | `STRING` | 文本 |
| 必填 | `replace_35` | `STRING` | 文本 |
| 必填 | `replace_36` | `STRING` | 文本 |
| 必填 | `replace_37` | `STRING` | 文本 |
| 必填 | `replace_38` | `STRING` | 文本 |
| 必填 | `replace_39` | `STRING` | 文本 |
| 必填 | `replace_40` | `STRING` | 文本 |
| 必填 | `replace_41` | `STRING` | 文本 |
| 必填 | `replace_42` | `STRING` | 文本 |
| 必填 | `replace_43` | `STRING` | 文本 |
| 必填 | `replace_44` | `STRING` | 文本 |
| 必填 | `replace_45` | `STRING` | 文本 |
| 必填 | `replace_46` | `STRING` | 文本 |
| 必填 | `replace_47` | `STRING` | 文本 |
| 必填 | `replace_48` | `STRING` | 文本 |
| 必填 | `replace_49` | `STRING` | 文本 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-36"></a>

### XY Input: Refiner On/Off

工作流标识 `XY Input: Refiner On/Off`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Refiner On/Off"]
    A["refine_at_percent · FLOAT"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `refine_at_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-37"></a>

### XY Input: Sampler/Scheduler

工作流标识 `XY Input: Sampler/Scheduler`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Sampler/Scheduler"]
    A["target_parameter · COMBO<br/>input_count · INT<br/>sampler_1 · COMBO<br/>scheduler_1 · COMBO<br/>另有 98 项"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_parameter` | `COMBO` | 下拉选项 |
| 必填 | `input_count` | `INT` | 0 ～ 50 |
| 必填 | `sampler_1` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_1` | `COMBO` | 下拉选项 |
| 必填 | `sampler_2` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_2` | `COMBO` | 下拉选项 |
| 必填 | `sampler_3` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_3` | `COMBO` | 下拉选项 |
| 必填 | `sampler_4` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_4` | `COMBO` | 下拉选项 |
| 必填 | `sampler_5` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_5` | `COMBO` | 下拉选项 |
| 必填 | `sampler_6` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_6` | `COMBO` | 下拉选项 |
| 必填 | `sampler_7` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_7` | `COMBO` | 下拉选项 |
| 必填 | `sampler_8` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_8` | `COMBO` | 下拉选项 |
| 必填 | `sampler_9` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_9` | `COMBO` | 下拉选项 |
| 必填 | `sampler_10` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_10` | `COMBO` | 下拉选项 |
| 必填 | `sampler_11` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_11` | `COMBO` | 下拉选项 |
| 必填 | `sampler_12` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_12` | `COMBO` | 下拉选项 |
| 必填 | `sampler_13` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_13` | `COMBO` | 下拉选项 |
| 必填 | `sampler_14` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_14` | `COMBO` | 下拉选项 |
| 必填 | `sampler_15` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_15` | `COMBO` | 下拉选项 |
| 必填 | `sampler_16` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_16` | `COMBO` | 下拉选项 |
| 必填 | `sampler_17` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_17` | `COMBO` | 下拉选项 |
| 必填 | `sampler_18` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_18` | `COMBO` | 下拉选项 |
| 必填 | `sampler_19` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_19` | `COMBO` | 下拉选项 |
| 必填 | `sampler_20` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_20` | `COMBO` | 下拉选项 |
| 必填 | `sampler_21` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_21` | `COMBO` | 下拉选项 |
| 必填 | `sampler_22` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_22` | `COMBO` | 下拉选项 |
| 必填 | `sampler_23` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_23` | `COMBO` | 下拉选项 |
| 必填 | `sampler_24` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_24` | `COMBO` | 下拉选项 |
| 必填 | `sampler_25` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_25` | `COMBO` | 下拉选项 |
| 必填 | `sampler_26` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_26` | `COMBO` | 下拉选项 |
| 必填 | `sampler_27` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_27` | `COMBO` | 下拉选项 |
| 必填 | `sampler_28` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_28` | `COMBO` | 下拉选项 |
| 必填 | `sampler_29` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_29` | `COMBO` | 下拉选项 |
| 必填 | `sampler_30` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_30` | `COMBO` | 下拉选项 |
| 必填 | `sampler_31` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_31` | `COMBO` | 下拉选项 |
| 必填 | `sampler_32` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_32` | `COMBO` | 下拉选项 |
| 必填 | `sampler_33` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_33` | `COMBO` | 下拉选项 |
| 必填 | `sampler_34` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_34` | `COMBO` | 下拉选项 |
| 必填 | `sampler_35` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_35` | `COMBO` | 下拉选项 |
| 必填 | `sampler_36` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_36` | `COMBO` | 下拉选项 |
| 必填 | `sampler_37` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_37` | `COMBO` | 下拉选项 |
| 必填 | `sampler_38` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_38` | `COMBO` | 下拉选项 |
| 必填 | `sampler_39` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_39` | `COMBO` | 下拉选项 |
| 必填 | `sampler_40` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_40` | `COMBO` | 下拉选项 |
| 必填 | `sampler_41` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_41` | `COMBO` | 下拉选项 |
| 必填 | `sampler_42` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_42` | `COMBO` | 下拉选项 |
| 必填 | `sampler_43` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_43` | `COMBO` | 下拉选项 |
| 必填 | `sampler_44` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_44` | `COMBO` | 下拉选项 |
| 必填 | `sampler_45` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_45` | `COMBO` | 下拉选项 |
| 必填 | `sampler_46` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_46` | `COMBO` | 下拉选项 |
| 必填 | `sampler_47` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_47` | `COMBO` | 下拉选项 |
| 必填 | `sampler_48` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_48` | `COMBO` | 下拉选项 |
| 必填 | `sampler_49` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_49` | `COMBO` | 下拉选项 |
| 必填 | `sampler_50` | `COMBO` | 下拉选项 |
| 必填 | `scheduler_50` | `COMBO` | 下拉选项 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-38"></a>

### XY Input: Seeds++ Batch

工作流标识 `XY Input: Seeds++ Batch`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Seeds++ Batch"]
    A["batch_count · INT"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `batch_count` | `INT` | 0 ～ 50 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-39"></a>

### XY Input: Steps

工作流标识 `XY Input: Steps`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Steps"]
    A["target_parameter · COMBO<br/>batch_count · INT<br/>first_step · INT<br/>last_step · INT<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_parameter` | `COMBO` | 下拉选项 |
| 必填 | `batch_count` | `INT` | 0 ～ 50 |
| 必填 | `first_step` | `INT` | 1 ～ 10000 |
| 必填 | `last_step` | `INT` | 1 ～ 10000 |
| 必填 | `first_start_step` | `INT` | 0 ～ 10000 |
| 必填 | `last_start_step` | `INT` | 0 ～ 10000 |
| 必填 | `first_end_step` | `INT` | 0 ～ 10000 |
| 必填 | `last_end_step` | `INT` | 0 ～ 10000 |
| 必填 | `first_refine_step` | `INT` | 0 ～ 10000 |
| 必填 | `last_refine_step` | `INT` | 0 ～ 10000 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-40"></a>

### XY Input: VAE

工作流标识 `XY Input: VAE`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  VAE"]
    A["input_mode · COMBO<br/>batch_path · STRING<br/>subdirectories · BOOLEAN<br/>batch_sort · COMBO<br/>另有 52 项"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `batch_path` | `STRING` | 文本 |
| 必填 | `subdirectories` | `BOOLEAN` | 布尔值 |
| 必填 | `batch_sort` | `COMBO` | 下拉选项 |
| 必填 | `batch_max` | `INT` | -1 ～ 50 |
| 必填 | `vae_count` | `INT` | 0 ～ 50 |
| 必填 | `vae_name_1` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_2` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_3` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_4` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_5` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_6` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_7` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_8` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_9` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_10` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_11` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_12` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_13` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_14` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_15` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_16` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_17` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_18` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_19` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_20` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_21` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_22` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_23` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_24` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_25` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_26` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_27` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_28` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_29` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_30` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_31` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_32` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_33` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_34` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_35` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_36` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_37` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_38` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_39` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_40` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_41` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_42` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_43` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_44` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_45` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_46` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_47` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_48` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_49` | `COMBO` | 下拉选项 |
| 必填 | `vae_name_50` | `COMBO` | 下拉选项 |
| 输出 1 | `X or Y` | `XY` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)
