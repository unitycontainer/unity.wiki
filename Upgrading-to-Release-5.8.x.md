# Upgrading to Unity 5.8.x

Unity 5.8.0 adds support for nesting generic types when resolving collections (arrays and enumerables). 

## Problem

Unity has build in support for ``IEnumerable<>``, ``Array`` ( ``type[]`` ), ``Func<>``, and ``Lazy<>``. Theoretically it should be able to recognize these types and properly resolve them individually and in combination. Unfortunately it did not do so. For example if you registered several interfaces like this:
```C#
RegisterType<IService, Service>("1");
RegisterType<IService, Service>("2");
RegisterType<IService, Service>("3");
RegisterType<IService, Service>();
```
resolving enumerable in combination with generic will resolve incorrectly:
```C#
Resolve<Lazy<IEnumenrable<type>>>  - resolve correctly
Resolve<IEnumenrable<Lazy<type>>>  - resolve empty 
```

## The Fix
Release v5.8.0 fixes resolution of collections of generic and array types and Lazy collections of items. This will now work fine:
```C#
Resolve<Lazy<IEnumenrable<type>>>
Resolve<IEnumenrable<Lazy<type>>>

Resolve<Lazy<type[]>>
Resolve<Lazy<type>[]>

Resolve<IEnumerable<Lazy<Func<IService>>>>()
Resolve<IEnumerable<Func<Lazy<IService>>>>()

Resolve<Lazy<Func<IService>>[]>()
Resolve<Func<Lazy<IService>>[]>()
```

The logic behind resolving collections is to find type to enumerate and get all registrations for it no matter how deep in generics tree. Enumerated type could be:
- Non generic (Constructed Generic) type
- Explicitly registered type

So, in this example
```C#
RegisterType<IService, Service>("1");
RegisterType<IService, Service>("2");
RegisterType<IService, Service>("3");
RegisterType<IService, Service>();

Resolve<IEnumerable<Func<Lazy<IService>>>>();
```
Unity will recognize ``IService`` as registered type and enumerate four instances of ``Func<Lazy<IService>>``. 

But if you look at this example:

```C#
RegisterType<IService, Service>("1");
RegisterType<IService, Service>("2");
RegisterType<IService, Service>("3");
RegisterType<IService, Service>();

RegisterType(typeof(IFoo<>), typeof(Foo<>));  <-- note this registraton

Resolve<IEnumerable<IFoo<IService>>>();
```
Returned result is different! Adding registration for IFoo changes enumerable type to IFoo. This resolution will only return one item.

## Breaking change

Sometimes you do want Unity to ignore a generic when it resolves collections similar to how it deals with ``Lazy`` and ``Func``. Suppose in example above you want Unity to resolve all four of IService instances wrapped in ``IFoo``.
To do so you would have to make ``IFoo<>`` a **Built-In** type of the container.

It could be simply done by creating either [IBuildPlanCreatorPolicy](https://github.com/unitycontainer/examples/blob/master/src/Extending%20Unity/BuildPlanCreator/FooBuildPlanCreatorPolicy.cs) or [IBuildPlanPolicy](https://github.com/unitycontainer/examples/blob/master/src/Extending%20Unity/BuildPlan/FooBuildPlanPolicy.cs) factories. 
There are just a few steps you need to follow:
- Create factory for the generic (See example for [IBuildPlanCreatorPolicy](https://github.com/unitycontainer/examples/blob/master/src/Extending%20Unity/BuildPlanCreator/FooBuildPlanCreatorPolicy.cs) or [IBuildPlanPolicy](https://github.com/unitycontainer/examples/blob/master/src/Extending%20Unity/BuildPlan/FooBuildPlanPolicy.cs) )
- Create and extension to get access to Unity internal policies and register your factory (See example [IBuildPlanCreatorPolicy](https://github.com/unitycontainer/examples/blob/master/src/Extending%20Unity/BuildPlanCreator/FooUnityExtension.cs) or  [IBuildPlanPolicy](https://github.com/unitycontainer/examples/blob/master/src/Extending%20Unity/BuildPlan/FooUnityExtension.cs))
- Register your extension with ``UnityContainer``


For examples of how it should be done please follow [this link](https://github.com/unitycontainer/examples/tree/master/src/Extending%20Unity).
