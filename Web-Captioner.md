#### How to use Web Captioner for speech to text
- Connect Web Captioner Webhook in TTS Voice Wizard <br/>
**---SETTINGS HAVE BEEN MOVED TO THE NEW AUDIO SETTINGS TAB---**
![image](https://user-images.githubusercontent.com/101527472/207153296-dd15fc6d-fb8f-4fd6-87d3-1d4b0a6fd68e.png)


-  Go to https://webcaptioner.com/captioner 
-  Settings (bottom right) > Channels > Webhook
-  Set 'http://localhost:8080/' as the Webhook URL and experiment with different chunking values (I recommend a large value so it only sends when you finish talking). 
-  Now you're all set to click 'Start Captioning' in Web Captioner
-  Note that you will have to use a separate option for TTS such as Azure, System Speech, Tiktok or FonixTalk
    - You must enable **Allow TTS with Web Captioner** for this to work

![image](https://user-images.githubusercontent.com/101527472/191544136-ef6d895e-4605-4b73-8362-7ba507e045c6.png)
