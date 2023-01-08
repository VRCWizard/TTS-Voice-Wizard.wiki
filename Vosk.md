- New STT method "Vosk"
    - Download models [here](https://alphacephei.com/vosk/models)
    - Recommended models:
        - Best / High Ram usage [vosk-model-en-us-0.22](https://alphacephei.com/vosk/models/vosk-model-en-us-0.22.zip)
        - Average  [vosk-model-en-us-daanzu-20200905](https://alphacephei.com/vosk/models/vosk-model-en-us-daanzu-20200905.zip)
        - Weakest / Low RAM usage [vosk-model-en-us-0.22-lgraph](https://alphacephei.com/vosk/models/vosk-model-en-us-0.22-lgraph.zip)
    - After downloading the model you wish to use, extract it and select the your model folder in vosk settings
![image](https://user-images.githubusercontent.com/101527472/210264680-49285000-214a-4f61-b532-463c73e30f62.png)
    -  known bug: If you try using Vosk without having a model in the folder the program will crash, caused by System.AccessViolationException: 'Attempted to read or write protected memory. This is often an indication that other memory is corrupt.'