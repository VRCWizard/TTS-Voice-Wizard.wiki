# Installation


- Download the latest version from [releases](https://github.com/VRCWizard/TTS-Voice-Wizard/releases) (it will be named something like TTSVoiceWizard-vx.x.x.zip, not the source code), unzip/extract the folder and run the .exe file (recommended to use **"latest"** release, not pre-release) <br />


- It may ask you to install the missing framework for .Net upon running the .exe file.<br />
<img src="https://user-images.githubusercontent.com/101527472/161798516-682fba28-e549-40fe-83c3-2f1e0c18fd2f.png" width="500" height="200" /> <br />

- Download and run both the x64 and x86 versions for windows desktop apps.<br />
    - Versions 0.8.0.1 and up require x86 framework for .NET

<img src="https://user-images.githubusercontent.com/101527472/197399995-b96f4605-09c2-4ed4-b94f-8d395f0b0aff.png" width="800" height="400" /> <br />

- If the popup does not appear and the application does not start use this [.Net Runtime Referal Link](https://dotnet.microsoft.com/en-us/download/dotnet/6.0/runtime?utm_source=getdotnetcore&utm_medium=referral)
- Microsoft Edge must be installed for this program to function properly
### Setup Tutorial Video

[![TTS Voice Wizard Setup Tutorial](https://user-images.githubusercontent.com/101527472/188194398-a3fe8745-b582-4319-af38-44363474090a.png)](https://www.youtube.com/watch?v=bGVs2ew08WY "TTS Voice Wizard Setup Tutorial")  <br />
This video just runs through most of the instructions for basic setup and speech setup.

# Speech to Text and TTS

### Azure (Recommended)
-  [Setup Speech to Text and TTS with Microsoft Azure (Recommended)](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Azure-Speech-Service) <br />
    - all steps explained in the [setup guide video](https://www.youtube.com/watch?v=bGVs2ew08WY)


### System Speech
- If you don't want to setup / use the Azure Cognitive Speech Services you can use your windows build in speech to text and text to speech engine. <br />
- What's the difference you may ask?
    -  Azure can cost money if used too often but is just fine and can be used completely free for most moderate users (information about avoiding azure charges can be found in the Azure guide above as well as pinned in the announcements section of the discord server)
    -  Azure has better TTS voices and Speech recognition ability as demonstrated in the video above

-  [Setup Speech to Text and TTS using Windows built in System Speech](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/System-Speech) <br />

### Web Captioner (Recommended Azure Alternative) 
-  [Setup Speech to Text with Web Captioner](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Web-Captioner) <br />
-  Note that you will have to use a separate option for TTS such as Azure, System Speech or FonixTalk

### Vosk (Testing)
- New STT method "Vosk"
    - Vosk has been added for testing purposes. I have never been able to get Vosk to recognize very well, if you have good results/ know how to get good results let me know
    - Download models (here)[https://alphacephei.com/vosk/models] 
    - Recommended models:
        - Best / High Ram usage [vosk-model-en-us-0.22](https://alphacephei.com/vosk/models/vosk-model-en-us-0.22.zip)
        - Average  [vosk-model-en-us-daanzu-20200905](https://alphacephei.com/vosk/models/vosk-model-en-us-daanzu-20200905.zip)
        - Weakest / Low RAM usage [vosk-model-en-us-0.22-lgraph](https://alphacephei.com/vosk/models/vosk-model-en-us-0.22-lgraph.zip)
    - Add the files from the chosen model to the "model" folder 
![image](https://user-images.githubusercontent.com/101527472/210154910-eb7ccb67-d78d-4738-86ed-ef8c7ff7d2c8.png)
    -  known bug: If you try using Vosk without having a model in the folder the program will crash, caused by System.AccessViolationException: 'Attempted to read or write protected memory. This is often an indication that other memory is corrupt.'


# Spotify / Windows Media Integration
-  [Spotify integration setup guide](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Media-Setup)
    - Used to display the details of the song you are listening to in text

![image](https://user-images.githubusercontent.com/101527472/189490765-b0ed4d51-ebb9-4368-8083-cb1fadf224ad.png)



