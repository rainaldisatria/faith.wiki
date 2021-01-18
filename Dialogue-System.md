# Dialogue System
## Overview
![Dialogue UML](https://user-images.githubusercontent.com/57592497/104915948-f4790a00-59c3-11eb-837f-00c6e5d21048.png) <br />
Dialogue System is one of the key features of this game. Useful for interacting or talking with NPCs (non-playable character).


## Table of Contents:
- Create new Actor & DialogueData 
- DialogueData
- Using DialogueData

### Create new Actor & DialogueData
![image](https://user-images.githubusercontent.com/57592497/104916763-158e2a80-59c5-11eb-8620-593e7c9bc530.png) <br />
You can create Actor and DialogueData by right clicking on Project Folder, choose Create -> DialogueSystem -> Actor / New Dialogue

### Dialogue Data
![image](https://user-images.githubusercontent.com/57592497/104916640-eecff400-59c4-11eb-86bf-96d7bef180ee.png) <br />
Dialogue data consist of one or many DialogueLine. DialogueLine consist of Actor and sentence. You can leave actor empty if you don't want to use actor on that line. 

Dialogue Data CAN contain zero or many choices. You can leave Choice empty if the DialogueData doesn't have branch. <br />
Option name is what option do player have when player is at the end of the currently playing DialogueData. Response is reference to another DialogueData that will be played when player chose this choice.

### Using DialogueData
![image](https://user-images.githubusercontent.com/57592497/104917084-859cb080-59c5-11eb-9f48-013fcc0171c8.png) <br />
To use DialogueData, you need to attach the DialogueData to DialogueTrigger in the scene.