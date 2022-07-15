### Here we go.

This is the most complicated part, but if you are familiar with NUnit which is used by Unity Test Framework then it should appear quite easy for you. Test case is an attribute which has some parameters to set to work properly.

The simpliest way to use it does not require nothing more than TestCase name to identify it in GUI. Then usage looks like this:

```csharp
    [TestCase("Some test case")]
    public void ExampleTestCase()
    {
        //Nothing here will make your test Pass.
    }
```

Now we can add another parameter to `[TestCaseAttribute]`. Assume that our test case should return something we expect, then this test case would look like this:
```csharp
    [TestCase("Some test case", 1)]
    public int ExampleTestCase()
    {
        return 1;
    }
```

Now when we know what should our function return, we are able to create different variatons of this test by passing more TestCases using the same method. To show you better how it looks, I will simply past here screenshot directly from IDE:
![image](https://user-images.githubusercontent.com/26775310/179295666-ce9ae076-ee7f-4749-9354-35b349f9aff4.png)
As you can see, now we can add as many parameters to the test case as we want and run the same test with different data sets.