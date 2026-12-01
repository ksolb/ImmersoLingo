## ImersoLingo
A virtual reality app for Meta Quest 3 that teaches conversational Spanish through immersive, real-world scenarios. Instead of flashcards, learners walk into a Spanish-speaking café, marketplace, or train station and hold conversations with NPCs, answering by voice or by pointing at response buttons. Everything runs fully offline on the headset.

**CIS 4914 Senior Project: University of Florida, Fall 2026**

Team: Joshua Mangalam, Kyle McInerney Solberg, Charlton Atkins


## Features

- **Scenes:** Main Menu, Café, Marketplace, Train Station
- **NPC conversations:** branching Spanish dialogue trees with response buttons
- **Offline Spanish voice input:** say a response out loud to select it (Vosk speech recognition)
- **Hint / Back:** *Pista* shows an English translation; *Regresar* goes back a line
- **Pause menu:** opened with the controller menu button
- **Comfort-focused:** teleport locomotion and a low-poly art style for smooth standalone performance

 ## Install the prebuilt APK

1. Download `ImmersoLingo.apk` from the latest Release.
2. Enable Developer Mode on the Quest 3.
3. Connect the headset to a PC by USB-C and allow USB debugging in the headset.
4. Install with Meta Quest Developer Hub (drag the APK onto the device) or with ADB:
   ```
   adb install ImmersoLingo.apk
   ```
5. In the headset, open **App Library → Unknown Sources → ImmersoLingo**.

## Build from source

**Requirements**
- Unity **6000.3.18f1** with **Android Build Support**
- Git
- Meta Quest 3 with Developer Mode enabled

**Steps**
1. Clone the repo and open the folder in Unity Hub:
   ```
   git clone https://github.com/ksolb/ImmersoLingo.git
   ```
2. **File → Build Profiles** → select **Android** → **Switch Platform**.
3. Confirm **Project Settings → XR Plug-in Management → OpenXR** is enabled for Android with the Meta Quest feature group.
4. Make sure **MainMenu** is the first scene in the build's scene list.
5. Connect the Quest 3, pick it as the **Run Device**, and click **Build And Run**.


## Credits

- Character models: [Quaternius](https://quaternius.com) (CC0)
- Environment kits: [Kenney](https://kenney.nl) (CC0)
- Textures: [ambientCG](https://ambientcg.com) (CC0)
- Speech recognition: [Vosk](https://alphacephei.com/vosk) by Alpha Cephei
- Fonts: Lobster and Pacifico (SIL Open Font License)
