# Software Design Document 

## Table of Contents

### [1. Introduction](#intro)
[1.1 Scope](#sc)<br>
[1.2 Purpose](#pp)<br>
[1.3 Glossary](#glos)<br>
[1.4 Intended Audience](#int)<br>
[1.5 Motivation](#mot)<br>
[1.6 Overview](#ov)<br>

### [2.	Desing Overview](#od)
[2.1 System Design Approach](#sda)<br>
[2.2 Used Technologies](#ut)
#### [2.3 Architecture Design of Simulation](#ads)
[2.3.1 Class Diagram](#cd)<br>
[2.3.2 Activity Diagram](#ad)<br>
[2.3.3 Play Menu Diagram](#pm)<br>
[2.3.4 Options](#om)<br>

### [3.	Use Case Realizations](#ucr)
#### [3.1 Brief Description of Figure](#bdf)
[3.1.1 Brief Description of Figure (GUI)](#gui)<br>
[3.1.2 Data Source](#nip)<bs>
[3.1.3 User](#usr)<br>


### [4.	Environment](#env)
[4.1  Modelling Environment](#me)

### [References](#ref)

<h2 id="intro">1. Introduction</h2>
The Software Design Document includes information about how the software should be built. Details of the system include some graphical notations like: class diagrams, use case models etc. The aim of this document is to guide a design that could be easily understood by any relevant user reading this report.<br>

<h3 id="sc">1.1 Scope</h3>
Drawing on the fields of map and objects in it, Crashed Game aims to develop a computer game by Unity and Blender for graphics. We will use Artificial Intelligence and Machine Learning to do this. The Software Design Document all components and design of the system are described for each model. This documentation could be used as a guide for implementation.<br>

<h3 id="pp">1.2 Purpose</h3>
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


<h3 id="int">1.4 Intended Audience</h3>
Audience who will develop, thanks to the application which described in this document.<br>

<h3 id="mot">1.5 Motivation </h3>
We are senior students of the computer engineering department and we are interested in the game, artificial intelligence and machine learning. As a group, our goal in this project for those interested in combining game and machine learning to make a retro car combat game. We plan to run Windows on the computer. We also use unity and blender. We need to use C # programming language for Unity. We are also interested in low poly designs via Blender for graphic design.<br>

<h3 id="ov">1.6 Overview</h3>
This part provides us that get information about the contents of the rest of the document as follows:
First of all, Section 1 informs us to get general information about The Software Design Document and gives information about how the software is built. Secondly, Section 2 describes the problems and shows the details of the structure of protection along with class architecture. Thirdly, Section 3 represents and explains the use-case diagram of the system that is designed with cases in the SRS document. Finally, Section 4 provides knowledge how we do modeling and mentions which modeling we used.<br>


<h2 id="do">2. Design Overview</h2>
<h3 id="sda">2.1 System Design Approach</h3>
During the development of our group project, its name is Crashed, we aim to use the agile development method. In the development stage, our approach to Crashed is a very similar scrum method. The Scrum method offers a simple, flexible development as we did in our project. We also split our main work for finishing our game on time. In this way, it is possible to make some changes while we are working on them. We test the parts right after we finished them. This provides us fewer errors. Team members make short meetings every week to discuss what we can improve. Because of these reasons we develop our game with the agile method.<br>


<h3 id="ut">2.2 Used Technologies</h3>
This game developed with Unity and Blender. The target platforms will be Windows and Android systems. The programming language of the game is mostly C#.

<h3 id="ads">2.3 Architecture Design of Simulation</h3>

Users will see most operations. Users or gamers can look at the tutorial, play multiplayer or singleplayer mode, and see whoever is playing their scores.<br>

<h4 id="cd">2.3.1 Class Diagram</h4>

![image003](https://user-images.githubusercontent.com/56311970/71210564-382faa80-22be-11ea-81bc-7458adec7d2a.jpg)<br>

_**Figure 1: Class Diagram of Crashed Game**_ <br><br>

_**Figure 1**_ displays information about connections within the game.  Menu class contains play and options buttons. Background class plays music when the user enters the game. This class also has a countdown and score text. The car class has NPC and user car information such as car speed, car number, and view of the car. Timer class starts and stops the in-game time. Object class has other in-game objects information. This information can be weapons x-y coordinates, the image of the tree or information about its velocity. The result class calculates and displays the winner of the game.<br> 


<h4 id="ad">2.3.2 Activity Diagram</h4>

![image004](https://user-images.githubusercontent.com/56311970/71210802-ca37b300-22be-11ea-85b6-2062db699d80.jpg)<br>

_**Figure 2: Activity Diagram of Crashed Game**_ <br><br>
_**Figure 2**_ shows how the scenario generation works as an activity diagram. The user enters the game, she/he sees the car selection screen. If the user tries to proceed without selecting a car, another car selection screen pops-up. After selecting the car, the user has to select a map. If the map is playable, the system shall start the game.<br>

<h4 id="pm">2.3.3 Play Menu</h4>

**Summary:** This system is used by the player. The player can select his/her car, determine the car color, and choose the map. <br>

**Actor:** User<br>

**Precondition:** The user must run the game.<br>

**BASIC SEQUENCE:**<br>

**1.** The user selects his/her car type.<br>
**2.** The user selects the color of the car.<br>
**3.** The user determines the game map. <br>
**4.** The user can return to the main menu.<br>
**5.** The user can start the game by selecting the play button.<br> 

**Exception:** <br>
● Multiplayer error due to cellular data or another external factor. <br>
**Post Conditions:** None<br>
**Priority:** High<br>

<h4 id="om">2.3.4 Options Menu</h4>

**Summary:** The player can pause, continue and exit the game, change volume settings and display tutorial.<br>

**Actor:** User<br>

**Precondition:** The user must start the game <br>

**1.** The user can pause the game by selecting the options menu.<br>
**2.** The user can continue the game by selecting the return button from the options menu.<br>
**3.** The user determines the game map. <br>
**4.** The user can change volume by selecting the options menu.<br>
**5.** The user can exit the game by selecting the exit button from the options menu.<br><br>

**Exception:** <br>
● None 
**Post Conditions:** None<br>
**Priority:** Medium<br>

<h2 id="ucr">3. Use Case Realizations</h2>

![image005](https://user-images.githubusercontent.com/56311970/71211031-55b14400-22bf-11ea-8a16-f283cdc70953.png)<br>

_**Figure 3: Use Case Realization Diagram**_ <br><br>


<h3 id="bdf">3.1 Brief Description of Figure</h3>
Components of CRASHED car combat game by Genesis Studios™ are shown in Figure.  The designed systems of the simulation are displayed in the block diagram in the figure. There three main components of the system and their sub-modules.<br>

<h4 id="gui">3.1.1 Graphical User Interface (GUI)</h4>
The GUI module consists of the general design of the system. It manages and guides the user interactions with the system. There is one submodule of it, and this is the Main Menu. Main Menu has four submodules. These are Play Multiplayer, Play Single-player, Options and Quit. Play Multiplayer and Single Player mode has Selections module. That has some submodules. These are Select Map, Select Car and Select Car Color. In a nutshell Main Menu that guides the user in the system. <br>

<h4 id="ds">3.1.2 Data Source</h4>
The data source module consists of the data that the system retrieves from servers to use in the system. This has Car Combat Game Data.<br>

<h4 id="usr">3.1.3 User</h4>
The user module is listed on what the user can do. Users can get some information about the game and the system.

<h2 id="env">4. Environment</h2>
<h3 id="me">4.1 Modelling Environment</h3>
      The development environment of the Crashed Game Project will be Unity3D and certain tools. We will also use some kinds of assets from the Unity Asset Store to increase the game development speed for the Crashed Game Project. The environmental design of the game does not contain any adult content. We will use Blender 3D modeling software to model a realistic environment such as cars, homes, barriers, map, level design, and other stuff. For lighting, particle effects, sound effects and animations, we will use the Unity game engine while using FL Studio to create the game music and other sounds. Crashed Game Project will also include Blender tools to improve the 3D modeling experience. We will be using low poly design as a main theme in the Crashed Game Project. There are many reasons why we choose the low poly design. Low poly is a broad statement that all games you play today, including the modern computer and mobile games with the most graphics, are considered with this design concept. Because they all use the least possible amount of polygons to define the shape of an object. Then you can use normal maps, occlusion maps, textures, lighting tricks, etc. to make the object look like it has too much detail. In low poly design you get both performances because of details and polygons, and very nice shapes and good looking models. The following objects are the low poly design object samples from our Crashed Game Environment.<br><br>

![image006](https://user-images.githubusercontent.com/56311970/71211107-7d081100-22bf-11ea-8f56-9a6eabe12db4.png)<br><br>

_**Figure 1: Low Poly Tree - 1**_<br>

![image007](https://user-images.githubusercontent.com/56311970/71211144-8db88700-22bf-11ea-97ec-1a6e091eee92.png)<br>

_**Figure 2: Low Poly Home**_<br><br>

![image008](https://user-images.githubusercontent.com/56311970/71211150-90b37780-22bf-11ea-85cc-1863c47fe77d.png)<br>

_**Figure 3: Low Poly Tree - 2**_<br><br>

![image009](https://user-images.githubusercontent.com/56311970/71211153-91e4a480-22bf-11ea-8a7f-96278b46052c.png)<br>

_**Figure 4: Low Poly Rocks**_<br><br>

![image010](https://user-images.githubusercontent.com/56311970/71211158-927d3b00-22bf-11ea-8620-711d3423e873.png)<br>

_**Figure 5: Mustang Car Model**_<br><br>

Low poly is a kind of polygon organization with a relatively small number of polygons in 3D computer graphics. [8] We can see many low poly design approaches in real-time applications such as games. The term low poly is used in both a technical and descriptive sense; the number of polygons in a network is an important factor to optimize performance but can give an unwanted appearance of the resulting graph.<br> 
For us, what makes the low poly look good is about embracing the simplicity of things. What makes modern low-poly art look so appealing is that low loyalty, combined with high loyalty. We take a very simple geometry and do it in super high resolution. Apply only a solid color as the texture, but not specularity, breaks, etc. Use a complex shader that contains. Then we create these simple shapes with the latest technology in lighting. Although we use these simple shapes, this will reveal enormous complexity. We mix low loyalty with high loyalty, giving us a nice mix between the two. [7]<br>

![image011](https://user-images.githubusercontent.com/56311970/71211163-94df9500-22bf-11ea-88c3-ed1302a5c6db.png)<br>

_**Figure 5: Low Poly Transitions and Subdivisions**_<br><br>

We also consider polygons per units for the game objects. We can think of polygons as a limited resource. The number of polygons should reflect the objects in terms of their importance and size. Each time we divide the polygons of the object, we can see it clearly when it no longer appears as a sphere and putting them side by side is not a very harmonious image. However, if we reduce the size of the object relative to its subdivisions, we maintain the same amount of polygon as to how much space the object occupies. If we give the same amount of polygons to two objects, only one object is half the other. We gave this small object a higher resolution than the larger one in size. This is a very powerful technique to use when working with low poly.<br><br>
The Crashed game project is planned to design different environments for the main story and car combat themed map. A map will contain different parts and will give a competitive experience about these environmental aspects with low poly graphics.<br><br>

![image012](https://user-images.githubusercontent.com/56311970/71211167-9610c200-22bf-11ea-9505-4091a7866467.png)<br>

_**Figure 6: Crashed Sample Map Design with Low Poly Graphics**_<br><br>

![image013](https://user-images.githubusercontent.com/56311970/71211168-9741ef00-22bf-11ea-8d6e-ecc0d0ad3fe3.png)<br>


_**Figure 7: Landscape of Mountains**_<br><br>



<h2 id="ref">References</h2>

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

![gen](https://user-images.githubusercontent.com/36234545/67634304-16700380-f8cb-11e9-9dd1-dcffb684a561.png)

**All Rights Reserved. Genesis Studios™ 2019**