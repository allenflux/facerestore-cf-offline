# FaceRestore CF

简体中文 · [English](README.en.md)

## 简介

使用人脸修复模型改善小尺寸或细节模糊的人像。

**主要功能**

- 检测人脸并预览裁剪结果
- 通过 `codeformer_fidelity` 调节 CodeFormer 对原有面部特征的保留程度

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>核对面部位置后修复人像</summary>

相关节点　[CropFace](#node-1) · [FaceRestoreModelLoader](#node-3) · [FaceRestoreCFWithModel](#node-2)

![核对面部位置后修复人像](docs-cn/art/workflow.svg)

![CropFace 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>对比三档 CodeFormer 保真度</summary>

![对比三档 CodeFormer 保真度](example.png)

</details>

## ComfyUI 工作流

在画布上添加 [CropFace](#node-1)。

处理面部较小或细节模糊的人像时，先裁出检测到的面部，确认定位准确。再将修复模型接到原图上，对照检查五官与皮肤纹理。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install facerestore-cf-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `FaceRestoreCFWithModel`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>CropFace</summary>

工作流标识 `CropFace`　·　菜单 `facerestore_cf`

![CropFace · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

</details>

<a name="node-2"></a>

<details>
<summary>FaceRestoreCFWithModel</summary>

工作流标识 `FaceRestoreCFWithModel`　·　菜单 `facerestore_cf`

![FaceRestoreCFWithModel · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `facerestore_model` | `FACERESTORE_MODEL` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 必填 | `codeformer_fidelity` | `FLOAT` | 0.0 ～ 1 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

</details>

<a name="node-3"></a>

<details>
<summary>FaceRestoreModelLoader</summary>

工作流标识 `FaceRestoreModelLoader`　·　菜单 `facerestore_cf`

![FaceRestoreModelLoader · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `FACERESTORE_MODEL` | `FACERESTORE_MODEL` | — |

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# facerestore-cf-offline

Offline-ready, memory-guarded repackaging of [facerestore_cf](https://github.com/mav-rik/facerestore_cf) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `2` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
