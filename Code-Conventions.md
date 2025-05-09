# Variables: 
* Local variables must be a specific defined data type. The use of "var" is strictly prohibited
> Don't do:
>```C#
>private void Funtion()
>{
>    var myInt= 1;
>}
>```

> Do:
>```C#
>private void Funtion()
>{
>    int myInt= 1;
>}
>```

# Classes
* Class name = PascalCase

Class name in pascal-case
```C#
public class MyClass
{
}
```
* Property name = Pascalcase

Property name in pascal-case
```C#
public int MyInt => 1;
```
* Serialisefield = Pascalcase

Serialisefield name in pascal-case
```C#
[SerialialiseField]
private int MyInt;

public int OtherInt;
```
* non serialisefield = camelCase

non serialisefield name in camel-case
```C#
[HideInInspector]
public int myInt;
```

* private variable names must have an underscore in front of it

private name with underscore
```C#
private int _myInt;
```

# Functions
* Function names = PascalCase

Function name with pascal-case
```C#
private void MyFunction()
{
}
```
scoped parameters = camelCase

Scoped parameter with camel-case
```C#
{
   int myInt = 1;
}
```
* function parameters = camelCase

function parameter with camel-case
```C#
private void MyFunction(int myInt)
{
}
```
# Class structure:
1. Serialised fields
2. Events
3. Properties
4. Non serialised fields
5. Private variables
6. functions

* Example:
```C#
[SerialisedField]
private int SerialisedFieldInt;

public UnityEvent onUnityEvent;

public int PropertyInt=> 1;

[HideInInspector]
public int nonSerialisedFieldInt;

private int _myPrivateInt;

private void MyFunction()
{
}
```

