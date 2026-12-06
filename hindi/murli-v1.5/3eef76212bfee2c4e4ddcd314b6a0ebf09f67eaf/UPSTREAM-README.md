---
license: apache-2.0
language:
- hi
tags:
- text-to-speech
- tts
- hindi
- flow-matching
- onnx
- android
---

# Murli V1.5 (`ViuAI/Murli-V1.5`)

**Murli V1.5** (`25.70M` acoustic params) is an upgraded Hindi expressive TTS model with unified Hindi G2P/IPA tokenization, ConvNeXt Mel Prior, explicit Log-$F_0$ Pitch & Energy predictors, and a 12-block `384`-dim ConvNeXt-V2 OT-CFM backbone paired with `Vocos 24kHz`.

## Android ONNX Runtime Files (Opset 17, Dynamic Shapes)
- `murli_v15_frontend.onnx` (`48.82 MiB`): `(token_ids [1, T_text] int64, emotion_id [1] int64, speed [1] float32)` → `(cond [1, 320, T_mel], prior_mel [1, 100, T_mel])`
- `murli_v15_cfm_step.onnx` (`49.32 MiB`): `(x [B, 100, T_mel], t [B], cond [B, 320, T_mel])` → `(velocity [B, 100, T_mel])`
- `vocos_24khz.onnx` (`55.66 MiB`): `(mel [B, 100, T_mel])` → `(audio [B, T_samples])` (`24,000 Hz`)
- `tokenizer_v15.json`: Unified `token_to_id` (256 IPA tokens), Hindi G2P consonant/matra/nasal lookup tables, and mel normalization (`mel_mean = -6.0`, `mel_std = 2.5`).
