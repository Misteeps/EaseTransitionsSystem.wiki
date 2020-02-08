## Transition Objects

**[Transition Objects](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#transitionobject)** _(aka tObjects)_ are data containers for transitioning GameObjects.  
These contain:
> - GameObject reference
> - Supported components references
> - A dictionary of TransitionValues
> - A pause bool

> The dictionary of values is keyed with Vector2Ints;  
> Where the X value is the ComponentType  
> And the Y Value is a specific property in the component  

## Transition Values
**[Transition Values](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#transitionvalue)** _(aka tValues)_ are data containers for the transitioning of a property in a component _(e.g., LocalScale.Y in Transform)_  
These contain:
> - Ease function
> - Duration in seconds
> - Start and end of the transition
> - The current value of the transition (not used when linked to a tObject)
> - A timed bool to check if the value needs to be retimed
> - A timer to keep track of where the transition is

## Initializing The Transition

Transitions are initialized by [SetTransition()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#settransition).  
Initialized tObjects and tValues are put into a static list to be iterated through.

## EaseTransitions Class
This is responsible for transitioning tObjects and tValues in the static lists.

The two static lists responsible for collecting tObjects and tValues are found here.  
A time scale variable is also found here.

### Update()

As a Monobehaviour derived class, this can be disabled so that Update() will not run every frame.
This is useful for when there are no GameObjects or numbers being transitioned.

<img align="right" width="30%" src="https://cdn.discordapp.com/attachments/673843892621148160/673935037145808906/Timed_Transition_Example.gif">

Update() will iterate through the static list of tObjects first.

> If the tObject has no more values to transition;  
> Then it is removed from the static list.  

> If the tObject is paused;  
> Then it is skipped.

⠀  
Each tObject will iterate through its tValues dictionary.

> If this is the first time the value is getting incremented, SetTimer() will be called.  
> SetTimer() uses the inverted ease function to set the timer based on where the current value is.

> The transitions will never be longer than the set duration, and can happen even if the value is on the opposite side of the end value. This is done by setting a new start value if the current value is out of bounds.  
> * If the value is past the start value;  The current value is the new start.  
> * If the value is past the end value;  The start value is flipped across the end value.

> Once timed, the timer will increment with Time.unscaledDeltaTime multiplied by the time scale variable.  
> With the new time, the tValue is put into EaseData().  
> EaseData() uses the corresponding ease function to calculate and return the new value.  
> The new value is set for the respective property and component it belongs to.

⠀  
The examples to the right shows 4 diamonds, each being transitioned from 30 to 0 in 2 seconds.  
The timers at the bottom show that the diamonds close to the end do not take the full 2 seconds.  
However, the diamonds further from the end past the start do not take more than 2 seconds.

⠀  
Update() then will iterate through the static list of tValues.

Calculating each tValue is exactly similar to above. But since it is not linked to a tObject,  
Instead of setting the new value to a component property, the new value is set put in tValue.current.

