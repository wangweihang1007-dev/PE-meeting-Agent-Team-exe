# PE会议纪要智能体 EXE 版本

本仓库只存放已打包好的 Windows 桌面应用，不包含真实 API Key。

## 版本

### 单文件版

```text
PE会议纪要智能体_单文件.exe
```

特点：

- 可以单独复制和运行。
- 首次启动会稍慢，因为需要自动解包。

### 文件夹版

```text
PE会议纪要智能体_文件夹版\PE会议纪要智能体_文件夹版.exe
```

特点：

- 启动更快。
- 使用时需要保留整个 `PE会议纪要智能体_文件夹版` 文件夹，不能只复制 exe。

## API 配置

程序不内置 API Key。请在 exe 同级目录或运行目录放置 `.env` 文件：

```text
DEEPSEEK_API_KEY=你的API_KEY
DEEPSEEK_MODEL=deepseek-chat
DEEPSEEK_BASE_URL=https://api.deepseek.com/v1
```

如需换模型，只改：

```text
DEEPSEEK_MODEL=你的模型名
```

## 详细说明

请看：

```text
使用说明书.md
```
