### 1. Creation methods
* `Assertion.Create(object value)` Starts assertions chain with an object which will be examined.
* `Assertion.Create(object value)` Starts assertions chain with an Action which will be examined.

### 2. Comparission assertions
```csharp 
IsEqual(object value);
``` 
Checks if object passed through creation method is equal to value from parameter.

```csharp
IsNotEqual(object value);
```
Checks if object passed through creation method is different than the value from parameter.

```csharp
IsGreaterThan(object value);
```
Checks if object passed through creation method is greater than the value from parameter.

```csharp
IsGreaterThanOrEqual(object value);
```
Checks if object passed through creation method is greater than or equal the value from parameter.

```csharp
IsLessThan(object value);
```
Checks if object passed through creation method is less than the value from parameter.

```csharp
IsLessThanOrEqual(object value);
```
Checks if object passed through creation method is less than or equal the value from parameter.

```csharp
IsReferenceEquals(object value);
```
Checks if object passed through creation method is exactly the same as the one from the parameter.

```csharp
IsNotReferenceEqual(object value);
```
Checks if object passed through creation method has different reference than the one from the parameter.

### 3. Type assertions
```csharp
IsOfType(Type type);
```
Checks if object passed through creation method is of specified type.

```csharp
InstanceOfType(Type type);
```
Checks if object passed through creation method is of specified type or if it inherits from type passed through the parameter.

```csharp
IsNotOfType(Type type);
```
Checks if object passed through creation method is NOT of specified type.
***
### 4. Assertions logic conditions (Combining assertions results)
```csharp
And(SimpleAssertion sa2);
```
Perform AND operation on assertions. If any assertion will fail, whole assertion fails as well.
```csharp
Or(SimpleAssertion sa2);
```
Perform OR operation on assertions. If any assertion will pass, whole assertion pass as well.
```csharp
Not();
```
Inverse result of previous assertion. For instance, assertion below will pass:
```csharp
    [TestCase("Test case")]
    public void TestCase()
    {
        Assertion.Create(true).IsEqual(false).Not().End();
    }
```
***
### Collections assertions
```csharp
ShouldContains<T>(object value) where T : IEnumerable<object>, ICollection
```
Checks if object passed through creation method has specified element in it.
```csharp
LengthEquals(object value);
```
Checks if length of collection passed through creation method is equal to the parameter value.
```csharp
LengthNotEqual(object value);
```
Checks if length of collection passed through creation method is NOT equal to the parameter value.
```csharp
LengthGreaterThan(object value);
```
Checks if length of collection passed through creation method is greater than the parameter value.
```csharp
LengthGreaterOrEqual(object value);
```
Checks if length of collection passed through creation method is greater than or equal to the parameter value.
```csharp
LengthLessThan(object value);
```
Checks if length of collection passed through creation method is less than the parameter value.
```csharp
LengthLessThanOrEqual(object value);
```
Checks if length of collection passed through creation method is less than or equal to the parameter value.
```csharp
StringContains(object value);
```
Checks if string contains specified string in it.

### 5. Exceptions assertions
```csharp
ThrowsException(Type exceptionType);
```
Checks if method passed through Assertion.Create(Action value) throws expected exception.

### 6. Members assertions
```csharp
HasMember(string memberName);
```
Checks if object passed through creation method has member with specified name.
```csharp
IsMethod();
```
Checks if object passed through creation method or member found by using `HasMember` assertion is a method.
```csharp
IsProperty();
```
Checks if object passed through creation method or member found by using `HasMember` assertion is a property.
```csharp
IsField();
```
Checks if object passed through creation method or member found by using `HasMember` assertion is a field.

### 7. Depending assertions.
Some of the assertions require to be invoked only after other assertion because few asserions pass additional data behind the scenes which is required to perform below assertions correctly.
Those are:
```csharp
OfType(Type type);
```
Has to be invoked only after `IsProperty()` or `IsField()` assertions. It checks if member is of specified type.
```csharp
ReturnsType(Type type);
```
Has to be invoked only after `IsProperty()`, `IsField()` or `IsMethod()` assertions. It checks if member returns specified type.

Using depending asserions after assertions which does not provide required data, will eventualy display 'Wrong assertions order' error.
