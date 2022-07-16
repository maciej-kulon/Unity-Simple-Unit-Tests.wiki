# How to use
1. Simply download code and insert it in your project in any folder. Do not change the name of Editor directory.
2. After copying files to your project you can start adding your tests.
3. Open Test Runner GUI in Window -> MK Test Runner.
4. Press Run tests and see what results you get.

## Errors
There are two types of errors. AssertionException is a desired error, thrown if your assertion failed. That means your feature did not pass the examination. This type of error has information about what went incorrectly in the assertion. Let's take a look at this test case:
```csharp
    [TestCase("Test case")]
    public void CreateAssertion()
    {
        var gObj = new GameObject();
        Assertion.Create(gObj).IsOfType(typeof(string)).HasMember("transform").IsField().OfType(typeof(Transform));
    }
```
It is clear that GameObject is not of type String so we should get expected failed status of this test case:

![image](https://user-images.githubusercontent.com/26775310/179341564-c7229b4c-eac9-4321-a5ae-f100d20fcf52.png)


Second error is every other Exception thrown by your code. In this case in the Test runner GUI should appear button with additional informations about the error. Lets try to throw a different exception tha AssertionException and see what comes out.

```csharp
    [TestCase("Test case")]
    public void CreateAssertion()
    {
        throw new DivideByZeroException();
    }
```

And here is the result:

![image](https://user-images.githubusercontent.com/26775310/179341668-b39afeac-00b7-46b0-bfcf-48808b45f122.png)

Press Error button to display details about the error:

![image](https://user-images.githubusercontent.com/26775310/179341719-af24d70e-08f7-461b-b39d-54770d011bdd.png)

