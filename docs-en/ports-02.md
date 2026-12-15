# Efficiency Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Noise Control Script](#node-11) | `Noise Control Script` | 5 / 1 | `SCRIPT` |
| [Tiled Upscaler Script](#node-12) | `Tiled Upscaler Script` | 9 / 1 | `SCRIPT` |
| [XY Plot](#node-13) | `XY Plot` | 5 / 3 | `SCRIPT` |
| [Evaluate Floats](#node-14) | `Evaluate Floats` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Integers](#node-15) | `Evaluate Integers` | 2 / 3 | `INT` · `FLOAT` · `STRING` |
| [Evaluate Strings](#node-16) | `Evaluate Strings` | 2 / 3 | `STRING` |
| [Simple Eval Examples](#node-17) | `Simple Eval Examples` | 1 / 0 | No outputs |
| [Apply ControlNet Stack](#node-18) | `Apply ControlNet Stack` | 2 / 1 | `CONDITIONING` |
| [Control Net Stacker](#node-19) | `Control Net Stacker` | 5 / 1 | `CONTROL_NET_STACK` |
| [LoRA Stacker](#node-20) | `LoRA Stacker` | 202 / 1 | `LORA_STACK` |

<a name="node-11"></a>

### Noise Control Script

Workflow ID `Noise Control Script` · Menu `Efficiency Nodes/Scripts`

![Noise Control Script · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `rng_source` | `COMBO` | Dropdown |
| Required | `cfg_denoiser` | `BOOLEAN` | Boolean |
| Required | `add_seed_noise` | `BOOLEAN` | Boolean |
| Required | `seed` | `INT` | Integer |
| Required | `weight` | `FLOAT` | 0 to 1 |
| Optional | `script` | `SCRIPT` | — |
| Output 1 | `SCRIPT` | `SCRIPT` | — |

<a name="node-12"></a>

### Tiled Upscaler Script

Workflow ID `Tiled Upscaler Script` · Menu `Efficiency Nodes/Scripts`

![Tiled Upscaler Script · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `upscale_by` | `FLOAT` | 0.01 to 8.0 |
| Required | `tile_size` | `INT` | 256 to 16384 |
| Required | `tiling_strategy` | `COMBO` | Dropdown |
| Required | `tiling_steps` | `INT` | 1 to 10000 |
| Required | `seed` | `INT` | Integer |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `use_controlnet` | `BOOLEAN` | Boolean |
| Required | `tile_controlnet` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Optional | `script` | `SCRIPT` | — |
| Output 1 | `SCRIPT` | `SCRIPT` | — |

<a name="node-13"></a>

### XY Plot

Workflow ID `XY Plot` · Menu `Efficiency Nodes/Scripts`

![XY Plot · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `grid_spacing` | `INT` | 0 to 500 |
| Required | `XY_flip` | `COMBO` | Dropdown |
| Required | `Y_label_orientation` | `COMBO` | Dropdown |
| Required | `cache_models` | `COMBO` | Dropdown |
| Required | `ksampler_output_image` | `COMBO` | Dropdown |
| Optional | `dependencies` | `DEPENDENCIES` | — |
| Optional | `X` | `XY` | — |
| Optional | `Y` | `XY` | — |
| Output 1 | `SCRIPT` | `SCRIPT` | — |

<a name="node-14"></a>

### Evaluate Floats

Workflow ID `Evaluate Floats` · Menu `Efficiency Nodes/Simple Eval`

![Evaluate Floats · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `python_expression` | `STRING` | Text |
| Required | `print_to_console` | `COMBO` | Dropdown |
| Optional | `a` | `FLOAT` | Float |
| Optional | `b` | `FLOAT` | Float |
| Optional | `c` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `STRING` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-15"></a>

### Evaluate Integers

Workflow ID `Evaluate Integers` · Menu `Efficiency Nodes/Simple Eval`

![Evaluate Integers · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `python_expression` | `STRING` | Text |
| Required | `print_to_console` | `COMBO` | Dropdown |
| Optional | `a` | `INT` | -48000 to 48000 |
| Optional | `b` | `INT` | -48000 to 48000 |
| Optional | `c` | `INT` | -48000 to 48000 |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |
| Output 3 | `STRING` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-16"></a>

### Evaluate Strings

Workflow ID `Evaluate Strings` · Menu `Efficiency Nodes/Simple Eval`

![Evaluate Strings · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `python_expression` | `STRING` | Text |
| Required | `print_to_console` | `COMBO` | Dropdown |
| Optional | `a` | `STRING` | Text |
| Optional | `b` | `STRING` | Text |
| Optional | `c` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-17"></a>

### Simple Eval Examples

Workflow ID `Simple Eval Examples` · Menu `Efficiency Nodes/Simple Eval`

![Simple Eval Examples · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `models_text` | `STRING` | Text |

<a name="node-18"></a>

### Apply ControlNet Stack

Workflow ID `Apply ControlNet Stack` · Menu `Efficiency Nodes/Stackers`

![Apply ControlNet Stack · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `CONDITIONING+` | `CONDITIONING` | Conditioning |
| Output 2 | `CONDITIONING-` | `CONDITIONING` | Conditioning |

<a name="node-19"></a>

### Control Net Stacker

Workflow ID `Control Net Stacker` · Menu `Efficiency Nodes/Stackers`

![Control Net Stacker · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net` | `CONTROL_NET` | ControlNet |
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Optional | `cnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `CNET_STACK` | `CONTROL_NET_STACK` | — |

<a name="node-20"></a>

### LoRA Stacker

Workflow ID `LoRA Stacker` · Menu `Efficiency Nodes/Stackers`

![LoRA Stacker · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `lora_count` | `INT` | 0 to 50 |
| Required | `lora_name_1` | `COMBO` | Dropdown |
| Required | `lora_wt_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_2` | `COMBO` | Dropdown |
| Required | `lora_wt_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_3` | `COMBO` | Dropdown |
| Required | `lora_wt_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_4` | `COMBO` | Dropdown |
| Required | `lora_wt_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_5` | `COMBO` | Dropdown |
| Required | `lora_wt_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_6` | `COMBO` | Dropdown |
| Required | `lora_wt_6` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_6` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_6` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_7` | `COMBO` | Dropdown |
| Required | `lora_wt_7` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_7` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_7` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_8` | `COMBO` | Dropdown |
| Required | `lora_wt_8` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_8` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_8` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_9` | `COMBO` | Dropdown |
| Required | `lora_wt_9` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_9` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_9` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_10` | `COMBO` | Dropdown |
| Required | `lora_wt_10` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_10` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_10` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_11` | `COMBO` | Dropdown |
| Required | `lora_wt_11` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_11` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_11` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_12` | `COMBO` | Dropdown |
| Required | `lora_wt_12` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_12` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_12` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_13` | `COMBO` | Dropdown |
| Required | `lora_wt_13` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_13` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_13` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_14` | `COMBO` | Dropdown |
| Required | `lora_wt_14` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_14` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_14` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_15` | `COMBO` | Dropdown |
| Required | `lora_wt_15` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_15` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_15` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_16` | `COMBO` | Dropdown |
| Required | `lora_wt_16` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_16` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_16` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_17` | `COMBO` | Dropdown |
| Required | `lora_wt_17` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_17` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_17` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_18` | `COMBO` | Dropdown |
| Required | `lora_wt_18` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_18` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_18` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_19` | `COMBO` | Dropdown |
| Required | `lora_wt_19` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_19` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_19` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_20` | `COMBO` | Dropdown |
| Required | `lora_wt_20` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_20` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_20` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_21` | `COMBO` | Dropdown |
| Required | `lora_wt_21` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_21` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_21` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_22` | `COMBO` | Dropdown |
| Required | `lora_wt_22` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_22` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_22` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_23` | `COMBO` | Dropdown |
| Required | `lora_wt_23` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_23` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_23` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_24` | `COMBO` | Dropdown |
| Required | `lora_wt_24` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_24` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_24` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_25` | `COMBO` | Dropdown |
| Required | `lora_wt_25` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_25` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_25` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_26` | `COMBO` | Dropdown |
| Required | `lora_wt_26` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_26` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_26` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_27` | `COMBO` | Dropdown |
| Required | `lora_wt_27` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_27` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_27` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_28` | `COMBO` | Dropdown |
| Required | `lora_wt_28` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_28` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_28` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_29` | `COMBO` | Dropdown |
| Required | `lora_wt_29` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_29` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_29` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_30` | `COMBO` | Dropdown |
| Required | `lora_wt_30` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_30` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_30` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_31` | `COMBO` | Dropdown |
| Required | `lora_wt_31` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_31` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_31` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_32` | `COMBO` | Dropdown |
| Required | `lora_wt_32` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_32` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_32` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_33` | `COMBO` | Dropdown |
| Required | `lora_wt_33` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_33` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_33` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_34` | `COMBO` | Dropdown |
| Required | `lora_wt_34` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_34` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_34` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_35` | `COMBO` | Dropdown |
| Required | `lora_wt_35` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_35` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_35` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_36` | `COMBO` | Dropdown |
| Required | `lora_wt_36` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_36` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_36` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_37` | `COMBO` | Dropdown |
| Required | `lora_wt_37` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_37` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_37` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_38` | `COMBO` | Dropdown |
| Required | `lora_wt_38` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_38` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_38` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_39` | `COMBO` | Dropdown |
| Required | `lora_wt_39` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_39` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_39` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_40` | `COMBO` | Dropdown |
| Required | `lora_wt_40` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_40` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_40` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_41` | `COMBO` | Dropdown |
| Required | `lora_wt_41` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_41` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_41` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_42` | `COMBO` | Dropdown |
| Required | `lora_wt_42` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_42` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_42` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_43` | `COMBO` | Dropdown |
| Required | `lora_wt_43` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_43` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_43` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_44` | `COMBO` | Dropdown |
| Required | `lora_wt_44` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_44` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_44` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_45` | `COMBO` | Dropdown |
| Required | `lora_wt_45` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_45` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_45` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_46` | `COMBO` | Dropdown |
| Required | `lora_wt_46` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_46` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_46` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_47` | `COMBO` | Dropdown |
| Required | `lora_wt_47` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_47` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_47` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_48` | `COMBO` | Dropdown |
| Required | `lora_wt_48` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_48` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_48` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_49` | `COMBO` | Dropdown |
| Required | `lora_wt_49` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_49` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_49` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_name_50` | `COMBO` | Dropdown |
| Required | `lora_wt_50` | `FLOAT` | -10.0 to 10.0 |
| Required | `model_str_50` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_str_50` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `LORA_STACK` | `LORA_STACK` | — |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
