## Transition Objects

**[Transition Objects](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API)** _(aka tObjects)_ are data containers for transitioning GameObjects.  
These contain:
> - GameObject reference
> - Supported components references
> - A dictionary of Transition Values
> - A pause bool

> The dictionary of values is keyed with Vector2Ints;  
> Where the X value is the ComponentType  
> And the Y Value is a specific field in the component  

## Transition Values
**[Transition Values](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API)** are data containers for fields in a component _(e.g., LocalScale.Y in Transform)_  
These contain:
> - Ease function
> - Duration in seconds
> - Start and end of the transition
> - A timed bool to check if the value needs to be retimed
> - A timer to keep track of where the transition is

## Initializing The Transition

Transitions are initialized by [SetTransition()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API).  
Initialized tObjects are put into a static list to be iterated through.  

## EaseTransitions Class
This is responsible for transitioning tObjects in the static list.  
 
The [static list](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API) responsible for collecting tObjects is found here.  
A [time scale](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API) variable is also found here.  

### The Update() function will iterate through the static list of tObjects.  

<img align="right" width="25%" src="https://cdn.discordapp.com/attachments/673843892621148160/673935037145808906/Timed_Transition_Example.gif">

> If the tObject has no more values to transition;  
> Then it is removed from the static list.  

> If the tObject is paused;  
> Then it is skipped.  

### Each tObject will iterate through its values list.

> If this is the first time the value is getting incremented, [SetTimer()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API) will be called.  
> [SetTimer()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API) uses the inverted ease function to set the timer based on where the current value is.  

> The transitions will never be longer than the set duration, and can happen even if the value is on the opposite side of the end value. This is done by setting a new start value if the current value is out of bounds.  
> * If the value is past the start value;  The current value is the new start.  
> * If the value is past the end value;  The start value is flipped across the end value.  

> Once timed, the timer will increment with Time.unscaledDeltaTime multiplied by the [time scale](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API) variable.  
> With the new time, the transition value is put into EaseData().  
> EaseData() uses the corresponding ease function to calculate and return the new value.  
> The new value is set for the respective field and component it belongs to.  
