# Efficiency Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `XY Input: LoRA` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: LoRA · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `batch_path` | `STRING` | Text |
| Required | `subdirectories` | `BOOLEAN` | Boolean |
| Required | `batch_sort` | `COMBO` | Dropdown |
| Required | `batch_max` | `INT` | -1 to 50 |
| Required | `lora_count` | `INT` | 0 to 50 |
| Required | `model_strength` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_strength` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_1` | `COMBO` | Dropdown |
| Required | `model_str_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_2` | `COMBO` | Dropdown |
| Required | `model_str_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_3` | `COMBO` | Dropdown |
| Required | `model_str_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_4` | `COMBO` | Dropdown |
| Required | `model_str_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_5` | `COMBO` | Dropdown |
| Required | `model_str_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_6` | `COMBO` | Dropdown |
| Required | `model_str_6` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_6` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_7` | `COMBO` | Dropdown |
| Required | `model_str_7` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_7` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_8` | `COMBO` | Dropdown |
| Required | `model_str_8` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_8` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_9` | `COMBO` | Dropdown |
| Required | `model_str_9` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_9` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_10` | `COMBO` | Dropdown |
| Required | `model_str_10` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_10` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_11` | `COMBO` | Dropdown |
| Required | `model_str_11` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_11` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_12` | `COMBO` | Dropdown |
| Required | `model_str_12` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_12` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_13` | `COMBO` | Dropdown |
| Required | `model_str_13` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_13` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_14` | `COMBO` | Dropdown |
| Required | `model_str_14` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_14` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_15` | `COMBO` | Dropdown |
| Required | `model_str_15` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_15` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_16` | `COMBO` | Dropdown |
| Required | `model_str_16` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_16` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_17` | `COMBO` | Dropdown |
| Required | `model_str_17` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_17` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_18` | `COMBO` | Dropdown |
| Required | `model_str_18` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_18` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_19` | `COMBO` | Dropdown |
| Required | `model_str_19` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_19` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_20` | `COMBO` | Dropdown |
| Required | `model_str_20` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_20` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_21` | `COMBO` | Dropdown |
| Required | `model_str_21` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_21` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_22` | `COMBO` | Dropdown |
| Required | `model_str_22` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_22` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_23` | `COMBO` | Dropdown |
| Required | `model_str_23` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_23` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_24` | `COMBO` | Dropdown |
| Required | `model_str_24` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_24` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_25` | `COMBO` | Dropdown |
| Required | `model_str_25` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_25` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_26` | `COMBO` | Dropdown |
| Required | `model_str_26` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_26` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_27` | `COMBO` | Dropdown |
| Required | `model_str_27` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_27` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_28` | `COMBO` | Dropdown |
| Required | `model_str_28` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_28` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_29` | `COMBO` | Dropdown |
| Required | `model_str_29` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_29` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_30` | `COMBO` | Dropdown |
| Required | `model_str_30` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_30` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_31` | `COMBO` | Dropdown |
| Required | `model_str_31` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_31` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_32` | `COMBO` | Dropdown |
| Required | `model_str_32` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_32` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_33` | `COMBO` | Dropdown |
| Required | `model_str_33` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_33` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_34` | `COMBO` | Dropdown |
| Required | `model_str_34` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_34` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_35` | `COMBO` | Dropdown |
| Required | `model_str_35` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_35` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_36` | `COMBO` | Dropdown |
| Required | `model_str_36` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_36` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_37` | `COMBO` | Dropdown |
| Required | `model_str_37` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_37` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_38` | `COMBO` | Dropdown |
| Required | `model_str_38` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_38` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_39` | `COMBO` | Dropdown |
| Required | `model_str_39` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_39` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_40` | `COMBO` | Dropdown |
| Required | `model_str_40` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_40` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_41` | `COMBO` | Dropdown |
| Required | `model_str_41` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_41` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_42` | `COMBO` | Dropdown |
| Required | `model_str_42` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_42` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_43` | `COMBO` | Dropdown |
| Required | `model_str_43` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_43` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_44` | `COMBO` | Dropdown |
| Required | `model_str_44` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_44` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_45` | `COMBO` | Dropdown |
| Required | `model_str_45` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_45` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_46` | `COMBO` | Dropdown |
| Required | `model_str_46` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_46` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_47` | `COMBO` | Dropdown |
| Required | `model_str_47` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_47` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_48` | `COMBO` | Dropdown |
| Required | `model_str_48` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_48` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_49` | `COMBO` | Dropdown |
| Required | `model_str_49` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_49` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_50` | `COMBO` | Dropdown |
| Required | `model_str_50` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_50` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-32"></a>

### XY Input: LoRA Plot

Workflow ID `XY Input: LoRA Plot` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: LoRA Plot · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `model_strength` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_strength` | `FLOAT` | -10.0 to 10.0 |
| Required | `X_batch_count` | `INT` | 0 to 50 |
| Required | `X_batch_path` | `STRING` | Text |
| Required | `X_subdirectories` | `BOOLEAN` | Boolean |
| Required | `X_batch_sort` | `COMBO` | Dropdown |
| Required | `X_first_value` | `FLOAT` | -10.0 to 10.0 |
| Required | `X_last_value` | `FLOAT` | -10.0 to 10.0 |
| Required | `Y_batch_count` | `INT` | 0 to 50 |
| Required | `Y_first_value` | `FLOAT` | -10.0 to 10.0 |
| Required | `Y_last_value` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `X` | `XY` | — |
| Output 2 | `Y` | `XY` | — |

