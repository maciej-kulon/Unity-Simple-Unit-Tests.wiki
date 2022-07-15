# Attributes definitions

`[TestClass(string testGroupName)]`
Add this attribute to class which will represent one test group.

`[TestSetup]`
With this attribute you can tag a method which will prepare UnityEngine to perform test cases. I use it for entering playmode.

`[BeforeEveryTest]`
This attribute allows you to set a method which will be called before every particular TestCase in this TestClass.

`[BeforeEveryTest]`
Same as previous one, but it runs after TestCase.
 
`[TestCleanup]`
Opposite of `[TestSetup]`, use it to clean up after your test cases. For instance, exit PlayMode.
