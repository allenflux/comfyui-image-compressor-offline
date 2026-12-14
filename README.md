# Image Compressor

压缩画布中的图像或整个目录的图片。先用单图节点对比缩放比例、输出格式与压缩质量，再把选定的参数用于批量处理。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/042-png-in-memory.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["读取待压缩图片"] --> B["选择输出格式"] --> C["调整质量与缩放比例"] --> D["比较文件大小和细节"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **2.1.5**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-image-compressor-offline@2.1.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **🐟Batch Image Compressor**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🐟Batch Image Compressor](#node-1) | `BatchImageCompressor` | 7 / 1 | `STRING` |
| [🐟Image Compressor](#node-2) | `ImageCompressor` | 7 / 1 | `STRING` · `IMAGE` |

<a name="node-1"></a>

### 🐟Batch Image Compressor

工作流标识 `BatchImageCompressor`　·　菜单 `image`

```mermaid
flowchart LR
    N["Batch Image Compressor"]
    A["format · COMBO<br/>quality · INT<br/>resize_factor · FLOAT<br/>compression_level · INT<br/>另有 3 项"] -->|必填| N
    B["output_path · STRING"] -->|可选| N
    N -->|输出| Z["compression_info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Image Compressor"]
    A["format · COMBO<br/>quality · INT<br/>resize_factor · FLOAT<br/>compression_level · INT<br/>另有 3 项"] -->|必填| N
    B["output_path · STRING"] -->|可选| N
    N -->|输出| Z["compression_info · STRING<br/>images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
