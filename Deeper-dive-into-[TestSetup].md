Setup function should not have any parameters to be invoked properly. If you add some it will probably crash.

Example setup function:

```csharp
    [TestSetup]
    public void Setup()
    {
        EditorApplication.EnterPlaymode();
        TestScene = TestUtils.CreateScene()
            .WithName("PlayerResourcesTestScene")
            .WithGameObject<PlayerResources>("PlayerResources")
            .Construct();
        pRes = TestScene.GetRootGameObjects().First(s => s.name == "PlayerResources").GetComponent<PlayerResources>();
    }
```