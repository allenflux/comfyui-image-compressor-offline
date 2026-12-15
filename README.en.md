# Image Compressor

[简体中文](README.md) · English

## About

Compress a single image or an entire directory using a chosen output format, quality level and resize factor.

**Features**

- Export PNG, WebP or JPEG files
- Set quality, compression level and resize factor
- Compress individual images or folders and inspect compression details

<details>
<summary>Supported options for common parameters</summary>

- [🐟Image Compressor](#node-2) · `format`  
  `PNG` · `WEBP` · `JPEG`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Compare image quality and file size</summary>

1. Load the source image.
2. Choose the output format.
3. Adjust quality and scale.
4. Compare file size and image detail.

Nodes · [🐟Image Compressor](#node-2)

![Compare image quality and file size (Chinese diagram)](docs-cn/art/workflow.svg)

![🐟Image Compressor wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>In-memory PNG compression</summary>

The workflow scales the image to `50%` and applies `PNG` compression level `6` with `save_image=False`.

Example node · [🐟Image Compressor](#node-2)

![In-memory PNG compression](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Inspect file sizes after single and batch compression</summary>

![Inspect file sizes after single and batch compression](workflow.png)

</details>

## ComfyUI workflow

[In-memory PNG compression · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/042-png-in-memory.json)

The preview should measure `48 × 32` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-image-compressor-offline@2.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `🐟Image Compressor`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>🐟Batch Image Compressor</summary>

Workflow ID `BatchImageCompressor` · Menu `image`

![🐟Batch Image Compressor · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `format` | `COMBO` | `PNG` / `WEBP` / `JPEG` |
| Required | `quality` | `INT` | 1 to 100 |
| Required | `resize_factor` | `FLOAT` | 0.1 to 1.0 |
| Required | `compression_level` | `INT` | 0 to 9 |
| Required | `save_image` | `BOOLEAN` | Boolean |
| Required | `output_prefix` | `STRING` | Text |
| Required | `input_path` | `STRING` | Text |
| Optional | `output_path` | `STRING` | Text |
| Output 1 | `compression_info` | `STRING` | Text |

This node can serve as a workflow output.

</details>

<a name="node-2"></a>

<details>
<summary>🐟Image Compressor</summary>

Workflow ID `ImageCompressor` · Menu `image`

![🐟Image Compressor · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `format` | `COMBO` | `PNG` / `WEBP` / `JPEG` |
| Required | `quality` | `INT` | 1 to 100 |
| Required | `resize_factor` | `FLOAT` | 0.1 to 1.0 |
| Required | `compression_level` | `INT` | 0 to 9 |
| Required | `save_image` | `BOOLEAN` | Boolean |
| Required | `output_prefix` | `STRING` | Text |
| Required | `images` | `IMAGE` | Image batch |
| Optional | `output_path` | `STRING` | Text |
| Output 1 | `compression_info` | `STRING` | Text |
| Output 2 | `images` | `IMAGE` | Image batch |

This node can serve as a workflow output.

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
