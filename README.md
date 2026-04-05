# Qwen Image Skill

使用阿里云百炼的 Qwen Image 接口生成高质量图片，支持中文和英文提示词。

## 功能特点

- 支持中文、英文提示词输入
- 支持多种图片尺寸
- 默认使用 `qwen-image-max-2025-12-30`
- 可只返回图片 URL，也可下载保存到本地
- 支持负面提示词、自动提示增强、水印等参数

## 环境要求

- Python 3.10+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- 阿里云 DashScope API Key

## 快速开始

仅返回图片 URL：

```bash
uv run scripts/generate_image.py --prompt "一只坐在窗边的橘猫" --size "1664*928" --api-key sk-xxx
```

生成并保存到本地：

```bash
uv run scripts/generate_image.py --prompt "一只坐在窗边的橘猫" --size "1024*1024" --filename output.png --api-key sk-xxx
```

## API Key 配置

脚本会按以下顺序读取 API Key：

1. `--api-key`
2. 环境变量 `DASHSCOPE_API_KEY`

DashScope 控制台：
[https://dashscope.console.aliyun.com/](https://dashscope.console.aliyun.com/)

## 参数说明

支持的模型：

- `qwen-image-max-2025-12-30`

支持的尺寸：

- `1664*928`：16:9 横图，默认
- `1024*1024`：正方形
- `720*1280`：9:16 竖图
- `1280*720`：较小的 16:9 横图

其他常用参数：

- `--negative-prompt`：指定不希望出现的内容
- `--no-prompt-extend`：关闭自动提示增强
- `--watermark`：给生成图加水印
- `--no-verify-ssl`：关闭 SSL 验证，适合某些代理环境

## 示例

生成未来城市夜景：

```bash
uv run scripts/generate_image.py \
  --prompt "未来科幻城市夜景，霓虹灯闪烁，飞行汽车穿梭于高楼之间" \
  --size "1664*928" \
  --api-key sk-xxx
```

生成中式园林场景：

```bash
uv run scripts/generate_image.py \
  --prompt "清晨薄雾中的中式园林，竹林、亭子、石桥与柔和阳光" \
  --size "1024*1024" \
  --api-key sk-xxx
```

## 输出说明

- 不传 `--filename` 时，脚本输出 `MEDIA_URL: ...`
- 传入 `--filename` 时，脚本会下载图片并输出本地路径

## 仓库结构

- `scripts/generate_image.py`：图片生成脚本
- `SKILL.md`：技能说明
- `_meta.json`：元信息

## 说明

本项目依赖阿里云 DashScope 服务，请在使用前确认相关模型权限与计费状态。
