# Packaging & Hardening Summary — `efficiency-nodes-comfyui-offline`

| Field | Value |
| --- | --- |
| Package Name | `efficiency-nodes-comfyui-offline` |
| Version | `1.0.10` |
| PublisherId | `thirdparty` |
| Upstream Source | `https://github.com/jags111/efficiency-nodes-comfyui` (`unknown`) |
| Python Files Modified | `2` / `12` |
| OOM Preflight Call Sites Guarded | `7` |
| HuggingFace Calls Hardened (`local_files_only=True`) | `1` |
| Runtime `pip` Calls Neutralized | `0` |
| `torch.cuda.empty_cache()` Guarded | `0` |
| Top-Level `PromptServer.instance` Guarded | `0` |
| Remote Web Assets Localized | `all local / no remote runtime assets` |
| Built-in Offline Fallbacks | `none required` |
| Non-Runtime Bloat / Cache Files Stripped | `9` |
| Syntax Check (`compile` all `.py`) | **PASS** (`0` compiled, `0` pre-existing upstream non-Py3 skipped) |
| Public Safety Scan | **PASS** (0 internal paths/domains/tokens) |
| Live ComfyUI Acceptance | Deferred to batch real-GPU-host verification |
