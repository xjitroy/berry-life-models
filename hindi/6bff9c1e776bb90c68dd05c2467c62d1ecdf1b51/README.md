# Pocket TTS Hindi — Berry Life model distribution

This directory redistributes seven upstream files from **Pocket TTS Hindi by Saryps Labs**, pinned at revision 6bff9c1e776bb90c68dd05c2467c62d1ecdf1b51:
https://huggingface.co/saryps-labs/pocket-tts-hindi/tree/6bff9c1e776bb90c68dd05c2467c62d1ecdf1b51/onnx

The publisher releases the Hindi model weights under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the unmodified publisher attribution in [NOTICE.md](NOTICE.md), the [publisher model card](MODEL.md), and the separately supplied Pocket TTS MIT attribution for component terms. No game source code, user audio, generated speech or credentials are included.

The original quantized ONNX files are unchanged. Large files have been split byte-for-byte into consecutive 8,388,608-byte parts (except the final part). Reassemble in numeric part order and verify the original file length and SHA-256 before loading. [manifest.json](onnx/manifest.json) lists part and original lengths and hashes. The Android runtime's voice-conditioning input and pre-encoded dialogue are not part of the upstream Hindi bundle.
