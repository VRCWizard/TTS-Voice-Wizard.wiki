
Implementation using [WhisperNet](https://github.com/Const-me/Whisper) a C# wrapper for [whisper.cpp](https://github.com/ggerganov/whisper.cpp) <br />

#### STT method "Whisper"
1. To get started using Whisper Download one of the models below or from the official [whisper.cpp model list](https://huggingface.co/datasets/ggerganov/whisper.cpp)
     - Keep in mind that this implementation of Whisper uses your GPU.
     - The medium model may cause stuttering in a GPU intensive game like VRChat while in VR.

| Recommended Model Download  | Size | Memory |
| ------------- | ------------- | ------------- |
| [ggml-medium.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/resolve/main/ggml-medium.bin)  | 1.5 GB | ~2.6 GB |
| [ggml-small.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/resolve/main/ggml-small.bin) | 466 MB | ~1.0 GB |
| [ggml-base.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/resolve/main/ggml-base.bin)| 142 MB  | ~500 MB |
| [ggml-tiny.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/resolve/main/ggml-tiny.bin) | 75 MB | ~390 MB |

2. Add the model to Speech Provider > Local > Whisper.cpp Model (BIN file)
![image](https://user-images.githubusercontent.com/101527472/219901449-2b699b2c-535e-4da6-a01f-a2f045a34933.png)

#### Notes
- Noises that the Whisper AI recognizes are filtered out by default. It can recognize music, keyboard and mouse clicks etc.

- WHISPER IMPLEMENTATION IS EXPERMINTAL THERE ARE BUGS
    - known bug: Sometime it repeats the first phrase you spoke multiple times. Stopping and restarting whisper will fix this (may have to do it multiple times). Solution 2 (this solution seems to work more constantly) You can wait for whisper to recognize [blank_audio] or [silence] before speaking which will be automatically filtered out.
   

