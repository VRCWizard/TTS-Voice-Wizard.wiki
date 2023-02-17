
* Implementation using [WhisperNet](https://github.com/Const-me/Whisper) a C# wrapper for [whisper.cpp](https://github.com/ggerganov/whisper.cpp)

* recommended model download: [ggml-medium.en.bin](https://huggingface.co/datasets/ggerganov/whisper.cpp/resolve/main/ggml-medium.en.bin)

* known bug: I have noticed weird repeating issue which occurs seemingly at random. Sometime it repeats the first phrase you spoke multiple times. Stopping and restarting whisper will fix this (may have to do it multiple times)

* More information and other available models [here](https://huggingface.co/datasets/ggerganov/whisper.cpp)