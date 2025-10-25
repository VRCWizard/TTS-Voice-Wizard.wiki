# How to get your TikTok API URL and SessionID
1. Download TTS Voice Wizard version v1.7.4.1 or later

1. Some of the steps here can only be done with [FireFox](https://www.mozilla.org/en-US/firefox/new/), if you do not already have FireFox please install it before continuing.
2. Log in to the [TikTok Web App](https://tiktok.com/). You will need to be logged in, if you do not have an account then create one.
3. Install the [Cookie Editor](https://cookie-editor.cgagnier.ca/) extension for FireFox.

### Finding your API URL
4. Open the extension, on TikTok while logged in, and look for `store-idc`. (The `store-idc` value will only appear on FireFox).
5. The value for store-idc is the region that you're connected to. You will need this to figure out your TikTok API URL.
![image](https://github.com/user-attachments/assets/7d53201f-8e4e-4faf-b16b-c3357f4a8ed6)
- Here is a list of common urls
```https://api16-normal-c-useast1a.tiktokv.com/media/api/text/speech/invoke/
https://api16-core-c-useast1a.tiktokv.com/media/api/text/speech/invoke/
https://api16-normal-useast5.us.tiktokv.com/media/api/text/speech/invoke/
https://api16-core.tiktokv.com/media/api/text/speech/invoke/
https://api16-core-useast5.us.tiktokv.com/media/api/text/speech/invoke/
https://api19-core-c-useast1a.tiktokv.com/media/api/text/speech/invoke/
https://api-core.tiktokv.com/media/api/text/speech/invoke/
https://api-normal.tiktokv.com/media/api/text/speech/invoke/
https://api19-normal-c-useast1a.tiktokv.com/media/api/text/speech/invoke/
https://api16-core-c-alisg.tiktokv.com/media/api/text/speech/invoke/
https://api16-normal-c-alisg.tiktokv.com/media/api/text/speech/invoke/
https://api22-core-c-alisg.tiktokv.com/media/api/text/speech/invoke/
https://api16-normal-c-useast2a.tiktokv.com/media/api/text/speech/invoke/
```
- Based on my value for `store-idc` which is "useast5" we can deduce that from the list above my URL is either `https://api16-core-useast5.us.tiktokv.com/media/api/text/speech/invoke/` or `https://api16-normal-useast5.us.tiktokv.com/media/api/text/speech/invoke/`. After trying both URLs we can see that the one with "core" gives an error and our url is `https://api16-normal-useast5.us.tiktokv.com/media/api/text/speech/invoke/`.
6. We can copy the URL from above and in TTS Voice Wizard navigate to **Speech Provider > Local > TikTok TTS** and paste the value in the API URL text field.
![image](https://github.com/user-attachments/assets/0f464160-9653-42e8-8d5d-917ea4a59ef7)

### Finding your SessionID
7. Open the extension and look for `sessionid`

![image](https://github.com/user-attachments/assets/13578090-844b-47ed-8d3b-4efb8697cc6b)

8. Copy the value and in TTS Voice Wizard navigate to **Speech Provider > Local > TikTok TTS** and paste the value in the SessionID text field.

![image](https://github.com/user-attachments/assets/a5fa91c2-d9b0-427f-a065-3fdcdc667ab4)

9. Enable "Use your own Session ID
<img width="840" height="275" alt="image" src="https://github.com/user-attachments/assets/5015f7e1-a27b-4066-b576-5f7f4d7c10da" />



10. If you are still getting an error message than either your sessionID is incorrect/expired or the selected API URL isn't correct and you will need to try a different one. Post in the Discord help channel for assistance.