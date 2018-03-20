# Upgrading to Release v5.2.1

This release fundamentally changes how types are registered with Unity. The rationale behind this change is [this issue](https://github.com/unitycontainer/container/issues/35).

### The problem

To explain the problem please look at this example. Prior to this release registering singleton ``ILogger`` service like this: 
```C#
container.RegisterType<ILogger, MockLogger>(new ContainerControlledLifetimeManager(), new InjectionConstructor());
```
would create two registrations: 
1. A mapping between ``ILogger`` to ``MockLogger``
2. A singleton registration for ``MockLogger`` with default constructor.

Calling ``container.Resolve<ILogger>()`` resolves singleton instance of **MockLogger** as expected, and resolving type **MockLogger** ``container.Resolve<MockLogger>()`` would resolve **the same** instance of **MockLogger**. Both **ContainerControlledLifetimeManager** and **InjectionConstructor** would be associated with **MockLogger** registration.


Suppose you want to resolve a new **MockLogger** whenever it is resolved directly like this  ``container.Resolve<MockLogger>()``. To do so you would create another registration just for the **MockLogger**:
```C#
container.RegisterType<MockLogger>(new TransientLifetimeManager());
```
So, now when you call ``container.Resolve<MockLogger>()`` it resolves new instance of the **MockLogger** class and uses constructor with longest list of parameters. All is well and as expected. But now if you try to resolve ``container.Resolve<ILogger>()`` it is no longer returns singleton instance of the **MockLogger**. Now it also returns new **MockLogger** created with constructor with longest list of parameters.
The subsequent registration overwritten all information associated with ``ILogger``.

### The solution

Release 5.2.1 fixes this behavior. Now all information passed to Unity during registration is stored with ``FromType`` instead of ``ToType``. So registering type like this:
```C#
container.RegisterType<ILogger, MockLogger>(new ContainerControlledLifetimeManager(), new InjectionConstructor());
```
creates just one registration ``ILogger`` and associates **LifetimeManager** and all provided **InjectionMemebers** with it. At this point  **MockLogger** is still unregistered. 

So, think about it as a ``RegisteredType`` and ``MappedTo`` type. If you look at initial example:
```C#
container.RegisterType<ILogger, MockLogger>(new ContainerControlledLifetimeManager());
```
``ILogger`` - is a registered type and ContainerControlledLifetimeManager is associated with this type, as well as any ``InjectionMembers`` you provide during registration. 

## Breaking changes

This release breaks a lot of registrations. Anything relaying on TypeTo being registered in mappings will fail. For example:
```C#
container.RegisterType<ILogger, MockLogger>(new ContainerControlledLifetimeManager());

Assert.AreSame( container.Resolve<ILogger>(), container.Resolve<MockLogger>()) <-- Will fail now
```
 This could be easily fixed by slightly modifying how types are registered. If you want TypeTo to be available independently you could register it like this:
```C#
container.RegisterType<MockLogger>(new ContainerControlledLifetimeManager());
container.RegisterType<ILogger, MockLogger>();

Assert.AreSame( container.Resolve<ILogger>(), container.Resolve<MockLogger>()) <-- Passes
```
This applies to anything you registering with the type: factories, injection members, interceptors, etc.

## Fixing

With some creative searching and sorting these breaking registrations could be identified statically, without running the code. The key is to look for registrations with same TypeTo type. If you see multiple registrations registering same type as implementation type and at least one of them has non transient lifetime it is a good indicator that it might fail after update:
```C#
container.RegisterType<ILogger, Logger>(new ContainerControlledLifetimeManager());
...
container.RegisterType<IOtherLogger, Logger>();
```
To fix just add individual registration for implementation type with proper lifetime manager like so:
```C#
container.RegisterType<Logger>(new ContainerControlledLifetimeManager());
...
container.RegisterType<ILogger, Logger>();
...
container.RegisterType<IOtherLogger, Logger>();
```
Make sure it is registered before other mappings.

 

