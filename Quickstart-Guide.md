
# Getting Started Video

[![Getting Started with TTS Voice Wizard](https://user-images.githubusercontent.com/101527472/216428051-e7dda4a2-cb5c-48ab-b04f-73dd12bad23a.png)](https://youtu.be/n5nLnacVGu4 "Getting Started with TTS Voice Wizard")  <br />
This video is the quick start guide in video format.


# Installation


1. Download the latest version from [releases](https://github.com/VRCWizard/TTS-Voice-Wizard/releases) 
    - it will be named something like TTSVoiceWizard-v#.#.#-x64.zip (not the source code)
    - It is recommend to download the latest release, not pre-release

<p align="center">
<img src="https://user-images.githubusercontent.com/101527472/222817253-229d06e1-4828-4670-8bdd-e9c0e082eb74.png" /> 
</p>

2. Unzip/extract the files
3. Run the .exe file 


<p align="center">
<img src="https://user-images.githubusercontent.com/101527472/221012891-63903ada-ea00-4aeb-8a2a-60d0945d693a.png" /> 
</p>


4. It may ask you to install the missing framework for .Net upon running the .exe file
    - If the popup does not appear and the application does not start use this [.Net Runtime Referral Link](https://dotnet.microsoft.com/en-us/download/dotnet/6.0/runtime?utm_source=getdotnetcore&utm_medium=referral) and it is very important that you download the **x64 version FOR DESKTOP** APPS 

<p align="center">
<img src="https://user-images.githubusercontent.com/101527472/222062508-987f5a54-685a-4d0c-b2be-395971d3bdd5.png" width="500" height="250" /> <br />
</p>





5. It may ask you to install the missing framework for Microsoft.AspNetCore.App upon running the .exe file again
    - If the popup does not appear and the application does not start use this [Microsoft.AspNetCore.App Download Link](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-6.0.14-windows-x64-installer?cid=getdotnetcore)
    - If this popup continues appearing even after downloading and installing AspNetCore then you may have to download the [Moonbase voice dependencies](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Moonbase-TTS). In most cases this shouldn't be required to start the program.

<p align="center">
<img src="https://user-images.githubusercontent.com/101527472/222064815-4d65cc01-9226-47d2-b7ab-38cf19296320.png" width="500" height="250" /> <br />
</p>




# Speech to Text and TTS
- Convert Speech to Text to send through OSC (to VRChat or anywhere else)
- Text to Speech
- Do Speech to Text which is then converted to Text to Speech


## Playing Audio Through Your Microphone
1. First, you will need to [download and set up a virtual cable](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Virtual-Cable)
2. You will then need to change TTS Voice Wizard's **output device**  to the **virtual cable** allowing you to play the System Speech TTS through your microphone.
3. Consequently your microphone in other application like VRChat, Discord, Overwatch etc. would be the Virtual Cable.


## 🎙️ Speech Recognition Methods
- Change the speech to text method from Settings > Audio > Speech to Text

<p align="center">
  <img  src="https://user-images.githubusercontent.com/101527472/219900481-b932ca37-4f67-441f-9ac5-cde7b27883ab.png">
</p>

- Each of these methods require some sort of setup (except system speech). Click the name of the Speech-to-Text method to take you to its respective wiki page for more information.


| Speech-to-Text Method  | Description | Free Pricing |
| ------------- | ------------- | ------------- |
| [System Speech](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/System-Speech) | This method is the default and has the **worst recognition quality**. Although it can improved with [training](https://www.thewindowsclub.com/windows-speech-recognition-voice-training) and [editing the speech dictionary](https://www.tenforums.com/tutorials/120879-add-delete-prevent-edit-speech-dictionary-words-windows-10-a.html)  | Unlimited |
| [Azure](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Azure-Speech-Service) | Great recognition quality without needing to sacrifice computational resources. Built in Translations | **5 speech recognition hours + 5 speech translation hours**. This is actually much more than it seems when not using continuous recognition. (yes you can for example translate from English to English after your recognition hours run out for 10 total hours.) |
| [Vosk](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Vosk) | Ok recognition quality at the cost of computational resources (CPU and RAM). Can have **higher recognition quality than Web Captioner** depending on model used. (does not work on x86 version) | Unlimited  |
| [Web Captioner](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Web-Captioner) | Ok recognition quality using "Web Speech API" through Web Captioner. Only available on Google Chrome. Multi-Language support. | Unlimited  |
| [Whisper](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Whisper) | AMAZING recognition quality at the cost of computational resources (GPU and RAM). Can have **higher recognition accuracy than Azure** depending on model used. (Experimental implementation) (does not work on x86 version) | Unlimited |


## 🔊 TTS Methods

- Change and use various TTS methods from the **Text to Speech Tab**

<p align="center">
  <img src="https://user-images.githubusercontent.com/101527472/221025655-874ca475-17d0-4078-8653-7e7e8c7f57a4.png">
</p>

- Some of these methods require some sort of setup. Click the name of the Text-to-Speech method to take you to its respective wiki page for more information.

| Text-to-Speech Method  | Description | Free Character Pricing |
| ------------- | ------------- | ------------- |
| System Speech  | This is the default. It used voices from the voice packages you have installed on your windows system. Any SAPI5 voices you install on your system should work. For example here is a repo to get great quality Anime Voices for SAPI5: [shigobu/SAPIForVOICEVOX](https://github.com/shigobu/SAPIForVOICEVOX)<br>  Windows XP Voices (including Microsoft Sam) for SAPI5: [Get WinXP_TTS_Voice_v1.3](https://wink.messengergeek.com/t/guys-i-have-the-sapi5-ttsapp-with-microsoft-sam-downloads/19887) | Unlimited |
| [Azure (Recommended)](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Azure-Speech-Service)  | Realistic TTS Voices accessible via API  | 500k characters for free a month **FOREVER** |
| [Amazon Polly](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Amazon-Polly)  | Realistic TTS Voices accessible via API. These voices are iconically used by many TTS VTubers | 5mill characters (1mill for neural voices) for free each month for the **first 12 months** |
| TikTok  | Voices accessible for free via the TikTok API (made possible by [Weilbyte's Tiktok TTS](https://weilbyte.github.io/tiktok-tts/) endpoint). Best option if you are looking for high fidelity TTS voices to use without limits  |  Unlimited  |
| [Moonbase](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Moonbase-TTS)  | Moonbase Alpha style voices (renamed from FonixTalk to Moonbase in update v1.0.3, no longer required x86 version of TTS Voice Wizard). Made possible by [whatsecretproject/SharpTalk](https://github.com/whatsecretproject/SharpTalk) a C# wrapper for FonixTalk the successor to DecTalk | Unlimited |
| [Glados](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Glados-TTS)  | Glados Voice (requires using Terminal commands to setup) |  Unlimited |
| [Eleven Labs](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/ElevenLabs-TTS)  | Realistic TTS Voices accessible via API. You can also use any voices you clone in TTS Voice Wizard. (expensive pricing and privacy issues)  |   10k for free a month :( |


## How to get Text in VRChat
-  [Text for VRChat Setup Guide](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Text-Setup)
- Checkout the [troubleshooting info](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Text-Setup#troubleshooting) before asking for help with "text not showing in VRChat".

## Can I set hotkey on my VR controllers or mouse for Speech to Text?
- This feature is not available as apart of this ATM but you can use this handy program! <br />
    - [App to bind key combinations to your VR controller](https://github.com/BOLL7708/OpenVR2Key) <br />
    - [App to bind key combinations to your mouse](https://www.youtube.com/watch?v=yAnf3rSjxVo)
- Make sure TTSVoiceWizard is not running then set a button to "ctrl + g" (the default key bind) 
    - Close TTS Voice Wizard before doing this, if it is running it will steal the input




# Spotify / Windows Media Integration for VRChat
-  [Media integration setup guide](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Media-Setup)
    - Used to display the details of the song you are listening to in text


<p align="center">
  <img src="https://user-images.githubusercontent.com/101527472/189490765-b0ed4d51-ebb9-4368-8083-cb1fadf224ad.png">
</p>


# OBS Text for Streaming and Recording Videos
- Turn on OBS Text in the settings tab of TTS Voice Wizard 

![image](https://user-images.githubusercontent.com/101527472/227837089-77442f66-ca9b-4c81-a756-7eb3299a548e.png)

- Go to OBS, create a text source then tick "Read from file" then select "TextOut/OBSText.txt" located in the TTS Voice Wizard download folder.
    - Note that this feature will not work if you disable outputting transcript to log

<p align="center">
  <img  src="https://user-images.githubusercontent.com/101527472/213609633-90624707-c358-43a5-8169-08783c7f5fb2.png">
</p>





