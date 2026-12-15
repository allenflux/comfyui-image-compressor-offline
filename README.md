# Image Compressor

简体中文 · [English](README.en.md)

## 简介

压缩画布中的图像或整个目录的图片。

**主要功能**

- 支持 PNG、WebP 与 JPEG 输出
- 可调质量、压缩等级与缩放比例
- 支持单图和目录批处理，返回压缩信息

<details>
<summary>常用参数的可选值</summary>

- [🐟Image Compressor](#node-2) · `format`  
  `PNG` · `WEBP` · `JPEG`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>对比图片压缩质量与文件大小</summary>

先选一张具有代表性的图片，分别调整输出格式、质量和缩放比例。对比文件大小与细节保留情况后，将同一组设置用于整个目录。

相关节点　[🐟Image Compressor](#node-2)

![对比图片压缩质量与文件大小](docs-cn/art/workflow.svg)

![🐟Image Compressor 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>内存中压缩 PNG</summary>

将图像缩小到原尺寸的 `50%`，按 `PNG` 压缩等级 `6` 处理，并关闭文件保存。

示例节点　[🐟Image Compressor](#node-2)

![内存中压缩 PNG](docs-cn/art/node-002.svg)

</details>

<details>
<summary>对比单张与批量压缩的文件大小</summary>

![对比单张与批量压缩的文件大小](workflow.png)

</details>

## ComfyUI 工作流

[内存中压缩 PNG · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/042-png-in-memory.json)

预览图尺寸应为 `48 × 32` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-image-compressor-offline@2.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `🐟Image Compressor`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>🐟Batch Image Compressor</summary>

工作流标识 `BatchImageCompressor`　·　菜单 `image`

![🐟Batch Image Compressor · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `format` | `COMBO` | `PNG` / `WEBP` / `JPEG` |
| 必填 | `quality` | `INT` | 1 ～ 100 |
| 必填 | `resize_factor` | `FLOAT` | 0.1 ～ 1.0 |
| 必填 | `compression_level` | `INT` | 0 ～ 9 |
| 必填 | `save_image` | `BOOLEAN` | 布尔值 |
| 必填 | `output_prefix` | `STRING` | 文本 |
| 必填 | `input_path` | `STRING` | 文本 |
| 可选 | `output_path` | `STRING` | 文本 |
| 输出 1 | `compression_info` | `STRING` | 文本 |

可作为工作流执行终点。

</details>

<a name="node-2"></a>

<details>
<summary>🐟Image Compressor</summary>

工作流标识 `ImageCompressor`　·　菜单 `image`

![🐟Image Compressor · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `format` | `COMBO` | `PNG` / `WEBP` / `JPEG` |
| 必填 | `quality` | `INT` | 1 ～ 100 |
| 必填 | `resize_factor` | `FLOAT` | 0.1 ～ 1.0 |
| 必填 | `compression_level` | `INT` | 0 ～ 9 |
| 必填 | `save_image` | `BOOLEAN` | 布尔值 |
| 必填 | `output_prefix` | `STRING` | 文本 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `output_path` | `STRING` | 文本 |
| 输出 1 | `compression_info` | `STRING` | 文本 |
| 输出 2 | `images` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-image-compressor-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Image-Compressor](https://github.com/liuqianhonga/ComfyUI-Image-Compressor) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
