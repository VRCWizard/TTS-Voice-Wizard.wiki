Glados TTS is a python script that locally runs in the background that TTS Voice Wizard makes get requests to for a base64 string of audio.

Detailed information and instructions not created yet, although power users should be able to set it up from here with few additional instructions: https://github.com/VRCWizard/glados-tts-voice-wizard

### Troubleshooting
```
No module named 'torch'
```
torch is not compatible with the latest version of python (3.11) you must use an older version of python, the recommended version is [python 3.7.9](https://www.python.org/downloads/release/python-379/).