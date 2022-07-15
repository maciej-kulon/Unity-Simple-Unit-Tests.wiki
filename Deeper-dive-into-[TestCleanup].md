Nothing special to talk about. Just like in case of TestSetup, function tagged with this attribute should not have any parameters. Thats all.

```csharp
    [TestCleanup]
    public void Cleanup()
    {
        EditorApplication.ExitPlaymode();
    }
```