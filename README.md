# Qwen Image Generator 🎨

使用阿里云通义万相（Qwen Image）API 生成高质量 AI 图片的工具。

## 功能特点

- 支持中文和英文提示词
- 多种图片尺寸选择（方形、横向、纵向）
- 使用最新的 qwen-image-max-2025-12-30 模型
- 可选择仅返回 URL 或下载保存到本地
- 支持负面提示词和自动提示词增强

## 安装要求

需要安装 [uv](https://docs.astral.sh/uv/getting-started/installation/) Python 包管理器。

## 使用方法

### 基础用法（仅返回图片 URL）

```bash
uv run scripts/generate_image.py --prompt "一只可爱的猫咪坐在窗边" --size "1664*928" --api-key sk-xxx
```

### 生成并保存到本地

```bash
uv run scripts/generate_image.py --prompt "一只可爱的猫咪坐在窗边" --size "1024*1024" --filename output.png --api-key sk-xxx
```

## API Key 配置

获取 API Key 的优先级顺序：

1. 命令行参数 `--api-key`
2. 配置文件 `~/.openclaw/openclaw.json` 中的 `models.providers.bailian.apiKey`
3. 配置文件 `~/.openclaw/openclaw.json` 中的 `skills."qwen-image".apiKey`
4. 环境变量 `DASHSCOPE_API_KEY`

获取 API Key：https://dashscope.console.aliyun.com/

## 支持的尺寸

- `1664*928` (默认) - 16:9 横向
- `1024*1024` - 正方形
- `720*1280` - 9:16 纵向
- `1280*720` - 16:9 横向（较小）

## 高级选项

- `--negative-prompt "不想要的元素"` - 指定要避免的内容
- `--no-prompt-extend` - 禁用自动提示词增强
- `--watermark` - 添加水印
- `--no-verify-ssl` - 禁用 SSL 证书验证（企业代理环境使用）

## 示例

生成未来科幻城市：
```bash
uv run scripts/generate_image.py \
  --prompt "一个未来科幻城市的夜景，霓虹灯闪烁，飞行汽车在空中穿梭" \
  --size "1664*928" \
  --api-key sk-xxx
```

生成中国风景：
```bash
uv run scripts/generate_image.py \
  --prompt "一片宁静的竹林，阳光透过竹叶洒下斑驳的光影，远处有一座古典的中式亭子" \
  --size "1024*1024" \
  --api-key sk-xxx
```

## 许可证

本项目使用阿里云通义万相 API，请遵守相关服务条款。
