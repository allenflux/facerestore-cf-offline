# facerestore cf

使用人脸修复模型改善小尺寸或细节模糊的人像。可以先裁出面部检查检测结果，再将加载的模型接入修复节点处理原图。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["加载待修复人像"] --> B["裁出面部检查定位"] --> C["载入人脸修复模型"] --> D["修复原图并对照细节"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.3**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install facerestore-cf-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **CropFace**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CropFace](#node-1) | `CropFace` | 2 / 0 | `IMAGE` |
| [FaceRestoreCFWithModel](#node-2) | `FaceRestoreCFWithModel` | 4 / 0 | `IMAGE` |
| [FaceRestoreModelLoader](#node-3) | `FaceRestoreModelLoader` | 1 / 0 | `FACERESTORE_MODEL` |

<a name="node-1"></a>

### CropFace

工作流标识 `CropFace`　·　菜单 `facerestore_cf`

```mermaid
flowchart LR
    N["CropFace"]
    A["image · IMAGE<br/>facedetection · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-2"></a>

### FaceRestoreCFWithModel

工作流标识 `FaceRestoreCFWithModel`　·　菜单 `facerestore_cf`

```mermaid
flowchart LR
    N["FaceRestoreCFWithModel"]
    A["facerestore_model · FACERESTORE_MODEL<br/>image · IMAGE<br/>facedetection · COMBO<br/>codeformer_fidelity · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `facerestore_model` | `FACERESTORE_MODEL` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `facedetection` | `COMBO` | 下拉选项 |
| 必填 | `codeformer_fidelity` | `FLOAT` | 0.0 ～ 1 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### FaceRestoreModelLoader

工作流标识 `FaceRestoreModelLoader`　·　菜单 `facerestore_cf`

```mermaid
flowchart LR
    N["FaceRestoreModelLoader"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["FACERESTORE_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `FACERESTORE_MODEL` | `FACERESTORE_MODEL` | — |

<a name="original"></a>

## 原版说明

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
