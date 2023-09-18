# VoiceWizardPro

The VoiceWizardPro API allows you to access **Microsoft Azure**, **Amazon Polly**, **Google Cloud**, and **IBM Watson** voices without the need to create and manage multiple accounts. By choosing a tier and becoming a member on https://ko-fi.com/ttsvoicewizard/tiers, you will receive an allotted amount of TTS and Translation characters that refresh monthly.

Speech-to-Text or speech recognition with DeepGram has recently been added to Pro.

### You can subscribe to Voice Wizard Pro via [Kofi](https://ko-fi.com/ttsvoicewizard/tiers) or [Patreon](https://www.patreon.com/ttsvoicewizard)

### Tiers
Here is the break down of the tiers available at https://ko-fi.com/ttsvoicewizard/tiers
| Tier  | Price Per Month | TTS Characters Per Month | Translation Character Per Month |Speech Recognition Hours (DeepGram) | Rate Limiting |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Acolyte | $3 | 100,000 | 50,000 | 1 | moderate |  
| Magician | $5 | 250,000 | 50,000 | 3 | moderate |
| Enchanter | $6 | 0 | 500,000 | 3 | moderate |
| Witch | $10 | 500,000 | 100,000 | 5 | moderate |
| Sorcerer| $15 |  500,000 | 500,000 | 10 | moderate |
| Warlock | $18 | 1,000,000 | 100,000 | 10 |  low |
| Wizard | $20 | 750,000 | 500,000 | 15 | low |
| Archmage| $50 |  2,000,000 | 1,000,000 | 25 | low |
| Deity | $100 | 4,000,000 | 2,000,000 | 50 | low |

### [Supported Languages](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Supported-Languages)

### Pro Changelog

#### 5/16/2023 Announcement
- I have permanently "discounted" using Amazon Polly and Google voices with pro. Basically your TTS Characters used is about 1/3 as much. So if you typed a 3 letter word you would only increase your usage by 1. (It's rounded so 4 letter word = 1 usage, 5 letter word = 2 usage)

- Azure (and IBM Watson) voices are still 1 to 1.

- So you could use about 3 times as many characters if you are using Amazon Polly or Google for TTS.

#### 5/23/2023 Announcement
- All Tiers now have some translation characters

#### 6/2/2023 Announcement
- DeepGram Speech Recognition added to Pro (pre-release)

#### 7/7/2023
- Support added for TTS Voices from IBM Watson

#### 9/8/2023 Announcement
- Support added for for 40 new languages
- Tiers above Acolyte now have 1000 max characters per request (Acolyte still has 300 per request)

# How to get API Key

1. Become Member on the Kofi: https://ko-fi.com/ttsvoicewizard/tiers
2. Link your Discord to Kofi and join the Discord Server
    - If you did not receive your discord role automatically please check out this [article on collecting discord benefits](https://help.ko-fi.com/hc/en-us/articles/8664701197073-How-Do-I-Join-a-Creator-s-Discord-Server-)
3. Navigate to the ```#get-api-key-beta``` channel in Discord
   - To get a key for the first time type: ```/create-key```
   - To refresh your key type: ```/refresh-key```
4. Your key will be DM'ed to you by the Official TTS Voice Wizard Bot in Discord

# Where do I put the API Key?
1. In TTS Voice Wizard navigate to Speech Provider > VoiceWizard Pro

<p align="center">
<img src="https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/4dff2875-f7c2-4300-bbb5-aa3b79dc78ba" width="500" height="350" /> <br />
</p>

2. Make sure "Use Voice Wizard Pro Key" is enabled and copy and paste your key from the discord DM to the "Voice Wizard Pro Key" text field

3. You can now choose whether to use the Pro Key for Azure, Amazon Polly and Translations. (It will automatically be used for Google Cloud voices since those are VoiceWizardPro Only)

<p align="center">
<img src="https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/5d992744-91cd-4895-b166-8719983e845a" width="500" height="350" /> <br />
</p>




# Using Voice Wizard Pro
- You can select the voice you wish to use from the "Text to Speech" Tab under "Voice Customization Options:

<p align="center">
<img src="https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/ec1be6c4-2c66-4e5c-ba0f-6f4d63d39668" width="500" height="350" /> <br />
</p>


## DeepGram Recognition
- Select Deepgram (Pro Only) from Settings > Audio 

![image](https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/d007ce38-0680-49d8-93f7-a593d4d86756)

- Go to the Speech Provider > Voice Wizard Pro and scroll down to DeepGram Recogntion.

![image](https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/dfde059b-3a60-4017-b358-e04d03e8d84a)

### Adjusting Settings

#### Silence Threshold 
- Click you're speech to text hotkey (Ctrl + G) by default to activate speech recognition while in this tab.
- Monitor The dial

![image](https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/8358977d-da90-4ba8-8e13-ef221cfe578a)

- If the **needle seems to ignore your voice** then your environment is really quiet and you need to more the slider to the left towards **silent**.

![image](https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/e000ed05-9841-4eb0-b0b7-fc3c290969c3)

- If needle seems to **think you're talking when you aren't** you have a loud environment and you need to move the slider to the right towards **loud**. 

![image](https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/aed02ad4-c7c4-4035-9eed-48195c2ad7ee)


#### Audio Duration
- Minimum Audio Duration is the shortest duration a audio clip can have in seconds
- Maximum audio duration is the longest duration an audio clip can have with a soft cap of 25 seconds and a hard cap in the API of 30 seconds.




