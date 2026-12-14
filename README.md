<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Image Compressor · 按指定格式和质量批量压缩图片"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/042-png-in-memory.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

压缩画布中的图像或整个目录的图片。先用单图节点对比缩放比例、输出格式与压缩质量，再把选定的参数用于批量处理。

## 使用示例

![读取待压缩图片 → 选择输出格式 → 调整质量与缩放比例 → 比较文件大小和细节](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **2.1.5**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-image-compressor-offline@2.1.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **🐟Batch Image Compressor**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🐟Batch Image Compressor](#node-1) | `BatchImageCompressor` | 7 / 1 | `STRING` |
| [🐟Image Compressor](#node-2) | `ImageCompressor` | 7 / 1 | `STRING` · `IMAGE` |

<a name="node-1"></a>

### 🐟Batch Image Compressor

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

<a name="node-2"></a>

### 🐟Image Compressor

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
