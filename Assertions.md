### Creating Assertion
Create assertion by passing examined object/value by `Create()` method parameter:
 ```csharp
    [TestCase("Test case")]
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj);
    }
```
Initial state of an assertion is Seccess, so code above will Pass. Create method return SimpleAssertion object which has few extension methods, and every method in chain returns the same SimpleAssertion object. This way you can create assertions a little bit like in FluentAssertion.

If you would like to check if object is of specified type then after creating assertion add another one in the chain:
```csharp
    [TestCase("Test case")]
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj).IsOfType(typeof(GameObject));
    }
```

### Crucial thing.
Every assertion has to be completed by using End() method at the end of the chain. Upper example would allways Pass even if the object in fact were not of type `GameObject`. Above is the example with proper ending.

```csharp
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj).IsOfType(typeof(GameObject)).End();
    }
```

You can add as many assertions as you wish, but always end it with End() method;
Lets add something more interesting. We are checking if gObj is GameObject. If it is not, then it will fail the test instantly, but if it is we can go deeper in our investigation. Now i would like to know if it has a transform member in it:
```csharp
    [TestCase("Test case")]
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj).IsOfType(typeof(GameObject)).HasMember("transform").End();
    }
```

And if we know if it has member `transform` check if it is a field, it might be a metod and we don't want that:
```csharp
    [TestCase("Test case")]
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj).IsOfType(typeof(GameObject)).HasMember("transform").IsField().End();
    }
```

Now we should check if it's type is exactly the same as it should:
```csharp
    [TestCase("Test case")]
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj).IsOfType(typeof(GameObject)).HasMember("transform").IsField().OfType(typeof(Transform)).End();
    }
```

But we maybe allows it to be Vector2 as well. Then user Or() method and add another assertion into it. If any of these assertions will Pass, then test will also pass:
```csharp
   [TestCase("Test case")]
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj).IsOfType(typeof(GameObject)).HasMember("transform").IsField().OfType(typeof(Transform)).Or(
            Assertion.Create(gObj).IsOfType(typeof(GameObject)).HasMember("transform").IsField().OfType(typeof(Vector3)));
    }
```