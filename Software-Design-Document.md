# Software Design Document 

## [CONTENTS] (#ref)

### [1. INTRODUCTION](#intro)
[1.1 SCOPE](#sc)<br>
[1.2 PURPOSE](#pp)<br>
[1.3 GLOSSARY](#glos)<br>
[1.4 INTENDED](#int)<br>
[1.5 MOTIVATION](#mot)<br>
[1.6 OVERVIEW](#ov)<br>

### [2.	DESIGN OVERVIEW](#od)
[2.1 SYSTEM DESIGN APPROACH](#sda)<br>
[2.2 USED TECHNOLOGIES](#ut)<br>
####[2.3. ARCHITECTURE DESIGN OF SIMULATION](#ads)<br>
[2.3.1 CLASS DIAGRAM](#cd)<br>
[2.3.2 ACTIVITY DIAGRAM](#ad)<br>
[2.3.3 PLAY MENU](#pm)<br>
[2.3.4 OPTIONS MENU](#om)<br>

### [3.	USE CASE REALIZATIONS](#ucr)
####[3.1. BRIEF DESCRIPTION OF FIGURE](#bdf)<br>
[3.1.1 GRAPHICAL USER INTERFACE (GUI)](#gui)<br>
[3.1.2 DATA SOURCE](#nip)<bs>
[3.1.3 USER](#usr)<br>


### [4.	ENVIRONMENT](#env)
[4.1  MODELLING ENVIRONMENT](#me)

## REFERENCES	


<h2 id="intro">1. INTRODUCTION</h2>
The Software Design Document includes information about how the software should be built. Details of the system include some graphical notations like: class diagrams, use case models etc. The aim of this document is to guide a design that could be easily understood by any relevant user reading this report.<br>

<h3 id="sc">1.1 SCOPE</h3>
Drawing on the fields of map and objects in it, Crashed Game aims to develop a computer game by Unity and Blender for graphics. We will use Artificial Intelligence and Machine Learning to do this. The Software Design Document all components and design of the system are described for each model. This documentation could be used as a guide for implementation.<br>

<h3 id="pp">1.2 PURPOSE of Project</h3>
The concept of Crashed™ Games enables experience based on the retro car games and some types of car combat game. Purpose of this document is guiding to users throughout the development phase of the Crashed Game the other objective is to identify the software system designed to fulfill the requirements of the Software Requirements Specification document.<br>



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


<h3 id="int">1.4 INTENDED AUDIENCE</h3>
Audience who will develop, thanks to the application which described in this document.<br>

<h3 id="mot">1.5 MOTIVATION </h3>
We are senior students of the computer engineering department and we are interested in the game, artificial intelligence and machine learning. As a group, our goal in this project for those interested in combining game and machine learning to make a retro car combat game. We plan to run Windows on the computer. We also use unity and blender. We need to use C # programming language for Unity. We are also interested in low poly designs via Blender for graphic design.<br>

<h3 id="ov">1.6 OVERVIEW</h3>
This part provides us that get information about the contents of the rest of the document as follows:
First of all, Section 1 informs us to get general information about The Software Design Document and gives information about how the software is built. Secondly, Section 2 describes the problems and shows the details of the structure of protection along with class architecture. Thirdly, Section 3 represents and explains the use-case diagram of the system that is designed with cases in the SRS document. Finally, Section 4 provides knowledge how we do modeling and mentions which modeling we used.<br>


<h2 id="do">2. DESIGN OVERVIEW</h2>
<h3 id="sda">2.1 SYSTEM DESIGN APPROACH</h3>
During the development of our group project, its name is Crashed, we aim to use the agile development method. In the development stage, our approach to Crashed is a very similar scrum method. The Scrum method offers a simple, flexible development as we did in our project. We also split our main work for finishing our game on time. In this way, it is possible to make some changes while we are working on them. We test the parts right after we finished them. This provides us fewer errors. Team members make short meetings every week to discuss what we can improve. Because of these reasons we develop our game with the agile method.<br>


<h3 id="ut">2.2 USED TECHNOLOGIES</h3>
This game developed with Unity and Blender. The target platforms will be Windows and Android systems. The programming language of the game is mostly C#.

<h3 id="ads">2.3 ARCHITECTURE DESIGN OF SIMULATION</h3>
Users will see most operations. Users or gamers can look at the tutorial, play multiplayer or singleplayer mode, and see whoever is playing their scores.<br>

<h4 id="cd">2.3.1 CLASS DIAGRAM</h4>
_**Figure 1** Class Diagram of Crashed Game <br>_

_**Figure 1**_ displays information about connections within the game.  Menu class contains play and options buttons. Background class plays music when the user enters the game. This class also has a countdown and score text. The car class has NPC and user car information such as car speed, car number, and view of the car. Timer class starts and stops the in-game time. Object class has other in-game objects information. This information can be weapons x-y coordinates, the image of the tree or information about its velocity. The result class calculates and displays the winner of the game.<br> 


<h4 id="ad">2.3.2 ACTIVITY DIAGRAM</h4>
_**Figure 2** Activity Diagram of Crashed Game<br>_
_**Figure 2**_ shows how the scenario generation works as an activity diagram. The user enters the game, she/he sees the car selection screen. If the user tries to proceed without selecting a car, another car selection screen pops-up. After selecting the car, the user has to select a map. If the map is playable, the system shall start the game.<br>

h4 id="pm">2.3.3 PLAY MENU</h4>

**Summary:** This system is used by the player. The player can select his/her car, determine the car color, and choose the map. <br>

**Actor:** User<br>

**Precondition:** The user must run the game.<br>

**BASIC SEQUENCE:**<br>

**1.** The user selects his/her car type.<br>
**2.** The user selects the color of the car.<br>
**3.** The user determines the game map. <br>
**4.** The user can return to the main menu.<br>
**5.** The user can start the game by selecting the play button.<br> 

**Exception:**<br>
● Multiplayer error due to cellular data or another external factor. <br>
**Post Conditions: **None<br>
**Priority: **High<br>

h4 id="om">2.3.4 OPTIONS MENU</h4>

**Summary: ** The player can pause, continue and exit the game, change volume settings and display tutorial.<br>

**Actor: ** User<br>

**Precondition: ** The user must start the game <br>

**1.** The user can pause the game by selecting the options menu.<br>
**2.** The user can continue the game by selecting the return button from the options menu.<br>
**3.** The user determines the game map. <br>
**4.** The user can change volume by selecting the options menu.<br>
**5.** The user can exit the game by selecting the exit button from the options menu.<br><br>

**Exception: ** <br>
● None 
**Post Conditions:** None<br>
**Priority:** Medium<br>

<h2 id="ucr">3. USE CASE REALIZATIONS</h2>
<h3 id="bdf">3.1 BRIEF DESCRIPTION OF FIGURE</h3>
Components of CRASHED car combat game by Genesis Studios™ are shown in Figure.  The designed systems of the simulation are displayed in the block diagram in the figure. There three main components of the system and their sub-modules.<br>

<h4 id="gui">3.1.1 GRAPHICAL USER INTERFACE (GUI)</h4>
The GUI module consists of the general design of the system. It manages and guides the user interactions with the system. There is one submodule of it, and this is the Main Menu. Main Menu has four submodules. These are Play Multiplayer, Play Single-player, Options and Quit. Play Multiplayer and Single Player mode has Selections module. That has some submodules. These are Select Map, Select Car and Select Car Color. In a nutshell Main Menu that guides the user in the system. <br>

<h4 id="ds">3.1.2 DATA SOURCE</h4>
The data source module consists of the data that the system retrieves from servers to use in the system. This has Car Combat Game Data.

<h4 id="usr">3.1.3 USER</h4>
The user module is listed on what the user can do. Users can get some information about the game and the system.

<h2 id="env">4. ENVIRONMENT </h2>
<h3 id="me">4.1 MODELLING ENVIRONMENT </h3>
      The development environment of the Crashed Game Project will be Unity3D and certain tools. We will also use some kinds of assets from the Unity Asset Store to increase the game development speed for the Crashed Game Project. The environmental design of the game does not contain any adult content. We will use Blender 3D modeling software to model a realistic environment such as cars, homes, barriers, map, level design, and other stuff. For lighting, particle effects, sound effects and animations, we will use the Unity game engine while using FL Studio to create the game music and other sounds. Crashed Game Project will also include Blender tools to improve the 3D modeling experience. We will be using low poly design as a main theme in the Crashed Game Project. There are many reasons why we choose the low poly design. Low poly is a broad statement that all games you play today, including the modern computer and mobile games with the most graphics, are considered with this design concept. Because they all use the least possible amount of polygons to define the shape of an object. Then you can use normal maps, occlusion maps, textures, lighting tricks, etc. to make the object look like it has too much detail. In low poly design you get both performances because of details and polygons, and very nice shapes and good looking models. The following objects are the low poly design object samples from our Crashed Game Environment.<br><br>



_**Figure 1:** Low Poly Tree - 1 <br><br>_


_**Figure 2:** Low Poly Home<br><br>_


_**Figure 3:** Low Poly Tree - 2<br><br>_


_**Figure 4:** Low Poly Rocks<br><br>_
        Low poly is a kind of polygon organization with a relatively small number of polygons in 3D computer graphics. [8] We can see many low poly design approaches in real-time applications such as games. The term low poly is used in both a technical and descriptive sense; the number of polygons in a network is an important factor to optimize performance but can give an unwanted appearance of the resulting graph.<br> 
        For us, what makes the low poly look good is about embracing the simplicity of things. What makes modern low-poly art look so appealing is that low loyalty, combined with high loyalty. We take a very simple geometry and do it in super high resolution. Apply only a solid color as the texture, but not specularity, breaks, etc. Use a complex shader that contains. Then we create these simple shapes with the latest technology in lighting. Although we use these simple shapes, this will reveal enormous complexity. We mix low loyalty with high loyalty, giving us a nice mix between the two. [7]<br>

_**Figure 5:** Low Poly Transitions and Subdivisions<br><br>_

       We also consider polygons per units for the game objects. We can think of polygons as a limited resource. The number of polygons should reflect the objects in terms of their importance and size. Each time we divide the polygons of the object, we can see it clearly when it no longer appears as a sphere and putting them side by side is not a very harmonious image. However, if we reduce the size of the object relative to its subdivisions, we maintain the same amount of polygon as to how much space the object occupies. If we give the same amount of polygons to two objects, only one object is half the other. We gave this small object a higher resolution than the larger one in size. This is a very powerful technique to use when working with low poly.<br>
        The Crashed game project is planned to design different environments for the main story and car combat themed map. A map will contain different parts and will give a competitive experience about these environmental aspects with low poly graphics.<br>


_**Figure 6::** Crashed Sample Map Design with Low Poly Graphics<br><br>_





_**Figure 7::** Landscape of Mountains<br><br>_



<h2 id="ref">**REFERENCES**</h2>

[1] Unity3D Machine Learning<br><br>
https://unity3d.com/machine-learning<br><br>
[2] Vehicular Combat Games<br><br>
https://en.wikipedia.org/wiki/Category:Vehicular_combat_games<br><br>
[3] Autonomous Car<br><br>
https://connect.unity.com/p/autonomous-car?_ga=2.124151112.3120878.1576510904-2107473994.1576510904<br><br>
[4] Vehicle Environment Static Environment<br><br>
https://connect.unity.com/p/vehicle-environment-static-environment?_ga=2.124151112.3120878.1576510904-2107473994.1576510904<br><br>
[5] Unity Game Engine<br><br>
https://www.wikizeroo.org/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvVW5pdHlfKGdhbWVfZW5naW5lKQ<br><br>
[6] Blender 3D<br><br>
https://www.wikizeroo.org/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvQmxlbmRlcl8oc29mdHdhcmUp<br><br>
[7] Low Poly Design<br><br>
https://sundaysundae.co/how-to-make-low-poly-look-good/<br><br>
[8] Low Poly Aesthetic, Low Poly Design Concept and Description<br><br>
https://www.wikizeroo.org/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvTG93X3BvbHk<br><br>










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

<h2 id="ai">3. Artificial Intelligence</h2>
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

<h3 id="pff">3.4 Path Finding</h3><br>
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