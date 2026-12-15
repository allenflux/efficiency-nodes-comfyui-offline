# Efficiency Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Join XY Inputs of Same Type](#node-21) | `Join XY Inputs of Same Type` | 2 / 0 | `XY` |
| [Manual XY Entry Info](#node-22) | `Manual XY Entry Info` | 1 / 0 | No outputs |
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

Workflow ID `Join XY Inputs of Same Type` · Menu `Efficiency Nodes/XY Inputs`

![Join XY Inputs of Same Type · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `XY_1` | `XY` | — |
| Required | `XY_2` | `XY` | — |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-22"></a>

### Manual XY Entry Info

Workflow ID `Manual XY Entry Info` · Menu `Efficiency Nodes/XY Inputs`

![Manual XY Entry Info · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `notes` | `STRING` | Text |

<a name="node-23"></a>

### XY Input: Add/Return Noise

Workflow ID `XY Input: Add/Return Noise` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Add/Return Noise · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `XY_type` | `COMBO` | Dropdown |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-24"></a>

### XY Input: Aesthetic Score

Workflow ID `XY Input: Aesthetic Score` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Aesthetic Score · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_ascore` | `COMBO` | Dropdown |
| Required | `batch_count` | `INT` | 0 to 50 |
| Required | `first_ascore` | `FLOAT` | 0.0 to 1000.0 |
| Required | `last_ascore` | `FLOAT` | 0.0 to 1000.0 |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-25"></a>

### XY Input: CFG Scale

Workflow ID `XY Input: CFG Scale` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: CFG Scale · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `batch_count` | `INT` | 0 to 50 |
| Required | `first_cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `last_cfg` | `FLOAT` | 0.0 to 100.0 |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-26"></a>

### XY Input: Checkpoint

Workflow ID `XY Input: Checkpoint` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Checkpoint · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_ckpt` | `COMBO` | Dropdown |
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `batch_path` | `STRING` | Text |
| Required | `subdirectories` | `BOOLEAN` | Boolean |
| Required | `batch_sort` | `COMBO` | Dropdown |
| Required | `batch_max` | `INT` | -1 to 50 |
| Required | `ckpt_count` | `INT` | 0 to 50 |
| Required | `ckpt_name_1` | `COMBO` | Dropdown |
| Required | `clip_skip_1` | `INT` | -24 to -1 |
| Required | `vae_name_1` | `COMBO` | Dropdown |
| Required | `ckpt_name_2` | `COMBO` | Dropdown |
| Required | `clip_skip_2` | `INT` | -24 to -1 |
| Required | `vae_name_2` | `COMBO` | Dropdown |
| Required | `ckpt_name_3` | `COMBO` | Dropdown |
| Required | `clip_skip_3` | `INT` | -24 to -1 |
| Required | `vae_name_3` | `COMBO` | Dropdown |
| Required | `ckpt_name_4` | `COMBO` | Dropdown |
| Required | `clip_skip_4` | `INT` | -24 to -1 |
| Required | `vae_name_4` | `COMBO` | Dropdown |
| Required | `ckpt_name_5` | `COMBO` | Dropdown |
| Required | `clip_skip_5` | `INT` | -24 to -1 |
| Required | `vae_name_5` | `COMBO` | Dropdown |
| Required | `ckpt_name_6` | `COMBO` | Dropdown |
| Required | `clip_skip_6` | `INT` | -24 to -1 |
| Required | `vae_name_6` | `COMBO` | Dropdown |
| Required | `ckpt_name_7` | `COMBO` | Dropdown |
| Required | `clip_skip_7` | `INT` | -24 to -1 |
| Required | `vae_name_7` | `COMBO` | Dropdown |
| Required | `ckpt_name_8` | `COMBO` | Dropdown |
| Required | `clip_skip_8` | `INT` | -24 to -1 |
| Required | `vae_name_8` | `COMBO` | Dropdown |
| Required | `ckpt_name_9` | `COMBO` | Dropdown |
| Required | `clip_skip_9` | `INT` | -24 to -1 |
| Required | `vae_name_9` | `COMBO` | Dropdown |
| Required | `ckpt_name_10` | `COMBO` | Dropdown |
| Required | `clip_skip_10` | `INT` | -24 to -1 |
| Required | `vae_name_10` | `COMBO` | Dropdown |
| Required | `ckpt_name_11` | `COMBO` | Dropdown |
| Required | `clip_skip_11` | `INT` | -24 to -1 |
| Required | `vae_name_11` | `COMBO` | Dropdown |
| Required | `ckpt_name_12` | `COMBO` | Dropdown |
| Required | `clip_skip_12` | `INT` | -24 to -1 |
| Required | `vae_name_12` | `COMBO` | Dropdown |
| Required | `ckpt_name_13` | `COMBO` | Dropdown |
| Required | `clip_skip_13` | `INT` | -24 to -1 |
| Required | `vae_name_13` | `COMBO` | Dropdown |
| Required | `ckpt_name_14` | `COMBO` | Dropdown |
| Required | `clip_skip_14` | `INT` | -24 to -1 |
| Required | `vae_name_14` | `COMBO` | Dropdown |
| Required | `ckpt_name_15` | `COMBO` | Dropdown |
| Required | `clip_skip_15` | `INT` | -24 to -1 |
| Required | `vae_name_15` | `COMBO` | Dropdown |
| Required | `ckpt_name_16` | `COMBO` | Dropdown |
| Required | `clip_skip_16` | `INT` | -24 to -1 |
| Required | `vae_name_16` | `COMBO` | Dropdown |
| Required | `ckpt_name_17` | `COMBO` | Dropdown |
| Required | `clip_skip_17` | `INT` | -24 to -1 |
| Required | `vae_name_17` | `COMBO` | Dropdown |
| Required | `ckpt_name_18` | `COMBO` | Dropdown |
| Required | `clip_skip_18` | `INT` | -24 to -1 |
| Required | `vae_name_18` | `COMBO` | Dropdown |
| Required | `ckpt_name_19` | `COMBO` | Dropdown |
| Required | `clip_skip_19` | `INT` | -24 to -1 |
| Required | `vae_name_19` | `COMBO` | Dropdown |
| Required | `ckpt_name_20` | `COMBO` | Dropdown |
| Required | `clip_skip_20` | `INT` | -24 to -1 |
| Required | `vae_name_20` | `COMBO` | Dropdown |
| Required | `ckpt_name_21` | `COMBO` | Dropdown |
| Required | `clip_skip_21` | `INT` | -24 to -1 |
| Required | `vae_name_21` | `COMBO` | Dropdown |
| Required | `ckpt_name_22` | `COMBO` | Dropdown |
| Required | `clip_skip_22` | `INT` | -24 to -1 |
| Required | `vae_name_22` | `COMBO` | Dropdown |
| Required | `ckpt_name_23` | `COMBO` | Dropdown |
| Required | `clip_skip_23` | `INT` | -24 to -1 |
| Required | `vae_name_23` | `COMBO` | Dropdown |
| Required | `ckpt_name_24` | `COMBO` | Dropdown |
| Required | `clip_skip_24` | `INT` | -24 to -1 |
| Required | `vae_name_24` | `COMBO` | Dropdown |
| Required | `ckpt_name_25` | `COMBO` | Dropdown |
| Required | `clip_skip_25` | `INT` | -24 to -1 |
| Required | `vae_name_25` | `COMBO` | Dropdown |
| Required | `ckpt_name_26` | `COMBO` | Dropdown |
| Required | `clip_skip_26` | `INT` | -24 to -1 |
| Required | `vae_name_26` | `COMBO` | Dropdown |
| Required | `ckpt_name_27` | `COMBO` | Dropdown |
| Required | `clip_skip_27` | `INT` | -24 to -1 |
| Required | `vae_name_27` | `COMBO` | Dropdown |
| Required | `ckpt_name_28` | `COMBO` | Dropdown |
| Required | `clip_skip_28` | `INT` | -24 to -1 |
| Required | `vae_name_28` | `COMBO` | Dropdown |
| Required | `ckpt_name_29` | `COMBO` | Dropdown |
| Required | `clip_skip_29` | `INT` | -24 to -1 |
| Required | `vae_name_29` | `COMBO` | Dropdown |
| Required | `ckpt_name_30` | `COMBO` | Dropdown |
| Required | `clip_skip_30` | `INT` | -24 to -1 |
| Required | `vae_name_30` | `COMBO` | Dropdown |
| Required | `ckpt_name_31` | `COMBO` | Dropdown |
| Required | `clip_skip_31` | `INT` | -24 to -1 |
| Required | `vae_name_31` | `COMBO` | Dropdown |
| Required | `ckpt_name_32` | `COMBO` | Dropdown |
| Required | `clip_skip_32` | `INT` | -24 to -1 |
| Required | `vae_name_32` | `COMBO` | Dropdown |
| Required | `ckpt_name_33` | `COMBO` | Dropdown |
| Required | `clip_skip_33` | `INT` | -24 to -1 |
| Required | `vae_name_33` | `COMBO` | Dropdown |
| Required | `ckpt_name_34` | `COMBO` | Dropdown |
| Required | `clip_skip_34` | `INT` | -24 to -1 |
| Required | `vae_name_34` | `COMBO` | Dropdown |
| Required | `ckpt_name_35` | `COMBO` | Dropdown |
| Required | `clip_skip_35` | `INT` | -24 to -1 |
| Required | `vae_name_35` | `COMBO` | Dropdown |
| Required | `ckpt_name_36` | `COMBO` | Dropdown |
| Required | `clip_skip_36` | `INT` | -24 to -1 |
| Required | `vae_name_36` | `COMBO` | Dropdown |
| Required | `ckpt_name_37` | `COMBO` | Dropdown |
| Required | `clip_skip_37` | `INT` | -24 to -1 |
| Required | `vae_name_37` | `COMBO` | Dropdown |
| Required | `ckpt_name_38` | `COMBO` | Dropdown |
| Required | `clip_skip_38` | `INT` | -24 to -1 |
| Required | `vae_name_38` | `COMBO` | Dropdown |
| Required | `ckpt_name_39` | `COMBO` | Dropdown |
| Required | `clip_skip_39` | `INT` | -24 to -1 |
| Required | `vae_name_39` | `COMBO` | Dropdown |
| Required | `ckpt_name_40` | `COMBO` | Dropdown |
| Required | `clip_skip_40` | `INT` | -24 to -1 |
| Required | `vae_name_40` | `COMBO` | Dropdown |
| Required | `ckpt_name_41` | `COMBO` | Dropdown |
| Required | `clip_skip_41` | `INT` | -24 to -1 |
| Required | `vae_name_41` | `COMBO` | Dropdown |
| Required | `ckpt_name_42` | `COMBO` | Dropdown |
| Required | `clip_skip_42` | `INT` | -24 to -1 |
| Required | `vae_name_42` | `COMBO` | Dropdown |
| Required | `ckpt_name_43` | `COMBO` | Dropdown |
| Required | `clip_skip_43` | `INT` | -24 to -1 |
| Required | `vae_name_43` | `COMBO` | Dropdown |
| Required | `ckpt_name_44` | `COMBO` | Dropdown |
| Required | `clip_skip_44` | `INT` | -24 to -1 |
| Required | `vae_name_44` | `COMBO` | Dropdown |
| Required | `ckpt_name_45` | `COMBO` | Dropdown |
| Required | `clip_skip_45` | `INT` | -24 to -1 |
| Required | `vae_name_45` | `COMBO` | Dropdown |
| Required | `ckpt_name_46` | `COMBO` | Dropdown |
| Required | `clip_skip_46` | `INT` | -24 to -1 |
| Required | `vae_name_46` | `COMBO` | Dropdown |
| Required | `ckpt_name_47` | `COMBO` | Dropdown |
| Required | `clip_skip_47` | `INT` | -24 to -1 |
| Required | `vae_name_47` | `COMBO` | Dropdown |
| Required | `ckpt_name_48` | `COMBO` | Dropdown |
| Required | `clip_skip_48` | `INT` | -24 to -1 |
| Required | `vae_name_48` | `COMBO` | Dropdown |
| Required | `ckpt_name_49` | `COMBO` | Dropdown |
| Required | `clip_skip_49` | `INT` | -24 to -1 |
| Required | `vae_name_49` | `COMBO` | Dropdown |
| Required | `ckpt_name_50` | `COMBO` | Dropdown |
| Required | `clip_skip_50` | `INT` | -24 to -1 |
| Required | `vae_name_50` | `COMBO` | Dropdown |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-27"></a>

### XY Input: Clip Skip

Workflow ID `XY Input: Clip Skip` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Clip Skip · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_ckpt` | `COMBO` | Dropdown |
| Required | `batch_count` | `INT` | 0 to 50 |
| Required | `first_clip_skip` | `INT` | -24 to -1 |
| Required | `last_clip_skip` | `INT` | -24 to -1 |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-28"></a>

### XY Input: Control Net

Workflow ID `XY Input: Control Net` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Control Net · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net` | `CONTROL_NET` | ControlNet |
| Required | `image` | `IMAGE` | Image batch |
| Required | `target_parameter` | `COMBO` | Dropdown |
| Required | `batch_count` | `INT` | 0 to 50 |
| Required | `first_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `last_strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `first_start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `last_start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `first_end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `last_end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-29"></a>

### XY Input: Control Net Plot

Workflow ID `XY Input: Control Net Plot` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Control Net Plot · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net` | `CONTROL_NET` | ControlNet |
| Required | `image` | `IMAGE` | Image batch |
| Required | `plot_type` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `X_batch_count` | `INT` | 0 to 50 |
| Required | `X_first_value` | `FLOAT` | 0.0 to 10.0 |
| Required | `X_last_value` | `FLOAT` | 0.0 to 10.0 |
| Required | `Y_batch_count` | `INT` | 0 to 50 |
| Required | `Y_first_value` | `FLOAT` | 0.0 to 10.0 |
| Required | `Y_last_value` | `FLOAT` | 0.0 to 10.0 |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `X` | `XY` | — |
| Output 2 | `Y` | `XY` | — |

<a name="node-30"></a>

### XY Input: Denoise

Workflow ID `XY Input: Denoise` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Denoise · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `batch_count` | `INT` | 0 to 50 |
| Required | `first_denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `last_denoise` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `X or Y` | `XY` | — |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
