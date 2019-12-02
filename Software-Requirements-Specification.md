# Software Requirements Specification

## Table of Contents

### [1. Introduction](#intro)
[1.1 Purpose](#pur)<br>
[1.2 Scope of Project](#sop)<br>
[1.3 Glossary](#glos)<br>
[1.4 Overview of Document](#ood)<br>

### [2.	Overall Description](#od)
[2.1 Product Perspective](#pp)<br>
[2.2 Memory Constraints](#mc)<br>
[2.3 Operations](#o)<br>
[2.4 Site Adaptation Requirements](#sar)<br>
[2.5 Product Functions](#pf)<br>
[2.6 User Characteristics](#uc)<br>
[2.7 Constraints](#c)<br>
[2.8 Assumptions and Dependencies](#ad)<br>

### [3.	ARTIFICIAL INTELLIGENCE](#ai)
[3.1 Introduction](#int)<br>
[3.2 Non Playable Characters](#npc)<br>
[3.3 NPC Interaction with Players](#nip)<br>
[3.4 Path Finding](#pf)<br>
[3.5 Special NPC Actions (Random Behaviors)](#sna)<br>
[3.6 NPC AI State Diagram](#nasd)<br>
[3.7 Power Ups ](#c)<pu><br>

### [4.	Specification of Requirements](#sper)
#### [4.1   External Interface Requirements](#eir)
[4.1.1 User Interfaces](#usir)<br>
[4.1.2 Hardware Interfaces](#hair)<br>
[4.1.3 Software Interfaces](#soir)<br>
[4.1.4 Communications Interfaces](#ci)<br>
[4.1.5 Performance Requirements](#pereq)<br>

#### [4.2 Software System Attributes](#ssa)
[4.2.1 Portability](#portab)<br>
[4.2.2 Performance](#perf)<br>
[4.2.3 Usability](#usab)<br>
[4.2.4 Adaptability](#adap)<br>
[4.2.5 Safety Requirements](#safreq)<br>

### [5.	Planning](#plan)
[5.1 Team Structure](#team)<br>
[5.2 Estimation](#est)<br>
[5.3 Process Model](#promed)<br>

### [6. Conclusion](#conc)

<h2 id="intro">1. Introduction</h2>

<h3 id="pur">1.1 Purpose</h3>
This document is a software requirement specification for the Crashed™ game project which is an android, ios, and pc application. Main purpose of this document is to give detailed information about the functionalities, constraints and software requirements of the project. The purpose of this document is describing the game project which is called Crashed™. The main purpose of the project is to develop a high-quality game with a car combat theme, which available on the mobile and pc platforms. There are two game modes in the Crashed™. The first one is the Singleplayer mode which allows players to play with NPCs (Artificial Intelligence). The second one is Multiplayer mode which many players can play together.


<h3 id="sop">1.2 Scope of Project</h3>
Crashed™ is vehicular combat(also known as car combat) racing video game available on mobile and pc platforms. The scope of this project is to create a high-quality game that consists of singleplayer and multiplayer game modes, which are controlled by keyboard and joystick. Crashed™ includes many features where the objectives of gameplay include vehicles, armed with weapons such as machine guns, lasers, missiles, rocket launchers, and other improvised weapons, trying to crash cars controlled by the PC(Bots) or by opposing players. In the singleplayer mode of the game, the opponent players(bots) are controlled by Artificial Intelligence. There are many kinds of maps in this game in which every map has its own variety of difficulties, and game themes such as sunny, snowy and rainy, etc. Players are trying to beat opponents by using the in-game weapons while competing. There are also many ramps and obstacles in the several maps, each map has its own and specialized obstacles such as rolling snowballs and slippery ground might be in the snow-themed map. Since the number of rounds increases playing time and competition, the player with the ten points wins the game. In the multiplayer mode, players will connect to the same map and play at the same time in order to complete each other.



<h3 id="glos">1.3 Glossary</h3><br>

| Term | Definition |
| --- | --- |
| Player / User | The person who plays the game.|
| Unity 3D | A cross-platform game engine developed by Unity Technologies.|
| Car Combat |	Vehicular combat games (also known as just vehicular combat or car combat) are typically video or computer games where the primary objectives of gameplay include vehicles, armed with weapons.|
| Singleplayer | A game mode in which only one player plays the game.|
| Multiplayer |	A game mode in which many players play the game.|
| NPC (Non-player Character) |	Cars in the game who cannot be controlled by the participant but by pc.|
| Game Engine |	Software framework designed for the development of video games.|
| FPS |	Frame per second.|
| Use Case Diagram | A type of diagram in UML that represents the user’s interaction with the system.|


<h3 id="ood">1.4 Overview of Document</h3>
This document has seven main parts. The first part, “Introduction” generally explains main purpose, scope, and glossary of this project. The second part, “Overall Description” shows the system environment and functional requirements with use case diagrams. In the third part, “Specification of Requirements” has a more detailed explanation of requirements, non-functional requirements with use cases and interfaces. In the fourth part, “Behavioral Model and Description” provides the overall behavior of the system. Statechart diagram is given for describing events and states. In the fifth part, “Planning” includes team structure, project work plan and process model.

<h2 id="od">2. Overall Description</h2>
<h3 id="pp">2.1 Product Perspective</h3>
Crashed is a game for both mobile and computer which will be made in Unity Game Engine. The game will have a single-player mode and multiplayer mode. When the user enters the game, the menu screen will be displayed. From the menu screen, the user can choose a single-player, multiplayer, options and exit. In single-player mode user chooses map and car respectively and presses the play button. The goal of the single-player mode is resisted until being the last survivor with the help of four different weapons. When three cars explode, the first exploding car gets -2 point, the second exploding car gets -1 point, the third exploding car gets +1 point and the surviving car gets +2 point. The game can be won if the player reaches 10 points. In options, user can turn on, turn off the music and sound volume. Also in options user can see the credits and tutorials button.<br>

![a](https://user-images.githubusercontent.com/36234545/67633996-d8251500-f8c7-11e9-93bf-9d1123448ece.png)
_(Menu Screen from the Game)_<br>

<h3 id="mc">2.2 Memory Constraints</h3>
Since Unity is a game engine, it will use a lot of data on its own. The devices should have at least 500 MB RAM and 1GB internal memory.

<h3 id="o">2.3 Operations</h3>
Users will see most operations. Users or gamers can look at the tutorial, play multiplayer or singleplayer mode, and see whoever is playing their scores.<br><br>

**Tutorial:** Players need time to learn how to play the game. This learning experience is often crucial to the overall experience of players. Nowadays players want to play right away. They don't want to read instructions. If the game is too hard to play in the first minute the players quit the game. In some games, players are taught how to play in a safe place within the game. It is important to reward players in the learning process, even if the task is simple. Recently a lot of games are starting with the tutorial level. The tutorial is a good idea to teach players the game. Tutorials provide players with an interactive learning experience. Players find the tutorial boring and skip the game as a problem comes across. Because players want to start playing right away. To prevent this, the tutorial can be designed to be integrated with the game. Instructions in the tutorial can be seen on the screen as text or can be reported by voice. <br>

**Game Modes:** We know players love different styles of play. Even more, than one game mode in the same game will increase the number of players in the game. Based on this, we have created two different game modes, multiplayer and single player. <br>

**Share:** If the players propose the game to their friends, the game will be dispersed. It's worth a lot more than publicity. Ultimately the game's advertisement would be made free of charge. Small prizes can be awarded to players to recommend the game to their friends.<br>
 
**Scoreboard:** Competitive spirit allows to keep many players in the game. When you look at the Scoreboard a player who sees that he is behind other players is ambitious. On the other hand, a player who sees himself as the first to look at the scoreboard will enjoy the game.

<h3 id="sar">2.4 Site Adaptation Requirements</h3>
There will be no site adaptation requirements because the game’s base is mobile and Windows platforms. Anyone with a smartphone and Windows can play on single-player mode and multiplayer whoever plays.

<h3 id="pf">2.5 Product Functions</h3>
Product functions are the main use-cases of the Crashed™ game project. To have a detailed explanation of all these functions, we present use-case diagrams for each function in this part.<br><br>

![single](https://user-images.githubusercontent.com/36234545/67634113-fe978000-f8c8-11e9-9010-93aff30c52f3.png)<br>
**Play Single Player:** Players can compete with NPC (non-player characters) without the need for another player.<br>

![multi](https://user-images.githubusercontent.com/36234545/67634108-fd665300-f8c8-11e9-86d6-58a7f50e57af.png)<br>
**Play Multiplayer:** Players with a competitive spirit can encounter real players.<br>

![pause](https://user-images.githubusercontent.com/36234545/67634110-fdfee980-f8c8-11e9-9410-29d78a111b70.png)<br>
**Pause:**  Players can stop the game if they are not in the Multiplayer mode.<br>

![resume](https://user-images.githubusercontent.com/36234545/67634111-fdfee980-f8c8-11e9-8d7e-6000f56cbaa1.png)<br>
**Resume:** Players can resume after stopping the game.<br>

![selectcar](https://user-images.githubusercontent.com/36234545/67634112-fdfee980-f8c8-11e9-88ca-bb929d682b2c.png)<br>
**Select Car:** They can choose from different cars.<br>

![map](https://user-images.githubusercontent.com/36234545/67634107-fd665300-f8c8-11e9-8206-be7b0f95662d.png)<br>
**Select Map:** Players can choose from different maps.<br>

![color](https://user-images.githubusercontent.com/36234545/67634104-fccdbc80-f8c8-11e9-95f8-a57264dddb34.png)<br>
**Select Color:** Players can select the car color.<br>

![credits](https://user-images.githubusercontent.com/36234545/67634105-fccdbc80-f8c8-11e9-862d-a15d034f02ee.png)<br>
**Credits:** Role fields in the construction of the game.<br>

![music](https://user-images.githubusercontent.com/36234545/67634109-fd665300-f8c8-11e9-91c4-3a48deb125cd.png)<br>
**Music On/Off:** Turn the music off and on.<br>

![sound](https://user-images.githubusercontent.com/36234545/67634114-fe978000-f8c8-11e9-8ab7-b67ba1e10433.png)<br>
**Sound On/Off:**  Mute and unmute the game.<br>

![tutorial](https://user-images.githubusercontent.com/36234545/67634116-fe978000-f8c8-11e9-8b03-fcf55b5fb649.png)<br>
**Tutorial:** Information about the gameplay.<br>

![exit](https://user-images.githubusercontent.com/36234545/67634106-fccdbc80-f8c8-11e9-80a0-0114a79e140c.png)<br>
**Exit:** Player can close the game.<br>

![a](https://user-images.githubusercontent.com/36234545/67634191-b462ce80-f8c9-11e9-97d3-5aa265da9ae4.png)<br>
**Use Case Diagram**<br>

<h3 id="uc">2.6 User Characteristics</h3>
The user should be familiar with IOS, Android and Windows platforms. Users should know to understand English.

<h3 id="c">2.7 Constraints</h3>
We are planning to launch our product to three platform Windows, iOS and Android platforms. We will support Android 6.0+ and at least iOS 9. Multiplayer mode works with the internet via a wireless or wired network.

<h3 id="ad">2.8 Assumptions and Dependencies</h3>
Unity game engine will be our dependency because apart from the Windows, Android and iOS platforms that the system will run.

<h2 id="ai">3. ARTIFICIAL INTELLIGENCE</h2>
<h3 id="int">3.1 Introduction</h3><br>
In this section, we describe how our artificial intelligence (NPCs) works and interaction with players by using items in the environment.
We have started to hear the concept of artificial intelligence frequently. This concept, which we encounter in every aspect of our lives, is really open to development. What is important for us now is the artificial intelligence used in games. In order to make a new generation car game, we need graphics, steering behavior and the like. But to take this game to the next level we need to put other things on it. At this point, artificial intelligence helps us. 
Now, let's look at how the concept of artificial intelligence appears in games, even in racing games. Neural Networks; are capable of learning and improving their performance with their previous experience. The artificial networks used in games are quite simple in comparison to the human brain. For many applications, artificial neural networks are composed of only a handful, a dozen or so, neurons. This is far simpler than our brains. Some specific application use networks composed of perhaps thousands of neurons, yet even these are simple in comparison to our brain as they contain about 10¹¹ neurons. The network itself is a function giving a unique set of output for the given input. Uses of Neural Networks in Games; neural networks offer some key advantages over more traditional AI techniques. First, using a neural network enables game developers to simplify the coding of complex state machines or rule-based systems by relegating key decision-making processes to one or more trained neural networks. Second, neural networks offer the potential for the game’s AI to adapt as the game is played. This is a rather compelling possibility and is a very popular subject in the game AI community. In spite of these advantages, neural networks have not gained widespread use in video games. Game developers have used neural networks in some popular games; but by and large, their use in games is limited. This probably is due to several factors, which are described. The quality of your data and how you use the data will determine if a neural network is useful for your game. You could generate a data set by having the computer randomly do things and record the results. For example, when entering a specific corner, the car will have a position, velocity, etc. You could have the training program randomly try different drive lines and throttle positions, and then record all of that data (including outcomes). Then you could train the neural net based on that data. Once trained, the neural net could quickly determine how to handle the specific corner based on position and velocity When using neural networks, remember to double-check the outcomes. 

A neural network might decide to do something that looks very stupid to the player but delivers the best lap time outcome on the track. For example, maybe the computer would slide the car sideways in a specific spot, hit a mailbox, flip the car, and then land in a spot that shaves a tenth of a second off the lap time. If all of the A1 cars choose to do that every lap, players would think the A1 was completely broken. At the end of the day, always remember the goal is to have the A1 driving the cars to seem like real people to the player. The goal is not simply to reduce lap times. In a nutshell, an integrated racing game with artificial intelligence, it can be seen that it aims to take the sector to a whole new level from being a classic game.<br><br>

![1](https://user-images.githubusercontent.com/56311970/69993644-4c08ac00-155d-11ea-9ef8-bd5be563feec.png)<br>
_Neural Networks Schema_<br><br>

<h3 id="npc">3.2 Non Playable Characters</h3>
The non-playable characters (NPCs) or bots are the opponent cars controlled by AI (Computer) in the single player mode.<br><br>

<h3 id="nip">3.3 NPC Interaction with Players</h3><br>
The non-playable characters (NPCs) can interact with players by detecting them. We use the following method NPCs to detect players. If the player is in the detection range of the NPC then AI can detect the players. Otherwise, NPC cannot detect them.<br><br>

![2](https://user-images.githubusercontent.com/56311970/69994616-49a75180-155f-11ea-9aa7-ab92017a2d39.png)<br>

<h3 id="pf">3.4 Path Finding</h3><br>
One of the biggest challenges in realistic Artificial Intelligence design in computer games is the agent movement. Pathfinding strategies are often used as the core of any AI motion system. The two main components for basic real-time route finding are moving towards a specific destination and avoiding dynamic and static obstacles that may affect the path to that destination. Our main focus is on how machine learning techniques such as Artificial Neural Networks and Genetic Algorithms can be used to improve the ability of an AI agent to handle the path-finding process in real time by providing an awareness of the virtual world through sensors. Therefore, agents should be able to react in real time to any dynamic changes that may occur in the game. Overall, the non-player characters (NPCs) must follow an appropriate paths in the map to compete with the players. To do that, we use certain path following algorithms and Neural Network model. We also convert our roads to exact points and lines for processing in the Neural Network model.<br><br>

![3](https://user-images.githubusercontent.com/56311970/69994862-e4079500-155f-11ea-9a91-dfb2a3e81c8f.png)<br>

<h3 id="sna">3.5 Special NPC Actions (Random Behaviors)</h3><br>
One of the hardest parts of Artificial Intelligence in car combat computer games is the NPC movements. In order to make people feel realistic, AI must act like a real player. We designed certain actions such as NPCs can randomly choose the weapons and use them randomly.<br>

![4](https://user-images.githubusercontent.com/56311970/69994922-12857000-1560-11ea-951b-53fcbdd083ec.png)<br>

<h3 id="nasd">3.6 NPC AI State Diagram</h3><br>
We designed our NPCs in a way that they always follow a state diagram as show below. As you can see there are four states in game for NPCs.<br>

![5](https://user-images.githubusercontent.com/56311970/69995009-482a5900-1560-11ea-9ae6-4940ba293665.png)<br>

<h3 id="pu">3.7 Power Ups</h3><br>
Following figure shows and explains the power-ups that can be used while racing for damaging your opponents.<br>

![6](https://user-images.githubusercontent.com/56311970/69995126-92abd580-1560-11ea-9101-d5b2097c8a9c.png)<br>

<h2 id="sper">4. Specification of Requirements</h2>
<h3 id="eir">4.1 External Interface Requirements</h3>
<h4 id="usir">4.1.1 User Interfaces</h4>
The game has a graphical user interface that will be worked on Microsoft Windows iOS and Android operating systems. 

<h4 id="hair">4.1.2 Hardware Interfaces</h4>
The game requires a Microsoft Windows, iOS and Android-based phone for playing the game. The components listed in this project will be used.

* NVIDIA Graphic Cards
* AMD Graphic Cards 
* AMD Processor
* Intel Processor
* Android Phones 
* iOS Phones  

<h4 id="soir">4.1.3 Software Interfaces</h4>
Since this game is developed for Windows, iOS and Android are the most important required software’s for this game to work. Unity is used for creating the user interface and rendering in-game animations. Crashed will use the Unity game engine for handling object collisions and interactions.

<h4 id="ci">4.1.4 Communications Interfaces</h4>
For playing the game on Windows, Android or iOS needs a wireless or wired internet connection to ensure the communication between devices.

<h4 id="pereq">4.1.5 Performance Requirements</h4>
The frame rate of the game should be 30 per second at least. We do not expect ping because the game will be local. If the user playing on a computer he should have at least Nvidia or AMD graphic card and processor. If the user playing on a mobile device, mobile phones should computing either iOS or Android.

<h3 id="ssa">4.2 Software System Attributes</h3>
<h4 id="portab">3.2.1 Portability</h4>

* The game will be designed in a manner to work on Microsoft Windows operating system, the current system should be at least Windows 7, 8 or 10.  
* The game will be developed in 64bit cpu architecture. 
* The game is based on graphic design and does not require different hardware.
* Most computers and phones can run games.

<h4 id="perf">4.2.2 Performance</h4>

* The game frame rate must be 30 frames per second. 
* Objects, which are not seen by the participant, should not be rendered unless the participant sees the object. 
* Animations of specific maps should not be played unless the participant sees the object. 	
* The level of detail of objects should be changed according to the distance between the object and the participant.

<h4 id="usab">4.2.3 Usability</h4>

* The game should be designed “playable” in general. 
* The game should have a modern and aesthetic design to compete with its opponents. 
* The game should be easy to install, play and operate. 
* When the game is started, paused or continued, appropriate audio and visual feedback should be given to the user. 
* The user should be able to ready the game to play it in a minute.

<h4 id="adab">4.2.4 Adaptability</h4>
Since no data is acquired and saved from the run time, there is no adaptability requirement.

<h4 id="safreq">4.2.5 Safety Requirements</h4>
The user should be careful with the phone screen. Phone screens and computer monitors close the user, it may cause eye damage if used long.

<h2 id="plan">5. Planning</h2>
<h3 id="team">5.1 Team Structure</h3>
The five members of the Crashed™ game team are Merthan Karadeniz, İlker Seyis, Süha Tanrıverdi, Ensar Elmas, and Yunus İzgen Ün.<br>

| Task | Members |
| --- | --- |
| 3D Modelling | Team |
| Game Logic | Süha Tanrıverdi, İlker Seyis |
| Menu Design |	Süha Tanrıverdi, Ensar Elmas |
| Game Music | Süha Tanrıverdi, İlker Seyis |
| Development of Artificial Intelligence | Süha Tanrıverdi, İlker Seyis |
| Game Animations | Team |
| Lighting | Ensar Elmas, Yunus Ün, Merthan Karadeniz |
| Sound Effect | Yunus Ün, Merthan Karadeniz |

<h3 id="est">5.2 Estimation</h3>

![workplan](https://user-images.githubusercontent.com/36234545/67095101-ceabf680-f1bd-11e9-83b2-6f4ddad99a2e.png)

You can access the project work plan from the following;
[Project Work Plan](https://drive.google.com/open?id=1J1Ok8pTRQfLS02ai8dzVXRS7pe2XCSEc0jvTRhgxSDM)

<h3 id="promed">5.3 Process Model</h3>
We will work with agile method for our Crashed™ game project. Agile method is a process that helps us to provide quick and unpredictable responses to the feedback we receive on our Project. The agile method is the general name for the iterative software development method which anticipates continuous development and testing activities throughout the software life cycle. These iterative steps are plan, design, develop, test and release.

<h2 id="conc">6. Conclusion</h2>
This software requirement specification document is prepared to explain software requirement analysis and details of the project named Crashed™. The detailed functional and nonfunctional requirements, system, user, software and hardware interfaces are explained in a detailed way. This document will provide a basis for the design and development of the system to be developed.<br><br><br>

![gen](https://user-images.githubusercontent.com/36234545/67634304-16700380-f8cb-11e9-9dd1-dcffb684a561.png)

**All Rights Reserved. Genesis Studios™ 2019**