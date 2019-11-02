# CODING STANDARTS:

### All methods must follow PascalCase

```csharp
public void SomeAwesomeMethod()
{
    ....
}

protected void SomeAwesomeMethod()
{
    ....
}

private void SomeAwesomeMethod()
{
    ....
}
```

### Generally try to write easy to read code, so that anyone can understand what it does without reading comments. But if for some reason, you need to write complex code, add comments to as many steps as possible so anyone who reads it can understand what it does.

```csharp
private void StraightForwardMethod()
{
    var someValue      = GetSomeValue();
    var someOtherValue = GetSomeOtherValue();

    var result = OperateOnAboveValues(someValue, someOtherValue);

    DispatchProcessedValues(result);
}

private void ConfusingMethod()
{
    // Describe what the outer loop is
    for (int i = 0; i < someContainer.Count; i++)
    {
        // Describe what the inner loop is, and what are the conditions  
        // and why it is incremented this way if necessary
        for (int j = i - 3; j < i && j >= 0; j++)
        {
            // The rest is straight forward
            var someValue      = GetSomeValue();
            var someOtherValue = GetSomeOtherValue();
        
            var result = OperateOnAboveValues(someValue, someOtherValue);
        
            DispatchProcessedValues(result);
        }
    }
}
```

### All fields should be camelCase

```csharp
public string myString;
private float someFloat;
protected int someInt;
```

### If a field needs to be exposed as public API, it should be converted to an auto property if it is not an editor exposed field, if it is, it should be exposed via a full property

```csharp
[SerializeField] private Rigidbody rigidBody;

public Rigidbody CharacterRigidbody
{
    get => rigidBody;
    protected set => rigidBody = value;
}

// ------------------------------------------------------


// private float myFloat; -> Remove and convert to auto property

// If public domain needs to only get the value
public float MyFloat { get; private set; }

// If public domain needs to also set the value
public float MyFloat { get; set; }
```

### Components should not expose their Editor-Configurable fields. Expose them to editor only by using SerializeField attribute

```csharp
[SerializeField] private Rigidbody characterBody;
[SerializeField] private Transform targetTransform;
[SerializeField] private float movementSpeed;
```

### Delegates and events should be named with PascalCase and should at most have 2 parameters. If more than 2 parameters are required, create a struct to be used as a parameter

```csharp
public delegate void SomeDelegate(int someInt);
public delegate void SomeOtherDelegate(int someInt, Rigidbody somebody);
public delegate void SomeAnotherDelegate(MyDataStruct structParameter);
```

### Class names should use PascalCase

```csharp
public class SomeClass 
{ 
    ...
    ...
    ...
}
```

### Interface names should use PascalCase and start with capital 'I'

```csharp
public interface ISomeFunctionality
{

}
```

### Functionality or a group of functionalities should always be defined by an interface

```csharp
public interface IActivatable
{
    void TurnOn();
    void TurnOff();
}

public interface IAnimatedAction
{
    void Invoke(Action onComplete = null);
}
```