<a name="node-33"></a>

### XY Input: LoRA Stacks

Workflow ID `XY Input: LoRA Stacks` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: LoRA Stacks · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `node_state` | `COMBO` | Dropdown |
| Optional | `lora_stack_1` | `LORA_STACK` | — |
| Optional | `lora_stack_2` | `LORA_STACK` | — |
| Optional | `lora_stack_3` | `LORA_STACK` | — |
| Optional | `lora_stack_4` | `LORA_STACK` | — |
| Optional | `lora_stack_5` | `LORA_STACK` | — |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-34"></a>

### XY Input: Manual XY Entry

Workflow ID `XY Input: Manual XY Entry` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Manual XY Entry · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `plot_type` | `COMBO` | Dropdown |
| Required | `plot_value` | `STRING` | Text |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-35"></a>

### XY Input: Prompt S/R

Workflow ID `XY Input: Prompt S/R` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Prompt S/R · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_prompt` | `COMBO` | Dropdown |
| Required | `search_txt` | `STRING` | Text |
| Required | `replace_count` | `INT` | 0 to 49 |
| Required | `replace_1` | `STRING` | Text |
| Required | `replace_2` | `STRING` | Text |
| Required | `replace_3` | `STRING` | Text |
| Required | `replace_4` | `STRING` | Text |
| Required | `replace_5` | `STRING` | Text |
| Required | `replace_6` | `STRING` | Text |
| Required | `replace_7` | `STRING` | Text |
| Required | `replace_8` | `STRING` | Text |
| Required | `replace_9` | `STRING` | Text |
| Required | `replace_10` | `STRING` | Text |
| Required | `replace_11` | `STRING` | Text |
| Required | `replace_12` | `STRING` | Text |
| Required | `replace_13` | `STRING` | Text |
| Required | `replace_14` | `STRING` | Text |
| Required | `replace_15` | `STRING` | Text |
| Required | `replace_16` | `STRING` | Text |
| Required | `replace_17` | `STRING` | Text |
| Required | `replace_18` | `STRING` | Text |
| Required | `replace_19` | `STRING` | Text |
| Required | `replace_20` | `STRING` | Text |
| Required | `replace_21` | `STRING` | Text |
| Required | `replace_22` | `STRING` | Text |
| Required | `replace_23` | `STRING` | Text |
| Required | `replace_24` | `STRING` | Text |
| Required | `replace_25` | `STRING` | Text |
| Required | `replace_26` | `STRING` | Text |
| Required | `replace_27` | `STRING` | Text |
| Required | `replace_28` | `STRING` | Text |
| Required | `replace_29` | `STRING` | Text |
| Required | `replace_30` | `STRING` | Text |
| Required | `replace_31` | `STRING` | Text |
| Required | `replace_32` | `STRING` | Text |
| Required | `replace_33` | `STRING` | Text |
| Required | `replace_34` | `STRING` | Text |
| Required | `replace_35` | `STRING` | Text |
| Required | `replace_36` | `STRING` | Text |
| Required | `replace_37` | `STRING` | Text |
| Required | `replace_38` | `STRING` | Text |
| Required | `replace_39` | `STRING` | Text |
| Required | `replace_40` | `STRING` | Text |
| Required | `replace_41` | `STRING` | Text |
| Required | `replace_42` | `STRING` | Text |
| Required | `replace_43` | `STRING` | Text |
| Required | `replace_44` | `STRING` | Text |
| Required | `replace_45` | `STRING` | Text |
| Required | `replace_46` | `STRING` | Text |
| Required | `replace_47` | `STRING` | Text |
| Required | `replace_48` | `STRING` | Text |
| Required | `replace_49` | `STRING` | Text |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-36"></a>

### XY Input: Refiner On/Off

Workflow ID `XY Input: Refiner On/Off` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Refiner On/Off · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `refine_at_percent` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-37"></a>

### XY Input: Sampler/Scheduler

Workflow ID `XY Input: Sampler/Scheduler` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Sampler/Scheduler · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_parameter` | `COMBO` | Dropdown |
| Required | `input_count` | `INT` | 0 to 50 |
| Required | `sampler_1` | `COMBO` | Dropdown |
| Required | `scheduler_1` | `COMBO` | Dropdown |
| Required | `sampler_2` | `COMBO` | Dropdown |
| Required | `scheduler_2` | `COMBO` | Dropdown |
| Required | `sampler_3` | `COMBO` | Dropdown |
| Required | `scheduler_3` | `COMBO` | Dropdown |
| Required | `sampler_4` | `COMBO` | Dropdown |
| Required | `scheduler_4` | `COMBO` | Dropdown |
| Required | `sampler_5` | `COMBO` | Dropdown |
| Required | `scheduler_5` | `COMBO` | Dropdown |
| Required | `sampler_6` | `COMBO` | Dropdown |
| Required | `scheduler_6` | `COMBO` | Dropdown |
| Required | `sampler_7` | `COMBO` | Dropdown |
| Required | `scheduler_7` | `COMBO` | Dropdown |
| Required | `sampler_8` | `COMBO` | Dropdown |
| Required | `scheduler_8` | `COMBO` | Dropdown |
| Required | `sampler_9` | `COMBO` | Dropdown |
| Required | `scheduler_9` | `COMBO` | Dropdown |
| Required | `sampler_10` | `COMBO` | Dropdown |
| Required | `scheduler_10` | `COMBO` | Dropdown |
| Required | `sampler_11` | `COMBO` | Dropdown |
| Required | `scheduler_11` | `COMBO` | Dropdown |
| Required | `sampler_12` | `COMBO` | Dropdown |
| Required | `scheduler_12` | `COMBO` | Dropdown |
| Required | `sampler_13` | `COMBO` | Dropdown |
| Required | `scheduler_13` | `COMBO` | Dropdown |
| Required | `sampler_14` | `COMBO` | Dropdown |
| Required | `scheduler_14` | `COMBO` | Dropdown |
| Required | `sampler_15` | `COMBO` | Dropdown |
| Required | `scheduler_15` | `COMBO` | Dropdown |
| Required | `sampler_16` | `COMBO` | Dropdown |
| Required | `scheduler_16` | `COMBO` | Dropdown |
| Required | `sampler_17` | `COMBO` | Dropdown |
| Required | `scheduler_17` | `COMBO` | Dropdown |
| Required | `sampler_18` | `COMBO` | Dropdown |
| Required | `scheduler_18` | `COMBO` | Dropdown |
| Required | `sampler_19` | `COMBO` | Dropdown |
| Required | `scheduler_19` | `COMBO` | Dropdown |
| Required | `sampler_20` | `COMBO` | Dropdown |
| Required | `scheduler_20` | `COMBO` | Dropdown |
| Required | `sampler_21` | `COMBO` | Dropdown |
| Required | `scheduler_21` | `COMBO` | Dropdown |
| Required | `sampler_22` | `COMBO` | Dropdown |
| Required | `scheduler_22` | `COMBO` | Dropdown |
| Required | `sampler_23` | `COMBO` | Dropdown |
| Required | `scheduler_23` | `COMBO` | Dropdown |
| Required | `sampler_24` | `COMBO` | Dropdown |
| Required | `scheduler_24` | `COMBO` | Dropdown |
| Required | `sampler_25` | `COMBO` | Dropdown |
| Required | `scheduler_25` | `COMBO` | Dropdown |
| Required | `sampler_26` | `COMBO` | Dropdown |
| Required | `scheduler_26` | `COMBO` | Dropdown |
| Required | `sampler_27` | `COMBO` | Dropdown |
| Required | `scheduler_27` | `COMBO` | Dropdown |
| Required | `sampler_28` | `COMBO` | Dropdown |
| Required | `scheduler_28` | `COMBO` | Dropdown |
| Required | `sampler_29` | `COMBO` | Dropdown |
| Required | `scheduler_29` | `COMBO` | Dropdown |
| Required | `sampler_30` | `COMBO` | Dropdown |
| Required | `scheduler_30` | `COMBO` | Dropdown |
| Required | `sampler_31` | `COMBO` | Dropdown |
| Required | `scheduler_31` | `COMBO` | Dropdown |
| Required | `sampler_32` | `COMBO` | Dropdown |
| Required | `scheduler_32` | `COMBO` | Dropdown |
| Required | `sampler_33` | `COMBO` | Dropdown |
| Required | `scheduler_33` | `COMBO` | Dropdown |
| Required | `sampler_34` | `COMBO` | Dropdown |
| Required | `scheduler_34` | `COMBO` | Dropdown |
| Required | `sampler_35` | `COMBO` | Dropdown |
| Required | `scheduler_35` | `COMBO` | Dropdown |
| Required | `sampler_36` | `COMBO` | Dropdown |
| Required | `scheduler_36` | `COMBO` | Dropdown |
| Required | `sampler_37` | `COMBO` | Dropdown |
| Required | `scheduler_37` | `COMBO` | Dropdown |
| Required | `sampler_38` | `COMBO` | Dropdown |
| Required | `scheduler_38` | `COMBO` | Dropdown |
| Required | `sampler_39` | `COMBO` | Dropdown |
| Required | `scheduler_39` | `COMBO` | Dropdown |
| Required | `sampler_40` | `COMBO` | Dropdown |
| Required | `scheduler_40` | `COMBO` | Dropdown |
| Required | `sampler_41` | `COMBO` | Dropdown |
| Required | `scheduler_41` | `COMBO` | Dropdown |
| Required | `sampler_42` | `COMBO` | Dropdown |
| Required | `scheduler_42` | `COMBO` | Dropdown |
| Required | `sampler_43` | `COMBO` | Dropdown |
| Required | `scheduler_43` | `COMBO` | Dropdown |
| Required | `sampler_44` | `COMBO` | Dropdown |
| Required | `scheduler_44` | `COMBO` | Dropdown |
| Required | `sampler_45` | `COMBO` | Dropdown |
| Required | `scheduler_45` | `COMBO` | Dropdown |
| Required | `sampler_46` | `COMBO` | Dropdown |
| Required | `scheduler_46` | `COMBO` | Dropdown |
| Required | `sampler_47` | `COMBO` | Dropdown |
| Required | `scheduler_47` | `COMBO` | Dropdown |
| Required | `sampler_48` | `COMBO` | Dropdown |
| Required | `scheduler_48` | `COMBO` | Dropdown |
| Required | `sampler_49` | `COMBO` | Dropdown |
| Required | `scheduler_49` | `COMBO` | Dropdown |
| Required | `sampler_50` | `COMBO` | Dropdown |
| Required | `scheduler_50` | `COMBO` | Dropdown |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-38"></a>

