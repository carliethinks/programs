# Voicemeeter BANANA Advanced Mixer
Voicemeeter Banana gives you more inputs, outputs, mix buses, and built-in recording/EQ features than the standard Voicemeeter mixer.
So depending on how many physical inputs and outputs you need to support and depending on how many virtual inputs and outputs you need to support, you can choose the Voicemeeter installation that fits your requirements.  
[User Manual](https://vb-audio.com/Voicemeeter/VoicemeeterBanana_UserManual.pdf) 

## Windows Sound Configuration
1. Press <kbd>Win</kbd> + <kbd>R</kbd> on your keyboard to open the **Run** dialog.
2. `mmsys.cpl` for sound control panel

##### Sound Playback Devices 
![Default Playback Device](https://github.com/carliethinks/programs/blob/main/bin/PlaybackDefaultDevice.png)

![Default Communication Device](https://github.com/carliethinks/programs/blob/main/bin/PlaybackCommunicationDevice.png)

___
##### Sound Recording Devices
![Default Recording Device](https://github.com/carliethinks/programs/blob/main/bin/RecordingDefaultDevice.png))

>[!tip]
> For recording, you may also need to also add for your headphones hardware as Default Communication Device
>
# UXUI 

### Channel Configuration
| Channel | Name | Device / Input | Bus |
|---|---|---|---|
| Microphone | Stereo Input 1 | Microphone (Yeti Nano) | B1 |
| Stereo Input 2 | Stereo Input 2 | Select Input Device | N/A |
| Stereo Input 3 | Stereo Input 3 | Select Input Device | N/A |
| Virtual Input | Renamed to Desktop | Voicemeeter Input | A1 |
| Virtual Input | Renamed to Discord | Voicemeeter AUX Input | A1 |
| Hardware Output | A1 | Headphones (ULT WEAR) | NO BUSES |

### Channel Buses
These are Voicemeeter's audio output buses, where each input has them. They control where your audio gets sent. The A buttons are for physical audio devices, while the B buttons send audio to virtual devices that other programs can use.  

| BUS | Physical Audio Outputs|
| --- | ------------------------------------------------------- |
| A1  | Your Headphones                            |
| A2  | Speakers (Optional)                                                        |
| A3  | Another Input (Optional)                                                        |
| B1  | Main Microphone
| B2  | Optional Second mix or application                                                        | 

>[!tip]
A1, A2, A3 = Where you LISTEN.  
B1, B2 = What other PROGRAMS RECEIVE.

For example, your game audio could go to A1 so you hear it, while B1 sends it to Discord or OBS so other's can hear it. You could easily route desktop audio to discord by selecting B1 under your desktop virtual input.


# Carlie's Showcase 

![VoiceMeeterCarlie](https://github.com/carliethinks/misc/blob/main/showcase/VoiceMeeterCarlie.png)

