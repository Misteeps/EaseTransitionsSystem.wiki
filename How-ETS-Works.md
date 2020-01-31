## Transition Objects
**Transition Objects** _(aka tObjects)_ are data containers for transitioning GameObjects.  
These contain:
> - GameObject reference
> - Supported components references
> - A dictionary of Transition Values
> - A pause bool

> The dictionary of values is keyed with Vector2Ints;  
> Where the X value is the ComponentType  
> And the Y Value is a specific field in the component  

## Transition Values
**Transition Values** are data containers for fields in a component _(e.g., LocalScale.Y in Transform)_  
These contain:
> - Ease function
> - Duration in seconds
> - Start and end of the transition
> - A timed bool to check if the value needs to be retimed
> - A timer to keep track of where the transition is

## Initializing The Transition
Transitions are initialized by [SetTransition(...)](idk.com).  
The tObject that was initialized then gets put into a static list to be iterated through.  

## EaseTransitions Class
This tiny class is responsible for collecting all tObjects and transitioning their values.  
 
The static list responsible for collecting tObjects is under this class.  
A global time scale variable _(separate from Unity's own time scale)_ is also here.  

### The Update() function will iterate through the static list of tObjects.  

> If the tObject has no more values to transition, then it is removed from the static list.  

> If the tObject is paused, then it is skipped.  

### Each tObject will iterate through its values list.

> If this is the first time the value is getting incremented, SetTimer() will be called.  
> SetTimer() uses the inverted ease function to set the timer based on where the current value is.  
> * If the value is past the start value, then the current value is the start.  
> * If the value is past the end value, then the start value is flipped across the end value.  

> Once timed, the timer will increment with Time.unscaledDeltaTime multiplied by the timeScale variable.  
> With the new time, the transition value is put into EaseData().  
> EaseData uses the corresponding ease function to calculate and return the new value.  
> The new value is set for the respective field and component it belongs to.  