### XY Input: Seeds++ Batch

Workflow ID `XY Input: Seeds++ Batch` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Seeds++ Batch · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `batch_count` | `INT` | 0 to 50 |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-39"></a>

### XY Input: Steps

Workflow ID `XY Input: Steps` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: Steps · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `target_parameter` | `COMBO` | Dropdown |
| Required | `batch_count` | `INT` | 0 to 50 |
| Required | `first_step` | `INT` | 1 to 10000 |
| Required | `last_step` | `INT` | 1 to 10000 |
| Required | `first_start_step` | `INT` | 0 to 10000 |
| Required | `last_start_step` | `INT` | 0 to 10000 |
| Required | `first_end_step` | `INT` | 0 to 10000 |
| Required | `last_end_step` | `INT` | 0 to 10000 |
| Required | `first_refine_step` | `INT` | 0 to 10000 |
| Required | `last_refine_step` | `INT` | 0 to 10000 |
| Output 1 | `X or Y` | `XY` | — |

<a name="node-40"></a>

### XY Input: VAE

Workflow ID `XY Input: VAE` · Menu `Efficiency Nodes/XY Inputs`

![XY Input: VAE · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `batch_path` | `STRING` | Text |
| Required | `subdirectories` | `BOOLEAN` | Boolean |
| Required | `batch_sort` | `COMBO` | Dropdown |
| Required | `batch_max` | `INT` | -1 to 50 |
| Required | `vae_count` | `INT` | 0 to 50 |
| Required | `vae_name_1` | `COMBO` | Dropdown |
| Required | `vae_name_2` | `COMBO` | Dropdown |
| Required | `vae_name_3` | `COMBO` | Dropdown |
| Required | `vae_name_4` | `COMBO` | Dropdown |
| Required | `vae_name_5` | `COMBO` | Dropdown |
| Required | `vae_name_6` | `COMBO` | Dropdown |
| Required | `vae_name_7` | `COMBO` | Dropdown |
| Required | `vae_name_8` | `COMBO` | Dropdown |
| Required | `vae_name_9` | `COMBO` | Dropdown |
| Required | `vae_name_10` | `COMBO` | Dropdown |
| Required | `vae_name_11` | `COMBO` | Dropdown |
| Required | `vae_name_12` | `COMBO` | Dropdown |
| Required | `vae_name_13` | `COMBO` | Dropdown |
| Required | `vae_name_14` | `COMBO` | Dropdown |
| Required | `vae_name_15` | `COMBO` | Dropdown |
| Required | `vae_name_16` | `COMBO` | Dropdown |
| Required | `vae_name_17` | `COMBO` | Dropdown |
| Required | `vae_name_18` | `COMBO` | Dropdown |
| Required | `vae_name_19` | `COMBO` | Dropdown |
| Required | `vae_name_20` | `COMBO` | Dropdown |
| Required | `vae_name_21` | `COMBO` | Dropdown |
| Required | `vae_name_22` | `COMBO` | Dropdown |
| Required | `vae_name_23` | `COMBO` | Dropdown |
| Required | `vae_name_24` | `COMBO` | Dropdown |
| Required | `vae_name_25` | `COMBO` | Dropdown |
| Required | `vae_name_26` | `COMBO` | Dropdown |
| Required | `vae_name_27` | `COMBO` | Dropdown |
| Required | `vae_name_28` | `COMBO` | Dropdown |
| Required | `vae_name_29` | `COMBO` | Dropdown |
| Required | `vae_name_30` | `COMBO` | Dropdown |
| Required | `vae_name_31` | `COMBO` | Dropdown |
| Required | `vae_name_32` | `COMBO` | Dropdown |
| Required | `vae_name_33` | `COMBO` | Dropdown |
| Required | `vae_name_34` | `COMBO` | Dropdown |
| Required | `vae_name_35` | `COMBO` | Dropdown |
| Required | `vae_name_36` | `COMBO` | Dropdown |
| Required | `vae_name_37` | `COMBO` | Dropdown |
| Required | `vae_name_38` | `COMBO` | Dropdown |
| Required | `vae_name_39` | `COMBO` | Dropdown |
| Required | `vae_name_40` | `COMBO` | Dropdown |
| Required | `vae_name_41` | `COMBO` | Dropdown |
| Required | `vae_name_42` | `COMBO` | Dropdown |
| Required | `vae_name_43` | `COMBO` | Dropdown |
| Required | `vae_name_44` | `COMBO` | Dropdown |
| Required | `vae_name_45` | `COMBO` | Dropdown |
| Required | `vae_name_46` | `COMBO` | Dropdown |
| Required | `vae_name_47` | `COMBO` | Dropdown |
| Required | `vae_name_48` | `COMBO` | Dropdown |
| Required | `vae_name_49` | `COMBO` | Dropdown |
| Required | `vae_name_50` | `COMBO` | Dropdown |
| Output 1 | `X or Y` | `XY` | — |

[Node index](nodes.md) · [Previous](ports-03.md)
