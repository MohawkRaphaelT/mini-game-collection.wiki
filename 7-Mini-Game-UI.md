# Overview
This page contains information about scripts which display key UI information during a mini game such as current mini game state, mini game winner/loser, and game time remaining.

# Mini Game Manager Message UI 
File: [MiniGameManagerMessageUI.cs](https://github.com/MohawkRaphaelT/mini-game-collection/blob/main/unity-project/mini-game-collection/Assets/Scripts/MiniGameManagerMessageUI.cs)

TODO DESCRIPTION

# Mini Game Manager Timer UI
There are two timer variants.
One that displays time as a decimal number (float) called [MiniGameManagerFloatTimerUI.cs](https://github.com/MohawkRaphaelT/mini-game-collection/blob/main/unity-project/mini-game-collection/Assets/Scripts/MiniGameManagerFloatTimerUI.cs) and another that displays time as a whole number (integer) [MiniGameManagerIntTimerUI.cs](https://github.com/MohawkRaphaelT/mini-game-collection/blob/main/unity-project/mini-game-collection/Assets/Scripts/MiniGameManagerIntTimerUI.cs).

Only use one of these two scripts per scene.

The script will listen for time events from the Mini Game Manager and update a TextMeshPro text UI item each event trigger and display the remaining time in a mini game. Before the game begins, the full amount of time set on the MiniGameManager will be shown. Once the game begins, the remaining time in seconds will be show with the `Int` timer, while the `Float` timer will display time using the specified `Format` string field on the timer script. By default, the format includes two decimal places.