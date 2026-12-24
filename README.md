# maomao-site-assets

Static public assets for **maomaowang.top** (only the `tts/` directory is currently published).

## tts/ — MeloTTS Chinese/English voice (sherpa-onnx layout)

This directory contains the `vits-melo-tts-zh_en` model data converted for
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx):

- `model.part1` + `model.part2`: split `model.onnx` (170,429,550 bytes total; concatenate in order)
- `lexicon.txt`, `tokens.txt`
- `date.fst`, `number.fst`, `phone.fst`, `phone-zh.fst`, `new_heteronym.fst`

Provenance:

- MeloTTS by MyShell.ai: <https://github.com/myshell-ai/MeloTTS> — MIT License (copy in [`LICENSE`](./LICENSE)).
- ONNX conversion / sherpa-onnx model packaging: k2-fsa sherpa-onnx release
  `tts-models`, archive `vits-melo-tts-zh_en.tar.bz2`
  <https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-melo-tts-zh_en.tar.bz2>.
  sherpa-onnx is Apache-2.0 licensed; its license text is in `LICENSES/Apache-2.0.txt`.
- No files other than the `tts/` model data are published in this repository at this time.

See [`NOTICE.md`](./NOTICE.md) for the attribution and license scope. This is not legal advice.
