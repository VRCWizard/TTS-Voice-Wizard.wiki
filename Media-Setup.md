This feature does not allow you to show your local time, GPU, CPU, RAM or... local temp. Reason being that I believe these outputs have no inherent value to would be onlookers examining your chatbot. However it does allow you to show interactive outputs like current song info, heartrate data, and contact receiver counters.

Note: The ability to show Current Time has been added as a button, although it is not available for continuous output.

# Media Integration Tutorial Video
This [Tutorial Video](https://youtu.be/6-zFSiRFu-A) will show you how to display your 'Now Playing Song' in VRChat.

<a href="https://youtu.be/6-zFSiRFu-A"><img alt="How to display your 'Now Playing Song' in VRChat" src="https://github.com/VRCWizard/TTS-Voice-Wizard/assets/101527472/006011c4-887f-4126-bc3a-50d015580f26"></a>

# Windows Media Mode Setup
1. Using the new windows media setup is as easy as flipping a switch. Navigate to **Addons > Media Integration** and simply **Enable Windows Media Mode**.
2. If you have another media source such as a browser, check mark it in the **Approved Media Source List**.
3. Turn on **Update on Output Interval** to have the output refresh on the interval that you determine

![image](https://user-images.githubusercontent.com/101527472/225781629-77403ada-8f19-407e-8549-d277d2e1792c.png)


Customization
- You can even Customize the text that appears as you wish 
- Variables you can add or remove from "Customize Media Output Text" (include them in {})
```
{spotifySymbol}
{title}
{artist}
{source}
{pause}
{progressMinutes}     (progress and duration may only work with the Spotify Desktop App for windows media mode)
{durationMinutes} 
{progressHours}   
{durationHours}   
{counter#} (# can be a number 1-6 and corresponds to that counter in the VRChat Listener tab)
```
- Other Variables requires [OSC Listener Setup](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/OSC-Listener)
```
{bpm}
{bpmStats} (shows if your heartrate is going up or down)

{averageTrackerBattery}
{leftControllerBattery}
{rightControllerBattery}
{averageControllerBattery}


{TCharge} //  lightning bolt emoji if tracker is charging
{RCharge}  //  lightning bolt emoji if right controller charging
{LCharge}  // lightning bolt emoji if left controller charging 
{AVGCharge}  // lightning bolt emoji if either controller avg charging 

```
Example Customized Media Output Text
```
Vibing to {title} by {artist} on Spotify | Controllers: {averageControllerBattery}% | Trackers: {averageTrackerBattery}%
```

### Displaying Text in VRChat
Take a look at [Text Setup](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Text-Setup) for text output options and troubleshooting suggestions.

# Spotify API Mode Setup
1. This method takes  bit longer to setup. You don't have to set up both methods. Windows Media Mode can be used with Spotify too.
2.  Go to the Spotify developer dashboard https://developer.spotify.com/dashboard/
3.  Create a new app
![image](https://user-images.githubusercontent.com/101527472/189543060-73dce2e7-0539-46d9-8d29-8d95fc582b09.png)

4. Add the correct redirect URI http://localhost:5000/callback
![image](https://user-images.githubusercontent.com/101527472/184249336-b0c075c3-6a71-4b6f-b60b-0bd6ce012af7.png)
![image](https://user-images.githubusercontent.com/101527472/184249358-79ef66c1-890a-46ab-84ea-db3ec70d872f.png)
5. Save the changes
6. In TTS Voice Wizard Navigate to **Addons > Media Integration** and **Enable Spotify API Mode**
7. You can now copy your **Client ID** into TTS Voice Wizard and click the **Connect Spotify** Button 
8. YOU MAY HAVE TO RESTART THE APP AFTER CONNECTING SPOTIFY FOR THE FIRST TIME.
    -  The Client ID in this picture will not work unless I were to add your email to the "users and access" tab
![image](https://user-images.githubusercontent.com/101527472/184249500-e217f021-1473-4056-8476-d19cb2e16af8.png)
![image](https://user-images.githubusercontent.com/101527472/197616561-71417189-be96-400e-8fd1-3e444e3ef99a.png)

- Variables you can add or remove from "Customize Media Output Text" (include them in {})
```
{spotifySymbol}
{title}
{artist}
{progressMinutes}
{durationMinutes}
{progressHours}
{durationHours}
{pause}
{spotifyVolume}
{album}
{counter#} (# can be a number 1-6 and corresponds to that counter in the VRChat Listener tab)
```
- Other Variables requires [OSC Listener Setup](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/OSC-Listener)
```
{bpm}
{bpmStats} (shows if your heartrate is going up or down)
{averageTrackerBattery}
{leftControllerBattery}
{rightControllerBattery}
{averageControllerBattery}

{TCharge} //  lightning bolt emoji if tracker is charging
{RCharge}  //  lightning bolt emoji if right controller charging
{LCharge}  // lightning bolt emoji if left controller charging 
{AVGCharge}  // lightning bolt emoji if either controller avg charging 

```
Example Customized Media Output Text
```
Listening to {title} - {artist} {progressMinutes}/{durationMinutes} on Spotify
```
   
![image](https://user-images.githubusercontent.com/101527472/189544304-8ed4c7c9-ff54-4db3-a8fc-a1be0e465247.png)

### Displaying Text in VRChat
Take a look at [Text Setup](https://github.com/VRCWizard/TTS-Voice-Wizard/wiki/Text-Setup) for text output options and troubleshooting suggestions.

### VRChat Example Photos
-  Example with VRChat Chatbox ![image](https://user-images.githubusercontent.com/101527472/185652165-31caebd6-75fe-4bfb-be86-092b12b7ceea.png)

-  Example using [Killfrenzy Avtar Text](https://github.com/killfrenzy96/KillFrenzyAvatarText) with Frosty Billboard (available in the discord server "asset showcase" channel) ![image](https://user-images.githubusercontent.com/101527472/189544397-e2784566-7909-4c99-b8b8-3ae721c3c237.png)
