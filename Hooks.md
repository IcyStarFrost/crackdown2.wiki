This page will track all of Crackdown 2's custom hooks.

***


## CD2_ButtonPressed( player: ply, number: button )
![222978437-1e47c10f-1c81-46e7-9631-76f10c4431bf](https://github.com/user-attachments/assets/e2990410-dd9f-4efa-bbb1-0a9302c8e7f4) Shared

### Purpose
Called on both realms when a player presses a key on their keyboard.

This hook exists to work around prediction in singleplayer so the code can work seamlessly in both multiplayer and singleplayer contexts.

### Variables
player: ply -> The player who pressed a key on their keyboard
number: button -> The button code representing the key


