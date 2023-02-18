
Implementation using [WhisperNet](https://github.com/Const-me/Whisper) a C# wrapper for [whisper.cpp](https://github.com/ggerganov/whisper.cpp) <br />
Uses your GPU. <br />

* **Medium Model** download (will probably lag you in VR): Size: 1.5 GB | Memory: ~2.6 GB: [ggml-medium.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/blob/main/ggml-medium.bin) 
* **Small Model** Size 466 MB | Memory: ~1.0 GB: [ggml-small.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/blob/main/ggml-small.bin)
* **Base Model** Size 142 MB | Memory: ~500 MB: [ggml-base.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/blob/main/ggml-base.bin)
* **Tiny Model** Size 75 MB | Memory: ~390 MB: [ggml-tiny.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/blob/main/ggml-tiny.bin)

![image](https://user-images.githubusercontent.com/101527472/219901449-2b699b2c-535e-4da6-a01f-a2f045a34933.png)


known bug: I have noticed weird repeating issue which occurs seemingly at random. Sometime it repeats the first phrase you spoke multiple times. Stopping and restarting whisper will fix this (may have to do it multiple times)

* More information and other available models [here](https://huggingface.co/datasets/ggerganov/whisper.cpp)