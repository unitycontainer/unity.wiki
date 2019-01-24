Starting with version 5.9.0 Unity package will only contain Unity.Abstractions and Unity.Container packages. 

All other packages will be available as individual NuGet packages

## Breaking change

Some extension methods have been moved out of the Unity nuget package and have been moved into their own individual packages.

For example, the following code will no longer work
```C#
Container = new UnityContainer();
Container.LoadConfiguration();
```
You will receive an error that the namespace **Microsoft.Practices.Unity.Configuration** no longer exists in your using statements.

## The Fix

To fix this and similar problems, add the required nuget packages separately.

For the example above, add nuget package **Unity.Configuration**





_This wiki created with help from [quintonn](https://github.com/quintonn)_