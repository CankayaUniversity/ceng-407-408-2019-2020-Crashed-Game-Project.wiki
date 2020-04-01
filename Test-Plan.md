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

<a name="introduction"/>

# 1. INTRODUCTION

<a name="versioncontrol"/>

## 1.1 VersionControl

![version control](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/1.1.png)

<a name="Overview"/>

## 1.2 Overview

Users of X games specified in the SRS document will test the game. Buttons, objects, and NPC’s of the game will be tested.

<a name="scope"/>

## 1.3 Scope

This document contains the test plan of the use cases, test cases, and test design features.

<a name="terminology"/>

## 1.4 Terminology

![terminology](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/1.4.png)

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

![test cases](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/5.1.2.png)

![test cases 2](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/5.1.2(2).png)

![test cases 3](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/5.1.2(3).png)

<a name="52"/>

## 5.2 Single Player (SP)

<a name="521"/>

### 5.2.1 Subfeatures to be tested

<a name="5211"/>

### 5.2.1.1 Explore Map (SP.EXM) 
Player can explore the scene. Player can roam the map and use the weapons. 

<a name="522"/>

### 5.2.2 Test Cases

![test cases](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/5.2.2.png)

<a name="53"/>

## 5.3 Multi Player (MP) 

<a name="531"/>

### 5.3.1 Subfeatures to be tested

<a name="5311"/>

### 5.3.1.1 Explore Map (MP.EXM)

Player can explore the scene. Player can roam the map and use the weapons.

<a name="532"/>

### 5.3.2 Test Cases

![test cases](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/5.3.2.png)

<a name="6"/>

# 6. Detailed Test Cases

<a name="61"/>

## 6.1 GUI.STRTS_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.1.png)

<a name="62"/>

## 6.2 GUI.STRTM_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.2.png)

<a name="63"/>

## 6.3 GUI.TUT_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.3.png)

<a name="64"/>

## 6.4 GUI.EXT_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.4.png)

<a name="65"/>

## 6.5 GUI.P_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.5.png)

<a name="66"/>

## 6.6 GUI.CNT_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.6.png)

<a name="67"/>

## 6.7 GUI.CVS_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.7.png)

<a name="68"/>

## 6.8 GUI.MOF_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.8.png)

<a name="69"/>

## 6.9 GUI.SC_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.9.png)

<a name="610"/>

## 6.10 GUI.SM_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.10.png)

<a name="611"/>

## 6.11 GUI.SCLR_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.11.png)

<a name="612"/>

## 6.12 GUI.CR_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.12.png)

<a name="613"/>

## 6.13 GUI.DS_PNL.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.13.png)

<a name="614"/>

## 6.14 GUI.STR_BTN.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.14.png)

<a name="615"/>

## 6.15 SP.EXM.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.15.png)

<a name="616"/>

## 6.16 SP.EXM.02

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.16.png)

<a name="617"/>

## 6.17 SP.EXM.03

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.17.png)

<a name="618"/>

## 6.18 SP.EXM.04

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.18.png)

<a name="619"/>

## 6.19 SP.EXM.05

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.19.png)

<a name="620"/>

## 6.20 MP.EXM.01

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.20.png)

<a name="621"/>

## 6.21 MP.EXM.02

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.21.png)

<a name="622"/>

## 6.22 MP.EXM.03

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.22.png)

<a name="623"/>

## 6.23 MP.EXM.04

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.23.png)

<a name="624"/>

## 6.24 MP.EXM.05

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.24.png)

<a name="625"/>

## 6.25 MP.EXM.06

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.25.png)

<a name="626"/>

## 6.26 MP.EXM.07

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.26.png)

<a name="627"/>

## 6.27 MP.EXM.08

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.27.png)

<a name="628"/>

## 6.28 MP.EXM.09

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.28.png)

<a name="629"/>

## 6.29 MP.EXM.10

![detail](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Crashed-Game-Project/blob/master/img/6.29.png)