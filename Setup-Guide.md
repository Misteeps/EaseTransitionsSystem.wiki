## Installation

~~Download and install ETS straight from the Unity Asset Store.~~ _(Coming soon)_  
_**or**_  
Download ~~from releases~~ and extract the **editor folder** and the **two .CS files** into your Unity project's assets folder.

<img align="middle" width="" src="https://cdn.discordapp.com/attachments/673843892621148160/673926333365223464/Extract_Files.png">

## Scene Setup

Add the EaseTransitions.cs script anywhere into the scene.

<img align="middle" width="" src="https://cdn.discordapp.com/attachments/673843892621148160/673926342575915029/EaseTransitions_Component.png">


## Editor Window Setup

Open the editor window using the toolbar at the top: **[Tools/Ease Transitions Editor]**.

<img align="middle" width="" src="https://cdn.discordapp.com/attachments/673843892621148160/673926366835507219/Open_Location.png">

Just like any other window in Unity, it can be moved and docked.

The editor window will initially be empty, requesting a data file.  
The data file is created just like any other asset: **[Create/Ease Transitions Data]**

<img align="middle" width="" src="https://cdn.discordapp.com/attachments/673843892621148160/674204138921525258/Create_Data_File.png">

This data file will store groups, objects, and transition values for the editor window.  
It **does not** execute any transitions, and is only used to save data for the editor window.  
It is recommended to keep these files in the **/Editor** folder as it is not needed during runtime.

The file then can be inserted into the editor window.

<img align="middle" width="" src="https://cdn.discordapp.com/attachments/673843892621148160/674210725488492564/Insert_Data_File.png">

Further usage documentation on the editor window can be found [here](https://github.com/Misteeps/Ease-Transitions-System/wiki/Editor-Window).

## Script Setup
