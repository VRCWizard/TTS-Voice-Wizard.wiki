# Installation


- Download the latest version from [releases](https://github.com/VRCWizard/TTS-Voice-Wizard/releases) (it will be named something like TTSVoiceWizard-vx.x.x.zip, not the source code), unzip/extract the folder and run the .exe file (recommended to use **"latest"** release, not pre-release) <br />


- It may ask you to install the missing framework for .Net upon running the .exe file.<br />
<img src="https://user-images.githubusercontent.com/101527472/161798516-682fba28-e549-40fe-83c3-2f1e0c18fd2f.png" width="500" height="200" /> <br />

- Download and run both the x64 and x86 versions for windows desktop apps.<br />
<img src="https://user-images.githubusercontent.com/101527472/197399995-b96f4605-09c2-4ed4-b94f-8d395f0b0aff.png" width="800" height="400" /> <br />

- If the popup does not appear and the application does not start use this [.Net Runtime Referal Link](https://dotnet.microsoft.com/en-us/download/dotnet/6.0/runtime?utm_source=getdotnetcore&utm_medium=referral)
- Microsoft Edge must be installed for this program to function properly
### Setup Tutorial Video

[![TTS Voice Wizard Setup Tutorial](https://user-images.githubusercontent.com/101527472/188194398-a3fe8745-b582-4319-af38-44363474090a.png)](https://www.youtube.com/watch?v=bGVs2ew08WY "TTS Voice Wizard Setup Tutorial")  <br />
This video just runs through most of the instructions for basic setup and speech setup.

# Speech to Text and TTS
- Convert Speech to Text to send through OSC (to VRChat or anywhere else)
- Text to Speech
- Do Speech to Text which is then converted to Text to Speech


## Playing Audio through your microphone
- First, you will need to [download and set up a virtual cable](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Virtual-Cable)
- You will then need to change TTS Voice Wizard's **output device**  to the **virtual cable** allowing you to play the System Speech TTS through your microphone.
- Consequently your microphone in other application like VRChat, Discord, Overwatch etc. would be the Virtual Cable.


## 🎙️ Speech Recognition Methods
- Change the speech to text method from Settings > Audio > Speech to Text
- Each of these methods except system speech require some sort of setup (except system speech). Click the name of the Speech-to-Text Method to take you to its respective wiki page for more information.
![image](https://user-images.githubusercontent.com/101527472/219900481-b932ca37-4f67-441f-9ac5-cde7b27883ab.png)


| Speech-to-Text Method  | Description | Free Pricing |
| ------------- | ------------- | ------------- |
| [System Speech](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/System-Speech) | This method is the default and has the **worst recognition quality**. Although it can improved with [training](https://www.thewindowsclub.com/windows-speech-recognition-voice-training) and [editing the speech dictionary](https://www.tenforums.com/tutorials/120879-add-delete-prevent-edit-speech-dictionary-words-windows-10-a.html)  | Unlimited |
| [Azure](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Azure-Speech-Service) | Great recognition quality without needing to sacrifice computational resources. Built in Translations | **5 speech recognition hours + 5 speech translation hours**. This is actually much more than it seems when not using continuous recognition. (yes you can for example translate from English to English after your recognition hours run out for 10 total hours.) |
| [Vosk](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Vosk) | Ok recognition quality at the cost of computational resources (CPU and RAM). Can have **higher recognition quality than Web Captioner** depending on model used. | Unlimited  |
| [Web Captioner](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Web-Captioner) | Ok recognition quality using "Web Speech API" through Web Captioner. Only available on Google Chrome. Multi-Language support. | Unlimited  |
| [Whisper](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Whisper) | AMAZING recognition quality at the cost of computational resources (GPU and RAM). Can have **higher recognition accuracy than Azure** depending on model used. | Unlimited |


## 🔊 TTS Methods

| Text-to-Speech Method  | Description | Free Character Pricing |
| ------------- | ------------- | ------------- |
| System Speech  | This is the default. It used voices from the voice packages you have installed on your windows system.  | Unlimited |
| [Azure (Recommended)](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Azure-Speech-Service)  | Realistic TTS Voices accessible via API  | 500k characters for free a month **FOREVER** |
| [Amazon Polly](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Amazon-Polly)  | Realistic TTS Voices accessible via API. These voices are iconically used by many TTS VTubers | 5mill characters (1mill for neural voices) for free each month for the **first 12 months** |
| TikTok  | Voices accessible for free via the TikTok API (made possible by Weilbyte's Tiktok TTS endpoint). Best option if you are looking for high fidelity TTS voices to use without limits  |  Unlimited  |
| FonixTalk  | Moonbase Alpha style voices only available with x86 version  | Unlimited |
| [Glados](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Glados-TTS)  | Glados Voice (requires using Terminal commands to setup) |  Unlimited |
| [Eleven Labs](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/ElevenLabs-TTS)  | Realistic TTS Voices accessible via API. You can also use any voices you clone in TTS Voice Wizard. (expensive pricing and privacy issues)  |   10k for free a month :( |


## How to get Text in VRChat
-  [Text for VRChat Setup Guide](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Text-Setup)
- Checkout the [troubleshooting info](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Text-Setup#troubleshooting) before asking for help with "text not showing in VRChat".

## Can I set hotkey on my VR controllers or mouse for Speech to Text?
- This feature is not available as apart of this ATM but you can use this handy program! <br />
    - [App to bind key combinations to your VR controller](https://github.com/BOLL7708/OpenVR2Key) <br />
    - [App to bind key combinations to your mouse](https://www.youtube.com/watch?v=yAnf3rSjxVo)
- Make sure TTSVoiceWizard is not running then set a button to "ctrl + g" (if app is running it will steal the input)<br />




# Spotify / Windows Media Integration for VRChat
-  [Media integration setup guide](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Media-Setup)
    - Used to display the details of the song you are listening to in text

![image](https://user-images.githubusercontent.com/101527472/189490765-b0ed4d51-ebb9-4368-8083-cb1fadf224ad.png)

# OBS Text for Streaming and Recording Videos
- Go to OBS, create a text source then tick "Read from file" then select "TextOut/OBSText.txt" located in the TTS Voice Wizard download folder.
    - Note that this feature will not work if you disable outputting transcript to log

![image](https://user-images.githubusercontent.com/101527472/213609633-90624707-c358-43a5-8169-08783c7f5fb2.png)




