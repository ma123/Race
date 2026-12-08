# Drawing Road

A 2D physics puzzle game for Android, made in Unity. Draw a road with your finger and the car drives along it. Get it to the finish without falling, avoid obstacles, and watch your ink: you only have so much.

The game was published on Google Play as [Drawing Road](https://play.google.com/store/apps/details?id=sk.ag.drawingroad) (`sk.ag.drawingroad`). It was our first game, made by two computer-science students at Matej Bel University in Banská Bystrica in our free time.

<p align="center">
  <img src="Assets/Kampan/ScreenshotsV120/Screenshot_2017-04-15-00-52-33-816.jpeg" width="32%" alt="Main menu" />
  <img src="Assets/Kampan/ScreenshotsV120/Screenshot_2017-04-15-00-53-03-857.jpeg" width="32%" alt="Drawing a road in Greenland" />
  <img src="Assets/Kampan/ScreenshotsV120/Screenshot_2017-04-15-15-05-42-777.jpeg" width="32%" alt="A car driving through Cityland" />
</p>

## Gameplay

- **Draw the road.** Touch and drag to draw a line; it becomes solid ground that the car drives on. Drawing uses ink from the bar at the top left.
- **Collect on the way.** Coins add to your money. Ink bottles refill the ink bar. Erasers (gum) take ink away.
- **Reach the flag** without the car flipping or falling to finish the level.
- **Three worlds, 15 levels each:** Greenland, Cityland, and Desertland. Worlds and levels unlock as you progress.
- **Challenge mode:** an endless run that measures how far you get. The best distance is saved.
- **Car shop:** spend coins on 11 cars (from the free Polo up to the Army truck at 300 coins), each with different driving behaviour.
- Settings for sound, music, and vibration. Progress is saved on the device.

<p align="center">
  <img src="Assets/Kampan/ScreenshotsV120/Screenshot_2017-04-15-15-03-29-623.jpeg" width="32%" alt="Car shop" />
  <img src="Assets/Kampan/ScreenshotsV120/Screenshot_2017-04-15-15-06-51-616.jpeg" width="32%" alt="Desertland level" />
</p>

## Project

| | |
| --- | --- |
| Engine | Unity 5.6.0f3 |
| Platform | Android |
| Language | C# |
| Services | Google Mobile Ads (interstitials after levels), Firebase Analytics |

```text
Assets/
├── Scene/
│   ├── MainMenuScene, SelectWorldScene, ShopScene, ChallengeScene
│   ├── Worlds/            World1–3 (level selectors)
│   └── Levels/1..3/       Level1.1 – Level3.15
├── Scripts/
│   ├── Game/              Drawing (PathScript, LinePrefabScript), ink bar, car wheels,
│   │                      camera, goal, coins, ink bottles, gum, dynamic obstacles, sound
│   ├── ChallengeMode/     Endless mode: moving background, generator, timer
│   ├── LevelSelector/     World and level unlocking
│   ├── Shop/              Buying and selecting cars
│   └── MainMenu/          Menu, settings, best time
├── Prefabs/, Graphics/, InkScapeGraphics/, Sounds/
└── Kampan/                Store texts, translations, and screenshots
```

## Opening the project

1. Install **Unity 5.6** (5.6.0f3 is the exact version) with Android Build Support from the [Unity download archive](https://unity.com/releases/editor/archive). Newer Unity versions can open it but will upgrade the project and may need fixes to the ads and Firebase plugins.
2. Open the repository folder in Unity Hub.
3. Open `Assets/Scene/MainMenuScene.unity` and press Play.

To build for Android, use **File → Build Settings → Android**. Replace the ad unit IDs in `Assets/Scripts/Game/GoalScript.cs` and `google-services.json` with your own, and sign with your own keystore.

Comments in the code are in Slovak.
