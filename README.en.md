# FaceRestore CF

[简体中文](readme.md) · English

## About

Restore faces in small or soft portraits. A crop preview lets you verify face detection before processing the full image.

**Features**

- Face detection with cropped face previews
- Adjustable facial detail preservation with `codeformer_fidelity`

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Check face detection and restore a portrait</summary>

Nodes · [CropFace](#node-1) · [FaceRestoreModelLoader](#node-3) · [FaceRestoreCFWithModel](#node-2)

![Check face detection and restore a portrait (Chinese diagram)](docs-cn/art/workflow.svg)

![CropFace wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Compare three CodeFormer fidelity settings</summary>

![Compare three CodeFormer fidelity settings](example.png)

</details>

## ComfyUI workflow

Start with [CropFace](#node-1).

1. Load the portrait.
2. Crop and verify the detected face.
3. Load the face restoration model.
4. Restore the original and compare details.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install facerestore-cf-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `FaceRestoreCFWithModel`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>CropFace</summary>

Workflow ID `CropFace` · Menu `facerestore_cf`

![CropFace · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `facedetection` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

</details>

<a name="node-2"></a>

<details>
<summary>FaceRestoreCFWithModel</summary>

Workflow ID `FaceRestoreCFWithModel` · Menu `facerestore_cf`

![FaceRestoreCFWithModel · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `facerestore_model` | `FACERESTORE_MODEL` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `facedetection` | `COMBO` | Dropdown |
| Required | `codeformer_fidelity` | `FLOAT` | 0.0 to 1 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

</details>

<a name="node-3"></a>

<details>
<summary>FaceRestoreModelLoader</summary>

Workflow ID `FaceRestoreModelLoader` · Menu `facerestore_cf`

![FaceRestoreModelLoader · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `FACERESTORE_MODEL` | `FACERESTORE_MODEL` | — |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](readme.md#original)
