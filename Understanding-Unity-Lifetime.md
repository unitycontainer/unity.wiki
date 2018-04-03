# Registration of Lifetime Managers

## Default behavior

The Unity container manages the creation and resolution of objects based on a lifetime you specify when you register the type, and uses the transient lifetime if you do not specify anything for your type registration.

When you register a type in configuration, or by using the ``RegisterType`` method and do not explicitly specify lifetime manager, the default behavior is for the container to use a transient lifetime manager. It creates a new instance of the registered, mapped, or requested type each time you call the Resolve method or when the dependency mechanism injects instances into other classes. The container does not store a reference to the object.

Unity uses specific types that inherit from the ``LifetimeManager`` base class (collectively referred to as lifetime managers) to control how it stores references to object instances and how the container disposes of these instances.

When you register an existing object using the ``RegisterInstance`` method, the default behavior is for the container to take over management of the lifetime of the object you pass to this method using the ``ContainerControlledLifetimeManager``. This means that container maintains strong reference to the object and at the end of the container lifetime, the existing object is disposed.

## How registering lifetime works

Unity uses concepts of **Registered** type and **MappedTo** type.
When type is registered like this:
```C#
RegisterType<SomeType>(new ContainerControlledLifetimeManager());
```
everything is simple. Registered type is ``SomeType`` and Unity will resolve it as container controlled singleton.
If you register your type as a mapping between interface and a type like this:
```C#
RegisterType<IService, SomeType>();
```
Now registered type (used to be called ``FromType``) is ``IService``. Registration like this tells Unity that when ``ISerive`` is requested it should resolve it as ``SomeType`` and return it as ``ISerive``. 
When next time you call ``Resolve<ISerive>()`` Unity performs following tasks:

- Checks if ``SomeType`` is registered and if yes, resolve that registration
- If ``SomeType`` is not registered Unity creates it and returns to the caller

In the example above ``SomeType`` is registered as a container controlled singleton, so it will always resolve the same instance.

