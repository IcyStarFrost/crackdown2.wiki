This page will track all of Crackdown 2's custom hooks.

***


## CD2_ButtonPressed( player: ply, number: button )
![222978437-1e47c10f-1c81-46e7-9631-76f10c4431bf](https://github.com/user-attachments/assets/e2990410-dd9f-4efa-bbb1-0a9302c8e7f4) Shared

**Purpose**

Called on both realms when a player presses a key on their keyboard.

This hook exists to work around prediction in singleplayer so the code can work seamlessly in both multiplayer and singleplayer contexts.

Note to self, panels that are listening for player input will prevent this hook from running

**Variables**

player: ply -> The player who pressed a key on their keyboard

number: button -> The button code representing the key




## CD2_OnAgilityOrbCollected( entity: agilityorb, player: ply )
![222978437-1e47c10f-1c81-46e7-9631-76f10c4431bf](https://github.com/user-attachments/assets/e2990410-dd9f-4efa-bbb1-0a9302c8e7f4) Shared

**Purpose**

Called when a player collects an Agility Orb

**Variables**

entity: agilityorb -> The Agility Orb entity the player collected

player: ply -> The player who collected the orb




## CD2_AUActivated( entity: AU )
![222978161-9c94b691-d0d8-4773-b571-4f0ec1aef116](https://github.com/user-attachments/assets/b02396e3-c38c-4c64-9084-f1906320046a) Server-Side


**Purpose**

Called when an Absorption Unit is activated

**Variables**

entity: AU -> The Absorption Unit that was activated




## CD2_BeaconDetonate( entity: beacon )
![222978161-9c94b691-d0d8-4773-b571-4f0ec1aef116](https://github.com/user-attachments/assets/b02396e3-c38c-4c64-9084-f1906320046a) Server-Side


**Purpose**

Called when a beacon detonates after being defended successfully

**Variables**

entity: beacon -> The beacon that was detonated


## CD2_OnNPCKilled( nextbot: npc, damageinfo: info )
![222978161-9c94b691-d0d8-4773-b571-4f0ec1aef116](https://github.com/user-attachments/assets/b02396e3-c38c-4c64-9084-f1906320046a) Server-Side


**Purpose**

Called when a Crackdown 2 NPC is killed

**Variables**

nextbot: npc -> The NPC that was killed

damageinfo: info -> The Damage Info object containing the attacker, inflictor, et cetera



## CD2_OnHiddenOrbCollected( entity: hiddenorb, player: ply )
![222978437-1e47c10f-1c81-46e7-9631-76f10c4431bf](https://github.com/user-attachments/assets/e2990410-dd9f-4efa-bbb1-0a9302c8e7f4) Shared

**Purpose**

Called when a player collects a Hidden Orb

**Variables**

entity: hiddenorb -> The Hidden Orb entity the player collected

player: ply -> The player who collected the orb


## CD2_OnOnlineOrbCollected( entity: onlineorb, player: ply )
![222978437-1e47c10f-1c81-46e7-9631-76f10c4431bf](https://github.com/user-attachments/assets/e2990410-dd9f-4efa-bbb1-0a9302c8e7f4) Shared

**Purpose**

Called when a player collects an Online Orb

**Variables**

entity: onlineorb -> The Online Orb entity the player collected

player: ply -> The player who collected the orb



## CD2_OnTacticalLocationCaptured( entity: tacticallocation )
![222978161-9c94b691-d0d8-4773-b571-4f0ec1aef116](https://github.com/user-attachments/assets/b02396e3-c38c-4c64-9084-f1906320046a) Server-Side

**Purpose**

Called when a Tactical Location has been captured by defeating all Cell resistance

**Variables**

entity: tacticallocation -> The tactical location that was captured



## CD2_SwitchWeapon( player: ply, entity: oldwep, entity: newwep )
![222978161-9c94b691-d0d8-4773-b571-4f0ec1aef116](https://github.com/user-attachments/assets/b02396e3-c38c-4c64-9084-f1906320046a) Server-Side

**Purpose**

Called when a player swaps to their primary or secondary weapon

**Variables**

player: ply -> The player who switched their weapon

entity: oldwep -> The weapon the player is switching from

entity: newwep -> The new weapon the player is switching to




## CD2_OnLevelUp( player: ply, string: skillname )
![222978161-9c94b691-d0d8-4773-b571-4f0ec1aef116](https://github.com/user-attachments/assets/b02396e3-c38c-4c64-9084-f1906320046a) Server-Side

**Purpose**

Called when a player's skill increases in level

**Variables**

player: ply -> The player who leveled up

string: skillname -> The name of the skill that leveled up

