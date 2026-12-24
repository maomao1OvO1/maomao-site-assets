# Notice / 许可与来源说明

This repository hosts model data used by the website’s in-browser TTS page
(`/tts-web/`).

## tts/vits-melo-tts-zh_en

- **Upstream model:** MeloTTS (Chinese + English), MyShell.ai,
  <https://github.com/myshell-ai/MeloTTS>. Copyright (c) 2024 MyShell.ai.
  Licensed under the **MIT License** — full text in [`LICENSE`](./LICENSE).
- **Conversion / packaging:** the `vits-melo-tts-zh_en` files follow the
  sherpa-onnx model layout and are distributed by the k2-fsa/sherpa-onnx
  `tts-models` release:
  <https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-melo-tts-zh_en.tar.bz2>.
  sherpa-onnx is Copyright k2-fsa and contributors and is licensed under
  **Apache-2.0**; see `LICENSES/Apache-2.0.txt`.
- The model weights, lexicon, tokens and rule FSTs here are the upstream
  MeloTTS/sherpa-onnx model data; they are not separate works claimed by the
  site owner. `model.part1` and `model.part2` are a split of upstream
  `model.onnx` (concatenate part1 + part2).
- The site loads these files from
  `https://raw.githubusercontent.com/maomao1OvO1/maomao-site-assets/main/tts/`.
  If you are a rights holder and believe any file needs correction or removal,
  please open an issue at <https://github.com/maomao1OvO1/maomao-site-assets/issues>.

## Scope

The MIT license in `LICENSE` applies to the MeloTTS model data above as
provided by MyShell.ai; the sherpa-onnx conversion tooling notices are
Apache-2.0. Nothing in this repository is claimed as original site code.
This notice is not legal advice.
