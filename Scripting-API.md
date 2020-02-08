### Classes and Public Methods
|  |  |
|---|---|
| [TransitionObject](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#transitionobject) | Class that stores data for transitioning GameObjects |
| - [SetTransition()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#settransition) | Sets and starts a transition |
| - [ClearTransition()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#cleartransition) | Clears and stops a transition |
| - [ClearAllTransitions()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#clearalltransitions) | Clears and stops all transitions |

|  |  |
|---|---|
| [TransitionValue](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#transitionvalue) | Class that stores data for transitioning values |
| - [SetTransition()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#settransition-1) | Sets and starts the transition |
| - [ClearTransition()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#cleartransition-1) | Clears and stops the transition value |

|  |  |
|---|---|
| [EaseTransitions](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#easetransitions) | Monobehaviour Class that performs the transitions |
| - [GetField()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#getfield) | Gets value from a property |
| - [SetField()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#setfield) | Sets a property value |

|  |  |
|---|---|
| [Ease](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#ease) | Static Class containing ease functions and calculations |
| - [CalculateEase()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#calculateease) | Returns value of an ease function |
| - [CalculateEaseInverse()](https://github.com/Misteeps/Ease-Transitions-System/wiki/Scripting-API#calculateeaseinverse) | Returns value of an inverted ease function |

***
***

# TransitionObject

Class that stores data for transitioning GameObjects.

```csharp
new TransitionObject(GameObject)
```

**Properties**

| Type | Name | Description |
|---|---|---|
| GameObject { get; } | gameObject | Reference to GameObject |
| Transform { get; } | transform | Reference to Transform Component |
| SpriteRenderer { get; } | spriteRenderer | Reference to SpriteRenderer Component |
| RectTransform { get; } | rectTransform | Reference to RectTransform Component |
| Image { get; } | image | Reference to Image Component |
| Text { get; } | text | Reference to Text Component |
| Dictionary | values | Stores all transitioning values |
| bool | pause | Pauses the transitioning values |

***

### SetTransition()

Initializes a TransitionValue in the values dictionary and puts the TransitionObject into EaseTransitions.tObjects to get transitioned.

```csharp
SetTransition(TransformFields, EaseFunctions, EaseDirections, float duration, float start, float end)
SetTransition(SpriteRendererFields, EaseFunctions, EaseDirections, float duration, float start, float end)
SetTransition(RectTransformFields, EaseFunctions, EaseDirections, float duration, float start, float end)
SetTransition(ImageFields, EaseFunctions, EaseDirections, float duration, float start, float end)
SetTransition(TextFields, EaseFunctions, EaseDirections, float duration, float start, float end)

SetTransition(ComponentTypes, int, EaseFunctions, EaseDirections, float duration, float start, float end)
SetTransition(Vector2Int, EaseFunctions, EaseDirections, float duration, float start, float end)
```

***

### ClearTransition()

Clears and stops a transition by removing it from the values dictionary.

```csharp
ClearTransition(TransformFields)
ClearTransition(SpriteRendererFields)
ClearTransition(RectTransformFields)
ClearTransition(ImageFields)
ClearTransition(TextFields)

ClearTransition(ComponentTypes, int)
ClearTransition(Vector2Int)
```

***

### ClearAllTransitions()

Clears and stops all transtions by clearing the values dictionary.

***
***

# TransitionValue

Class that stores data for transitioning values.

```csharp
new TransitionValue(EaseFunctions, EaseDirections, float duration, float start, float end, float current)
```

**Properties**

| Type | Name | Description |
|---|---|---|
| EaseFunctions | ease | The function type that will be used to calculate the ease. |
| EaseDirections | direction | The direction that the ease is going in terms of speed |
| float | duration | The time in seconds that the transition will take |
| float | start | The start value of the full transition |
| float | end | The end value of the transition |
| float | current | The current value of the transition (not used when linked to TransitionObjects) |
| bool | timed | Checks if the timer is synced with the current value |
| float | timer | The current time in the ease |

***

### SetTransition()

Initializes the transition and puts the TransitionValue into EaseTransitions.tValues to get transitioned.

```csharp
SetTransition(EaseFunctions, EaseDirections, float duration, float start, float end)
SetTransition(EaseFunctions, EaseDirections, float duration, float start, float end, float current)
```

If current is not defined, then current is set to the start.

***

### ClearTransition()

Clears the TransitionValue from EaseTransitions.tValues, thus stopping the transition.

```csharp
ClearTransition()
```

***
***

# EaseTransitions

Monobehaviour derived Class that performs transitions.  
This class is explained in [How ETS Works](https://github.com/Misteeps/Ease-Transitions-System/wiki/How-ETS-Works#easetransitions-class).

**Properties**

| Type | Name | Description |
|---|---|---|
| List<TransitionObjects> | tObjects | Contains TransitionObjects that are being transitioned |
| List<TransitionValues> | tValues | Contains TransitionValues (not linked to TransitionObjects) that are being transitioned |
| float | timeScale | A time scalar affecting only transition (separate from Unity's time scale) |

***

### GetField()

Gets the current value from a component's field/property.  
This is public only for internal use and usage from the Editor Window.

***

### SetField()

Sets a component's field/property value.  
This is public only for internal use and usage from the Editor Window.

***
***

# Ease

Static Class containing ease functions and calculations.

***

### CalculateEase()

Returns the Position value of a specific ease function and direction given the Time value.

```csharp
CalculateEase(EaseFunctions, EaseDirections, float)
```

***

### CalculateEaseInverse()

Returns the Time value of a specific ease function and direction given the Position value.

```csharp
CalculateEaseInverse(EaseFunctions, EaseDirections, float)
```

***
***

### EaseFunctions & EaseDirections

```csharp
enum EaseFunctions { Linear, Quadratic, Cubic, Quartic, Quintic, Sine, Circular, Exponential, Elastic, Back, Bounce }
enum EaseDirections { In, Out, InOut }
```