# efficiency-nodes-comfyui · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Join XY Inputs of Same Type](#node-21) | `Join XY Inputs of Same Type` | 2 / 0 | `XY` |
| [Manual XY Entry Info](#node-22) | `Manual XY Entry Info` | 1 / 0 | 无输出端口 |
| [XY Input: Add/Return Noise](#node-23) | `XY Input: Add/Return Noise` | 1 / 0 | `XY` |
| [XY Input: Aesthetic Score](#node-24) | `XY Input: Aesthetic Score` | 4 / 0 | `XY` |
| [XY Input: CFG Scale](#node-25) | `XY Input: CFG Scale` | 3 / 0 | `XY` |
| [XY Input: Checkpoint](#node-26) | `XY Input: Checkpoint` | 157 / 0 | `XY` |
| [XY Input: Clip Skip](#node-27) | `XY Input: Clip Skip` | 4 / 0 | `XY` |
| [XY Input: Control Net](#node-28) | `XY Input: Control Net` | 13 / 1 | `XY` |
| [XY Input: Control Net Plot](#node-29) | `XY Input: Control Net Plot` | 12 / 1 | `XY` |
| [XY Input: Denoise](#node-30) | `XY Input: Denoise` | 3 / 0 | `XY` |

<a name="node-21"></a>

### Join XY Inputs of Same Type

工作流标识 `Join XY Inputs of Same Type`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["Join XY Inputs of Same Type"]
    A["XY_1 · XY<br/>XY_2 · XY"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `XY_1` | `XY` | — |
| 必填 | `XY_2` | `XY` | — |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-22"></a>

### Manual XY Entry Info

工作流标识 `Manual XY Entry Info`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["Manual XY Entry Info"]
    A["notes · STRING"] -->|必填| N
    N --> Z["无数据输出端口"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `notes` | `STRING` | 文本 |

<a name="node-23"></a>

### XY Input: Add/Return Noise

工作流标识 `XY Input: Add/Return Noise`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Add/Return Noise"]
    A["XY_type · COMBO"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `XY_type` | `COMBO` | 下拉选项 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-24"></a>

### XY Input: Aesthetic Score

工作流标识 `XY Input: Aesthetic Score`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Aesthetic Score"]
    A["target_ascore · COMBO<br/>batch_count · INT<br/>first_ascore · FLOAT<br/>last_ascore · FLOAT"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_ascore` | `COMBO` | 下拉选项 |
| 必填 | `batch_count` | `INT` | 0 ～ 50 |
| 必填 | `first_ascore` | `FLOAT` | 0.0 ～ 1000.0 |
| 必填 | `last_ascore` | `FLOAT` | 0.0 ～ 1000.0 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-25"></a>

### XY Input: CFG Scale

工作流标识 `XY Input: CFG Scale`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  CFG Scale"]
    A["batch_count · INT<br/>first_cfg · FLOAT<br/>last_cfg · FLOAT"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `batch_count` | `INT` | 0 ～ 50 |
| 必填 | `first_cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `last_cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-26"></a>

### XY Input: Checkpoint

工作流标识 `XY Input: Checkpoint`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Checkpoint"]
    A["target_ckpt · COMBO<br/>input_mode · COMBO<br/>batch_path · STRING<br/>subdirectories · BOOLEAN<br/>另有 153 项"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_ckpt` | `COMBO` | 下拉选项 |
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `batch_path` | `STRING` | 文本 |
| 必填 | `subdirectories` | `BOOLEAN` | 布尔值 |
| 必填 | `batch_sort` | `COMBO` | 下拉选项 |
| 必填 | `batch_max` | `INT` | -1 ～ 50 |
| 必填 | `ckpt_count` | `INT` | 0 ～ 50 |
| 必填 | `ckpt_name_1` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_1` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_1` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_2` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_2` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_2` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_3` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_3` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_3` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_4` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_4` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_4` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_5` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_5` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_5` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_6` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_6` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_6` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_7` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_7` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_7` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_8` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_8` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_8` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_9` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_9` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_9` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_10` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_10` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_10` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_11` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_11` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_11` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_12` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_12` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_12` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_13` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_13` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_13` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_14` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_14` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_14` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_15` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_15` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_15` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_16` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_16` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_16` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_17` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_17` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_17` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_18` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_18` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_18` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_19` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_19` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_19` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_20` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_20` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_20` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_21` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_21` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_21` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_22` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_22` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_22` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_23` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_23` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_23` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_24` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_24` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_24` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_25` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_25` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_25` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_26` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_26` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_26` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_27` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_27` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_27` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_28` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_28` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_28` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_29` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_29` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_29` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_30` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_30` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_30` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_31` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_31` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_31` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_32` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_32` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_32` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_33` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_33` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_33` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_34` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_34` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_34` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_35` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_35` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_35` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_36` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_36` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_36` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_37` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_37` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_37` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_38` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_38` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_38` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_39` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_39` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_39` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_40` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_40` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_40` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_41` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_41` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_41` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_42` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_42` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_42` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_43` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_43` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_43` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_44` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_44` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_44` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_45` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_45` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_45` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_46` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_46` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_46` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_47` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_47` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_47` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_48` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_48` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_48` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_49` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_49` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_49` | `COMBO` | 下拉选项 |
| 必填 | `ckpt_name_50` | `COMBO` | 下拉选项 |
| 必填 | `clip_skip_50` | `INT` | -24 ～ -1 |
| 必填 | `vae_name_50` | `COMBO` | 下拉选项 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-27"></a>

### XY Input: Clip Skip

工作流标识 `XY Input: Clip Skip`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Clip Skip"]
    A["target_ckpt · COMBO<br/>batch_count · INT<br/>first_clip_skip · INT<br/>last_clip_skip · INT"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `target_ckpt` | `COMBO` | 下拉选项 |
| 必填 | `batch_count` | `INT` | 0 ～ 50 |
| 必填 | `first_clip_skip` | `INT` | -24 ～ -1 |
| 必填 | `last_clip_skip` | `INT` | -24 ～ -1 |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-28"></a>

### XY Input: Control Net

工作流标识 `XY Input: Control Net`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Control Net"]
    A["control_net · CONTROL_NET<br/>image · IMAGE<br/>target_parameter · COMBO<br/>batch_count · INT<br/>另有 9 项"] -->|必填| N
    B["cnet_stack · CONTROL_NET_STACK"] -->|可选| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net` | `CONTROL_NET` | 控制网络 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_parameter` | `COMBO` | 下拉选项 |
| 必填 | `batch_count` | `INT` | 0 ～ 50 |
| 必填 | `first_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `last_strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `first_start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `last_start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `first_end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `last_end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `X or Y` | `XY` | — |

<a name="node-29"></a>

### XY Input: Control Net Plot

工作流标识 `XY Input: Control Net Plot`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Control Net Plot"]
    A["control_net · CONTROL_NET<br/>image · IMAGE<br/>plot_type · COMBO<br/>strength · FLOAT<br/>另有 8 项"] -->|必填| N
    B["cnet_stack · CONTROL_NET_STACK"] -->|可选| N
    N -->|输出| Z["X · XY<br/>Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net` | `CONTROL_NET` | 控制网络 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `plot_type` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `X_batch_count` | `INT` | 0 ～ 50 |
| 必填 | `X_first_value` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `X_last_value` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `Y_batch_count` | `INT` | 0 ～ 50 |
| 必填 | `Y_first_value` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `Y_last_value` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `cnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `X` | `XY` | — |
| 输出 2 | `Y` | `XY` | — |

<a name="node-30"></a>

### XY Input: Denoise

工作流标识 `XY Input: Denoise`　·　菜单 `Efficiency Nodes/XY Inputs`

```mermaid
flowchart LR
    N["XY Input  Denoise"]
    A["batch_count · INT<br/>first_denoise · FLOAT<br/>last_denoise · FLOAT"] -->|必填| N
    N -->|输出| Z["X or Y · XY"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `batch_count` | `INT` | 0 ～ 50 |
| 必填 | `first_denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `last_denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `X or Y` | `XY` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
