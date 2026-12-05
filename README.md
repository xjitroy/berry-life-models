# Berry Life: Match 3 — voice model downloads

This public repository contains only model-distribution files. App source, APKs and signing materials are not hosted here.

## English: Android FP32
The [pinned bundle](models/20930f5f6a6bb564f2a8207152fd5c5d8eecff03/150d3475d7dc31f04ae3996ceca929f5ba56995b2e7c2fb33eed8a271704d6f3/) contains 113,572,790 bytes of Android FP32 model data: five ONNX graphs converted from [BlueRose Labs Silencio-2](https://huggingface.co/BlueRoseLabs/Silencio-2/tree/20930f5f6a6bb564f2a8207152fd5c5d8eecff03), the original tokenizer, and the synthetic Berry voice's prepared conditioning input. See [attribution](models/20930f5f6a6bb564f2a8207152fd5c5d8eecff03/150d3475d7dc31f04ae3996ceca929f5ba56995b2e7c2fb33eed8a271704d6f3/NOTICE.txt) (model weights CC BY 4.0).

The two largest graphs are split into 8 MiB numbered parts for distribution; concatenate the parts in numeric order to reconstruct each original graph. Parts and complete graphs are verifiable using [part SHA-256 and size](models/20930f5f6a6bb564f2a8207152fd5c5d8eecff03/150d3475d7dc31f04ae3996ceca929f5ba56995b2e7c2fb33eed8a271704d6f3/FILE-PARTS.tsv) and [complete file SHA-256 and size](models/20930f5f6a6bb564f2a8207152fd5c5d8eecff03/150d3475d7dc31f04ae3996ceca929f5ba56995b2e7c2fb33eed8a271704d6f3/PINNED-FILES.txt). Use full Git commit raw URLs, not a floating branch.

## Hindi
The app's existing Hindi runtime uses pinned [Saryps Labs Pocket TTS Hindi](https://huggingface.co/saryps-labs/pocket-tts-hindi/tree/6bff9c1e776bb90c68dd05c2467c62d1ecdf1b51) publisher files (CC BY 4.0); this English release does not change the Hindi origin.
