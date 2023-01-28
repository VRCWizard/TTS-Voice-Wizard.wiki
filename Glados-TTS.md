Glados TTS is a python script that locally runs in the background that TTS Voice Wizard makes get requests to for a base64 string of audio.

Detailed information and instructions not created yet, although power users should be able to set it up from here with few additional instructions: https://github.com/VRCWizard/glados-tts-voice-wizard

### Troubleshooting
#### incorrect version of python
```
No module named 'torch'
```
torch is not compatible with the latest version of python (3.11) you must use an older version of python, the recommended version is [python 3.7.9](https://www.python.org/downloads/release/python-379/).

#### set system variables

![image](https://user-images.githubusercontent.com/101527472/215292673-12614f16-0029-4bb5-9f44-83545d6816d4.png)

https://github.com/bootphon/phonemizer/issues/44#issuecomment-1289399250