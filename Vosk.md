- STT method "Vosk"
    - Download models below or from the official website [here](https://alphacephei.com/vosk/models) (avoid 0.22 models, they have an issue with repeating "the" when nothing is spoken)
    - Recommended models:
        - High RAM usage model download: [vosk-model-en-us-0.42-gigaspeech](https://alphacephei.com/vosk/models/vosk-model-en-us-0.42-gigaspeech.zip)
        
        - Average RAM usage model download:  [vosk-model-en-us-daanzu-20200905](https://alphacephei.com/vosk/models/vosk-model-en-us-daanzu-20200905.zip)
        
        - Low RAM usage model download: [vosk-model-en-us-daanzu-20200905-lgraph](https://alphacephei.com/vosk/models/vosk-model-en-us-daanzu-20200905-lgraph.zip)
         - ~~High RAM usage [vosk-model-en-us-0.22](https://alphacephei.com/vosk/models/vosk-model-en-us-0.22.zip)~~ (has issue with repeating "the" when nothing is spoken)
        - ~~Low RAM usage [vosk-model-en-us-0.22-lgraph](https://alphacephei.com/vosk/models/vosk-model-en-us-0.22-lgraph.zip)~~ (has issue with repeating "the" when nothing is spoken)
    - After downloading the model you wish to use, extract it and select the your model folder in Speech Provider > Local
![image](https://user-images.githubusercontent.com/101527472/210264680-49285000-214a-4f61-b532-463c73e30f62.png)
    -  known bugs: 
        - If you try using Vosk without having a model in the folder the program will crash, caused by System.AccessViolationException: 'Attempted to read or write protected memory. This is often an indication that other memory is corrupt.'
        - Crashing as also be noticed when stopping listening when using vosk