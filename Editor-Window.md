### The Ease Transitions Editor can be found under _[Tools/Ease Transitions Editor]_

<img align="middle" width="584" height="124" src="https://cdn.discordapp.com/attachments/672601762540027904/673491801386123304/Open_Location.png">

⠀  
Using the editor window requires a ScriptableObject file to save data to.  
One can be created in assets _**[Create/Ease Transitions Data]**_.  
It is recommended to keep these files in an _**/Editor**_ folder as they are not used at runtime.

***

<img align="right" width="321" height="577" src="https://cdn.discordapp.com/attachments/672601762540027904/673514232339496970/Overview.png">

## <img align="middle" width="280" height="36" src="https://cdn.discordapp.com/attachments/672601762540027904/673524277928001576/Section_1_-_Window_Tab.png">

The **Window Tab** can be used to drag and drop the window.  

Right-clicking it will bring up a context menu with 2 custom functions.   

<img align="middle" width="321" height="122" src="https://cdn.discordapp.com/attachments/672601762540027904/673531380273119283/Section_1_-_Window_Tab_-_Context_Menu.png">

> **Refresh Data File**  
> Useful for when editing any of the ETS.cs files.  
> Try this if Null Reference Errors pop up when using the editor window.  

> **Clear Selected**  
> For when the selected group/object no longer exists.  
> Use this if the editor window is broken and Out of Range Errors pop up constantly while using the editor window.  

## <img align="middle" width="280" height="36" src="https://cdn.discordapp.com/attachments/672601762540027904/673531660628656178/Section_2_-_Address_Bar.png">

The **Address Bar** shows what is currently selected and any file, group, or object linked to it.

Clicking on the address bar will select whatever is clicked.  

## <img align="middle" width="280" height="36" src="https://cdn.discordapp.com/attachments/672601762540027904/673531669520580608/Section_3_-_List.png">

The **List** shows a list of all the groups and objects in the data file.  
It can be used to add, remove, and overall organize groups and objects.  

Right-clicking a group or object brings up a context menu.  
Hotkeys affect the list are at the bottom of the page.

## <img align="middle" width="280" height="36" src="https://cdn.discordapp.com/attachments/672601762540027904/673531685782028299/Section_5_-_Header.png">

The **Header** shows the selection's name and/or reference.  

## <img align="middle" width="280" height="36" src="https://cdn.discordapp.com/attachments/672601762540027904/673531700453834753/Section_6_-_Content_Box.png">

A **Context Box** holds the options or data of a specific setting/type.  

The content box will have a name at the top telling what the contents are.  
Each content box can be collapsed/expanded with the foldout button on the top left.  
The content box sometimes has a button to the right for specific actions.  

### Settings
| | |
|:---:|:---|
| Show List | Show/Hide list on the left. Hotkeys affecting the list will still work |
| List Width | Width of the list on the left in pixels |
| Show Object Names | Show/Hide object names in the **GameObjects Content Box** when a group is selected |
| Auto Sort Fields | If enabled, sorts the component fields in a [custom order](https://github.com/Misteeps/Ease-Transitions-System/wiki/Supported-Components) |
| Find GameObjects | Finds and links all transition objects to corresponding GameObject in the current scene |
| Check object Names | Renames all transition object's names to their corresponding GameObject name. Useful for renaming GameObjects in the scene |
| Stop All Transitions | Stops all ongoing test transitions |

### Groups

A list of groups.  
Groups can added, removed, shifted, renamed, and selected here.  

### GameObjects 

A list of GameObjects.  
GameObjects can added, removed, shifted, renamed, and selected here.  
If the **[Show Object Names]** setting is enabled, users can search for the GameObject in the names bar instead.  

### Transition Testing
Allows the testing and visualization of transitions without using the play button.  

### Import Values
Sets the start/end of every listed field to the current values in the GameObject.  

### Ease
Sets the ease options for the transition.  
Each field can have a seperate ease if the **[Singular Ease]** setting is disabled.  

## <img align="middle" width="280" height="36" src="https://cdn.discordapp.com/attachments/672601762540027904/673531709366599681/Section_7_-_Export_Code.png">

The **Export Code Box** is a context box that allows the user to copy and paste the transition code into their project.  
This template code automates the collection and transition of GameObjects.  

Users can select specific portions of the code or use the *Copy* button to copy everything.  
The current selected will affect what code is displayed.  

**To Use:**
1. Copy code.
2. Paste code into a c# file (make sure the class name matches the file name).
3. Call functions inside the class (function names are based on group names).

## Hotkeys

Most Hotkeys are for list usage, whether the list is showing or not.  

| Hotkey | Function |
|---|---|
| Up Arrow | Select Up |
| Down Arrow | Select Down |
| Right Arrow | Expand Selected |
| Left Arrow | Collapse Selected |
| Delete | Delete |
| Ctrl + Z | Undo |
| Ctrl + Y | Redo |
| Ctrl + C | Copy |
| Ctrl + V | Paste |
| Ctrl + D | Duplicate |
| Ctrl + X | Cut |
| Alt + Up Arrow | Move Up |
| Alt + Down Arrow | Move Down |
| Alt + Right Arrow | Next Selection |
| Alt + Left Arrow | Previous Selection |