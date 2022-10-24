# Windows Media Setup (New v0.8.1 or higher)
-  Using the new windows media setup is as easy as flipping a switch. Simply **Enable Windows Media Mode**.
-  If you have another media source such as a browser, simply copy the name from the log and add it to the **Approved Media Source List** separated by commas.
- Turn on **Update on Output Interval** to have the output refresh on the interval that you determine
- You can even Customize the text that appears as you wish 
-  Variables you can add or remove from "Customize Media Output Text" (include them in {})
```
{spotifySymbol}
{title}
{artist}
{source}
```
- Other Variables requires [OSC Listener Setup](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/OSC-Listener)
```
{bpm}
{averageTrackerBattery}
{leftControllerBattery}
{rightControllerBattery}
{averageControllerBattery}
```
Example Customized Media Output Text
```
Vibing to {title} by {artist} on Spotify | Controllers: {averageControllerBattery}% | Trackers: {averageTrackerBattery}%
```

![image](https://user-images.githubusercontent.com/101527472/197611148-df6fb81a-3c07-48e3-a009-e6a159846faa.png)


-  Make sure you turned on OSC from the VRChat radial menu!!!!!!!!!!!!!!!!!!! <br />
![EnableOSC (1)](https://user-images.githubusercontent.com/101527472/189431342-18dfecda-df3b-40c0-be66-6ecb56107543.gif) <br />
(Gif taken from Killfrenzy Avatar Text setup guide) <br />

-  Note: If you did all of this and the Spotify text does not appear then you must go to %appdata%..\LocalLow\VRChat and delete the OSC folder <br />
-  Closing VRChat, deleting the OSC folder then restarting VRChat is the proper order of operations)
![image](https://user-images.githubusercontent.com/101527472/189431265-c3005a90-8f0b-49b9-88b6-3300f4e4a465.png) <br />

# How to setup Spotify Feature (v0.7.9.5 or lower, still applies to newer versions but pictures need to be updated)
-  Go to the Spotify developer dashboard https://developer.spotify.com/dashboard/
-  Create a new app
![image](https://user-images.githubusercontent.com/101527472/189543060-73dce2e7-0539-46d9-8d29-8d95fc582b09.png)

-  Add the correct redirect URI http://localhost:5000/callback
![image](https://user-images.githubusercontent.com/101527472/184249336-b0c075c3-6a71-4b6f-b60b-0bd6ce012af7.png)
![image](https://user-images.githubusercontent.com/101527472/184249358-79ef66c1-890a-46ab-84ea-db3ec70d872f.png)
- Save the changes
- In TTS Voice Wizard **Enable Spotify API Mode**
- You can now copy your **Client ID** into TTS Voice Wizard and click the **Connect Spotify** Button 
    -  The Client ID in this picture will not work unless I were to add your email to the "users and access" tab
![image](https://user-images.githubusercontent.com/101527472/184249500-e217f021-1473-4056-8476-d19cb2e16af8.png)
![image](https://user-images.githubusercontent.com/101527472/197616561-71417189-be96-400e-8fd1-3e444e3ef99a.png)
-  You can then use KAT https://github.com/VRCWizard/TTS-Voice-Wizard#killfrenzy-avatar-text to display the text (shown in the section below) or the new VRChat Chatbox
![image](https://user-images.githubusercontent.com/101527472/184250055-0ce6dbf1-b474-440e-bff6-91c0805059b8.png)
![image](https://user-images.githubusercontent.com/101527472/184250129-65706fdc-ae58-4f32-a4ef-84308c9f4b87.png)

-  Make sure you turned on OSC from the VRChat radial menu!!!!!!!!!!!!!!!!!!! <br />
![EnableOSC (1)](https://user-images.githubusercontent.com/101527472/189431342-18dfecda-df3b-40c0-be66-6ecb56107543.gif) <br />
(Gif taken from Killfrenzy Avatar Text setup guide) <br />

-  Note: If you did all of this and the Spotify text does not appear then you must go to %appdata%..\LocalLow\VRChat and delete the OSC folder <br />
-  Closing VRChat, deleting the OSC folder then restarting VRChat is the proper order of operations
![image](https://user-images.githubusercontent.com/101527472/189431265-c3005a90-8f0b-49b9-88b6-3300f4e4a465.png) <br />

-  If for some reason it still isn't working make sure that the legacy client id is not enabled by mistake
![image](https://user-images.githubusercontent.com/101527472/189435955-82dec49d-fd0c-4e74-b052-1368d907d829.png)




-  Example with VRChat Chatbox ![image](https://user-images.githubusercontent.com/101527472/185652165-31caebd6-75fe-4bfb-be86-092b12b7ceea.png)

-  Example using [Killfrenzy Avtar Text](https://github.com/killfrenzy96/KillFrenzyAvatarText) with Frosty Billboard (avaliable in the discord server "asset showcase" channel) ![image](https://user-images.githubusercontent.com/101527472/189544397-e2784566-7909-4c99-b8b8-3ae721c3c237.png)


- Variables you can add or remove from "Customize Spotify Output Text" (include them in {})
   - spotifySymbol
   - title
   - artist
   - progressMinutes
   - durationMinutes
   - progressHours
   - durationHours
   - Other Variables requires [OSC Listener Setup](https://github.com/VRCWizard/TTS-Voice-Wizard/blob/main/Extra%20Guides/OSC%20Listener%20Setup.md)
       - bpm
       - averageTrackerBattery
       - leftControllerBattery
       - rightControllerBattery
       - averageControllerBattery 
   
![image](https://user-images.githubusercontent.com/101527472/189544304-8ed4c7c9-ff54-4db3-a8fc-a1be0e465247.png)
