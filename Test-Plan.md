## Table of Contents

* [1. INTRODUCTION](#introduction)

   *  [1.1 Version Control](#versioncontrol)

   * [1.2 Overview](#Overview)

   * [1.3 Scope](#scope)

   * [1.4 Terminology](#terminology)

* [2. FEATURES TO BE TESTED](#ftbt)
	
   * [2.1 Graphical User Interface (GUI)](#gui)
	
   * [2.2 Options](#22)
	
   * [2.3 Single Player Mode](#23)

   * [2.4 Multi Player Mode](#24)

* [3. ITEM PASS/FAIL CRITERIA](#3)

   * [3.1 Exit Criteria](#31)

* [4. REFERENCES](#4)

* [5. TEST DESIGN SPECIFICATION](#5)

   * [5.1 Graphical User Interface (GUI) ](#51)

      * [5.1.1 Subfeatures to be tested ](#511)

         * [5.1.1.1 Play Single Player (GUI.STRTS_BTN) ](#5111)

         * [5.1.1.2 Play Multiplayer (GUI.STRTM_BTN)](#5112)

         * [5.1.1.3 Tutorial (GUI.TUT_BTN)](#5113)

         * [5.1.1.4 Exit Button (GUI.EXT_BTN) ](#5114)

         * [5.1.1.5 Pause Button (GUI.P_BTN)](#5115)

         * [5.1.1.6 Continue Button (GUI.CNT_BTN)](#5116)

         * [5.1.1.7 Change Volume Setting Button (GUI.CVS_BTN)](#5117)

         * [5.1.1.8 Music On/Off Button (GUI.MOF_BTN)](#5118)

         * [5.1.1.9 Select Car Button (GUI.SC_BTN)](#5119)

         * [5.1.1.10 Select Map Button (GUI.SM_BTN)](#51110)

         * [5.1.1.11 Select Color Button (GUI.SCLR_BTN)](#51111)

         * [5.1.1.12 Credits Button (GUI.CR_BTN)](#51112)

         * [5.1.1.13 Display Score (GUI.DS_PNL)](#51113)

         * [5.1.1.14 Start (GUI.STR_BTN)](#51114)

      * [5.1.2 Test Cases](#512)

   * [5.2 Single Player (SP)](#52)

      * [5.2.1 Subfeatures to be tested ](#521)

         * [5.2.1.1 Explore Map (SP.EXM](#5211)

      * [5.2.2 Test Cases](#522)

   * [5.3 Multi Player (MP) ](#53)

      * [5.3.1 Subfeatures to be tested ](#531)

         * [5.3.1.1 Explore Map (MP.EXM) ](#5311)

      * [5.3.2 Test Cases ](#532)

* [6. Detailed Test Cases ](#6)

   * [6.1 GUI.STRTS_BTN.01 ](#61)

   * [6.2 GUI.STRTM_BTN.01 ](#62)

   * [6.3 GUI.TUT_BTN.01 ](#63)

   * [6.4 GUI.EXT_BTN.01 ](#64)

   * [6.5 GUI.P_BTN.01 ](#65)

   * [6.6 GUI.CNT_BTN.01 ](#66)

   * [6.7 GUI.CVS_BTN.01 ](#67)

   * [6.8 GUI.MOF_BTN.01 ](#68)

   * [6.9 GUI.SC_BTN.01 ](#69)

   * [6.10 GUI.SM_BTN.01 ](#610)

   * [6.11 GUI.SCLR_BTN.01 ](#611)

   * [6.12 GUI.CR_BTN.01 ](#612)

   * [6.13 GUI.DS_PNL.01 ](#613)

   * [6.14 GUI.STR_BTN.01 ](#614)

   * [6.15 SP.EXM.01 ](#615)

   * [6.16 SP.EXM.02 ](#616)

   * [6.17 SP.EXM.03 ](#617)

   * [6.18 SP.EXM.04 ](#618)

   * [6.19 SP.EXM.05 ](#619)

   * [6.20 MP.EXM.01 ](#620)

   * [6.21 MP.EXM.02 ](#621)

   * [6.22 MP.EXM.03 ](#622)

   * [6.23 MP.EXM.04 ](#623)

   * [6.24 MP.EXM.05 ](#624)

   * [6.25 MP.EXM.06 ](#625)

   * [6.26 MP.EXM.07 ](#626)

   * [6.27 MP.EXM.08 ](#627)

   * [6.28 MP.EXM.09 ](#628)

   * [6.29 MP.EXM.10 ](#629)


* [7. Summary of Test Results](#7)

All cases executed and passed. Also, 20 of high, 5 of medium and 4 of low priority test cases are passed.

<a name="introduction"/>

# 1. INTRODUCTION

<a name="versioncontrol"/>

## 1.1 VersionControl

![1 1](https://user-images.githubusercontent.com/48405726/78671640-37139f00-78e8-11ea-9aed-fab4e5867bfe.png)

<a name="Overview"/>

## 1.2 Overview

Users of X games specified in the SRS document will test the game. Buttons, objects, and NPC’s of the game will be tested.

<a name="scope"/>

## 1.3 Scope

This document contains the test plan of the use cases, test cases, and test design features.

<a name="terminology"/>

## 1.4 Terminology

![1 4](https://user-images.githubusercontent.com/48405726/78671673-41ce3400-78e8-11ea-88e6-0a71f6efc842.png)

<a name="ftbt"/>

# 2. FEATURES TO BE TESTED

This section lists and gives a brief description of all the major features to be tested.  For each major feature, there
will be a Test Design Specification added at the end of this document.

<a name="gui"/>

## 2.1 Graphical User Interface (GUI)

Graphical User Interface parts used in this project. We separated the GUI in 4 parts which are Main Menu, Options, Single
Player Mode, and Multi Player Mode. These parts also have some common parts. GUI parts contain testing of GUI components
such as objects, buttons, etc.

<a name="22"/>

## 2.2 Options (OPT)

This part contains test cases and test plans for Options. Options contain buttons. The testing of these buttons will be
expected from the participants. The testing of this requirement will come off later in this document.

<a name="23"/>

## 2.3 Single Player Mode (SPM)

This section includes test scenarios and test plans for Single Player Mode. Single Player Mode includes objects, pause and
resume options. Participants will test whether the buttons and physics of objects are working properly. Testing these
requirements will occur later in this document.

<a name="24"/>

## 2.4 Multi Player Mode (MPM)

This part contains test cases and test plans for Multi Player Mode. Multi Player Mode contains objects, pause and continue
options. Participants will be testing if the buttons and physics of objects work correctly. The testing of these
requirements will come off later in this document.

<a name="3"/>

# 3. ITEM PASS/FAIL CRITERIA

<a name="31"/>

## 3.1 Exit Criteria

* %100 of the test cases are executed

* %99.9 of the test cases passed

* All High and Medium Priority test cases passed

<a name="4"/>

# 4. REFERENCES

[1] SRS_100, December 27, 2019

[1] SDD_100, December 27, 2019

<a name="5"/>

# 5. TEST DESIGN SPECIFICATIONS

<a name="51"/>

## 5.1 Graphical User Interface (GUI)

<a name="511"/>

### 5.1.1 Subfeatures to be tested

<a name="5111"/>

### 5.1.1.1 Play Single Player (GUI.STRTS_BTN)

Player enters the game mode by clicking the Play Single Player button.

<a name="5112"/>

### 5.1.1.2 Play Multiplayer (GUI.STRTM_BTN)

Player enters the game mode by clicking the Play Multiplayer button.

<a name="5113"/>

### 5.1.1.3 Tutorial (GUI.TUT_BTN)

Player clicks the Tutorial button and learns about the gameplay.

<a name="5114"/>

### 5.1.1.4 Exit Button (GUI.EXT_BTN)

Player can close the game with selecting Exit button.

<a name="5115"/>

### 5.1.1.5 Pause Button (GUI.P_BTN)

If the player is in single player mode, he can stop the game with the Pause button.

<a name="5116"/>

### 5.1.1.6 Continue Button (GUI.CNT_BTN)

Player can continue game with selecting the Continue button.

<a name="5117"/>

### 5.1.1.7 Change Volume Setting Button (GUI.CVS_BTN)

Player can changes volume by selecting the Volume Setting button.

<a name="5118"/>

### 5.1.1.8 Music On/Off Button (GUI.MOF_BTN)

Player clicks the Music On/Off button and turns the music off and on.

<a name="5119"/>

### 5.1.1.9 Select Car Button (GUI.SC_BTN)

Player can chooses from different cars by clicking the Select Car button.

<a name="51110"/>

### 5.1.1.10 Select Map Button (GUI.SM_BTN)

Player can choose from different maps by clicking the Select Map button.

<a name="51111"/>

### 5.1.1.11 Select Color Button (GUI.SCLR_BTN)

Player can change the car color by clicking the Select Color button.

<a name="51112"/>

### 5.1.1.12 Credits Button (GUI.CR_BTN)

Player clicks the Credits button and displays Role fields in the construction of the game.

<a name="51113"/>

### 5.1.1.13 Display Score (GUI.DS_PNL)

Player can displays the Score button and sees the standings.

<a name="51114"/>

### 5.1.1.14 Start (GUI.STR_BTN)

Player clicks the Start button and the game will be start.

<a name="512"/>

5.1.2 Test Cases

![5 1 2](https://user-images.githubusercontent.com/48405726/78672049-c751e400-78e8-11ea-8ed6-efd739bcc381.png)

![5 1 2(2)](https://user-images.githubusercontent.com/48405726/78672101-d9338700-78e8-11ea-9268-22c87bf625d8.png)

![5 1 2(3)](https://user-images.githubusercontent.com/48405726/78672124-e18bc200-78e8-11ea-9c6e-4c9e5b5ab6bb.png)

<a name="52"/>

## 5.2 Single Player (SP)

<a name="521"/>

### 5.2.1 Subfeatures to be tested

<a name="5211"/>

### 5.2.1.1 Explore Map (SP.EXM) 
Player can explore the scene. Player can roam the map and use the weapons. 

<a name="522"/>

### 5.2.2 Test Cases

![5 2 2](https://user-images.githubusercontent.com/48405726/78672416-47784980-78e9-11ea-84f5-db915c35b58f.png)

<a name="53"/>

## 5.3 Multi Player (MP) 

<a name="531"/>

### 5.3.1 Subfeatures to be tested

<a name="5311"/>

### 5.3.1.1 Explore Map (MP.EXM)

Player can explore the scene. Player can roam the map and use the weapons.

<a name="532"/>

### 5.3.2 Test Cases

![5 3 2](https://user-images.githubusercontent.com/48405726/78672448-5232de80-78e9-11ea-9557-b4843a081809.png)

<a name="6"/>

# 6. Detailed Test Cases

<a name="61"/>

## 6.1 GUI.STRTS_BTN.01

![6 1](https://user-images.githubusercontent.com/48405726/78672462-58c15600-78e9-11ea-8b0d-e8693f7b19ad.png)

<a name="62"/>

## 6.2 GUI.STRTM_BTN.01

![6 2](https://user-images.githubusercontent.com/48405726/78672487-6080fa80-78e9-11ea-97d3-4ba3c6119a34.png)

<a name="63"/>

## 6.3 GUI.TUT_BTN.01

![6 3](https://user-images.githubusercontent.com/48405726/78672503-6676db80-78e9-11ea-91f9-7dc69784fe1a.png)

<a name="64"/>

## 6.4 GUI.EXT_BTN.01

![6 4](https://user-images.githubusercontent.com/48405726/78672526-6e368000-78e9-11ea-85b0-f084f18e7155.png)

<a name="65"/>

## 6.5 GUI.P_BTN.01

![6 5](https://user-images.githubusercontent.com/48405726/78672543-742c6100-78e9-11ea-97d9-dcfdbf003590.png)

<a name="66"/>

## 6.6 GUI.CNT_BTN.01

![6 6](https://user-images.githubusercontent.com/48405726/78672555-7a224200-78e9-11ea-8e13-ced5320aa83d.png)

<a name="67"/>

## 6.7 GUI.CVS_BTN.01

![6 7](https://user-images.githubusercontent.com/48405726/78672566-7ee6f600-78e9-11ea-9b6c-8c6a9e9cbb18.png)

<a name="68"/>

## 6.8 GUI.MOF_BTN.01

![6 8](https://user-images.githubusercontent.com/48405726/78672575-85756d80-78e9-11ea-968b-05210a232f38.png)

<a name="69"/>

## 6.9 GUI.SC_BTN.01

![6 9](https://user-images.githubusercontent.com/48405726/78672592-8ad2b800-78e9-11ea-8148-9b3dc9b0e004.png)

<a name="610"/>

## 6.10 GUI.SM_BTN.01

![6 10](https://user-images.githubusercontent.com/48405726/78672604-90c89900-78e9-11ea-9ae1-038a0b409ae3.png)

<a name="611"/>

## 6.11 GUI.SCLR_BTN.01

![6 11](https://user-images.githubusercontent.com/48405726/78672618-958d4d00-78e9-11ea-8eea-ce50b3567d0e.png)

<a name="612"/>

## 6.12 GUI.CR_BTN.01

![6 12](https://user-images.githubusercontent.com/48405726/78672638-9c1bc480-78e9-11ea-8c2c-e3d848fc4138.png)

<a name="613"/>

## 6.13 GUI.DS_PNL.01

![6 13](https://user-images.githubusercontent.com/48405726/78672661-a1790f00-78e9-11ea-90b7-152d54c28677.png)

<a name="614"/>

## 6.14 GUI.STR_BTN.01

![6 14](https://user-images.githubusercontent.com/48405726/78672681-a63dc300-78e9-11ea-873a-ba517a8caf7b.png)

<a name="615"/>

## 6.15 SP.EXM.01

![6 15](https://user-images.githubusercontent.com/48405726/78672691-ab9b0d80-78e9-11ea-963d-e0b3a5e8971e.png)

<a name="616"/>

## 6.16 SP.EXM.02

![6 16](https://user-images.githubusercontent.com/48405726/78672706-b05fc180-78e9-11ea-85f7-0354ecb0e2f7.png)

<a name="617"/>

## 6.17 SP.EXM.03

![6 17](https://user-images.githubusercontent.com/48405726/78672722-b6ee3900-78e9-11ea-9fb5-703deba4e667.png)

<a name="618"/>

## 6.18 SP.EXM.04

![6 18](https://user-images.githubusercontent.com/48405726/78672766-c3729180-78e9-11ea-9737-9af9af74984c.png)

<a name="619"/>

## 6.19 SP.EXM.05

![6 19](https://user-images.githubusercontent.com/48405726/78672794-cbcacc80-78e9-11ea-8c8c-06edc839098c.png)

<a name="620"/>

## 6.20 MP.EXM.01

![6 20](https://user-images.githubusercontent.com/48405726/78672810-d2594400-78e9-11ea-990a-1ad7d7a02182.png)

<a name="621"/>

## 6.21 MP.EXM.02

![6 21](https://user-images.githubusercontent.com/48405726/78672818-d71df800-78e9-11ea-87bc-e776d0bddddd.png)

<a name="622"/>

## 6.22 MP.EXM.03

![6 22](https://user-images.githubusercontent.com/48405726/78672824-dbe2ac00-78e9-11ea-8747-0477321388a5.png)

<a name="623"/>

## 6.23 MP.EXM.04

![6 23](https://user-images.githubusercontent.com/48405726/78672852-e43ae700-78e9-11ea-8925-35e24136b6ff.png)

<a name="624"/>

## 6.24 MP.EXM.05

![6 24](https://user-images.githubusercontent.com/48405726/78672876-eef57c00-78e9-11ea-88e7-9acd9ca8ec1a.png)

<a name="625"/>

## 6.25 MP.EXM.06

![6 25](https://user-images.githubusercontent.com/48405726/78672892-f6b52080-78e9-11ea-9abc-1593ba4b2714.png)

<a name="626"/>

## 6.26 MP.EXM.07

![6 26](https://user-images.githubusercontent.com/48405726/78672902-fae13e00-78e9-11ea-80fa-95a7e6b81934.png)

<a name="627"/>

## 6.27 MP.EXM.08

![6 27](https://user-images.githubusercontent.com/48405726/78672910-003e8880-78ea-11ea-9e2b-664ad245fbf1.png)

<a name="628"/>

## 6.28 MP.EXM.09

![6 28](https://user-images.githubusercontent.com/48405726/78672940-0d5b7780-78ea-11ea-8df1-8b490a2f37f1.png)

<a name="629"/>

## 6.29 MP.EXM.10

![6 29](https://user-images.githubusercontent.com/48405726/78672957-12b8c200-78ea-11ea-9916-62d805eb13ae.png)

<a name="7"/>

# 7. Summary of Test Results


![result](https://user-images.githubusercontent.com/56311970/83790990-b4b61a00-a6a1-11ea-827c-6c56f0e458af.png)

All cases executed and passed. Also, 20 of high, 5 of medium and 4 of low priority test cases are passed.



