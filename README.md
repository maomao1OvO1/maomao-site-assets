# maomao-site-assets

**maomaowang.top 的公开静态资源仓库**：目前只发布 `tts/` 目录下的 TTS 模型数据（Public static assets for maomaowang.top; only the `tts/` model data is published here）。

本仓库不包含站点源码，也不把第三方模型或词表声称为站点作者原创。

## tts/ — MeloTTS 中英语音模型（sherpa-onnx 布局）

本目录是 MeloTTS 的 `vits-melo-tts-zh_en` 模型数据，按 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 的目录布局转换/打包：

- `model.part1` + `model.part2`：拆分后的 `model.onnx`（合计 170,429,550 字节，按 part1、part2 顺序拼接）
- `lexicon.txt`、`tokens.txt`
- `date.fst`、`number.fst`、`phone.fst`、`phone-zh.fst`、`new_heteronym.fst`

这些文件供站点浏览器端 TTS 页面（`/tts-web/`）使用；模型权重、词表与规则 FST 来自上游，不是本仓库作者的原创作品。

## 许可与来源 / License & Provenance

- **上游模型 MeloTTS**：MyShell.ai，<https://github.com/myshell-ai/MeloTTS>，Copyright (c) 2024 MyShell.ai；采用 **MIT License**，许可全文见 [`LICENSE`](./LICENSE)。`LICENSE` 即 MyShell.ai 的 MIT 许可文本，不是为站点自有内容另设的许可。
- **ONNX 转换与 sherpa-onnx 模型打包**：k2-fsa/sherpa-onnx 的 `tts-models` Release 中的 `vits-melo-tts-zh_en.tar.bz2`：<https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-melo-tts-zh_en.tar.bz2>。sherpa-onnx 采用 **Apache-2.0**，许可全文见 [`LICENSES/Apache-2.0.txt`](./LICENSES/Apache-2.0.txt)。
- `tts/` 下的全部模型数据均来自上述上游或上游的转换产物；本仓库没有另设覆盖这些数据的自有许可条款。
- 更完整的来源说明、站点加载地址与联系途径见 [`NOTICE.md`](./NOTICE.md)。本说明不构成法律意见。

English summary: The `tts/` files are the `vits-melo-tts-zh_en` model data distributed in sherpa-onnx layout, derived from MeloTTS by MyShell.ai (MIT; see [`LICENSE`](./LICENSE)) and converted/packaged for k2-fsa/sherpa-onnx (Apache-2.0; see [`LICENSES/Apache-2.0.txt`](./LICENSES/Apache-2.0.txt)). They are not original works of the site author. No other files are published in this repository at this time. See [`NOTICE.md`](./NOTICE.md) for attribution and scope.

## 维护约定

本仓库只存放静态模型数据与许可/说明文档：更新时不要改动 `tts/` 模型文件或第三方许可文本；来源、许可或文件清单变化时要同步更新本 README 与 [`NOTICE.md`](./NOTICE.md)。修改前请先读 [AGENTS.md](AGENTS.md)。

作者：[GitHub · maomao1OvO1](https://github.com/maomao1OvO1)
