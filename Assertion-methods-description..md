### 1. Creation methods
* `Assertion.Create(object value)` Starts assertions chain with an object which will be examined.
* `Assertion.Create(object value)` Starts assertions chain with an Action which will be examined.

### 2. Comparission assertions
```csharp 
IsEqual(object value);
``` 
Checks if object passed through creation method is equal to value from parameter.
***
```csharp
IsNotEqual(object value);
```
Checks if object passed through creation method is different than the value from parameter.
***
```csharp
IsGreaterThan(object value);
```
Checks if object passed through creation method is greater than the value from parameter.
***
```csharp
IsGreaterThanOrEqual(object value);
```
Checks if object passed through creation method is greater than or equal the value from parameter.
***
```csharp
IsLessThan(object value);
```
Checks if object passed through creation method is less than the value from parameter.
***
```csharp
IsLessThanOrEqual(object value);
```
Checks if object passed through creation method is less than or equal the value from parameter.
***
### 3. Type assertions
```csharp
IsOfType(Type type);
```
Checks if object passed through creation method is of specified type.
***
```csharp
InstanceOfType(Type type);
```
Checks if object passed through creation method is of specified type or if it inherits from type passed through the parameter.
***
```csharp
IsNotOfType(Type type);
```
Checks if object passed through creation method is NOT of specified type.
