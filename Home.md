### Contents

1. [Asynchronous Method Signatures](#asyncMethods)
2. [Injecting NancyContext into your Services](#injectingNancyContext)
3. [Customising RouteRegistrar Semantics](#customisingRegistrarSemantics)
4. [Release 2.3.0 Changelog](#release2_3_0)
5. [Release 2.1.0 Changelog](#release2_1_0)
6. [Release 2.0.0 Changelog](#release2_0_0)

<a name="asyncMethods" />

### 1. Asynchronous Method Signatures
The signatures of Service Methods that can be dispatched asynchronously are as follows:

```C#
    public async void VoidMethodDecoratedWithAsync(Request request);
    public async Task TaskMethodDecoratedWithAsync(Request request);
    public async Task<Response> TaskOfTMethodDecoratedWithAsync(Request request);

    public Task TaskMethodNotDecoratedWithAsync(Request request);
    public Task<Response> TaskOfTMethodNotDecoratedWithAsync(Request request);
```

Methods requiring Cancellation Tokens are also supported and these take the form:

```C#
    public async void VoidMethodDecoratedWithAsync(Request request, CancellationToken cancel);
    public async Task TaskMethodDecoratedWithAsync(Request request, CancellationToken cancel);
    public async Task<Response> TaskOfTMethodDecoratedWithAsync(Request request, CancellationToken cancel);

    public Task TaskMethodNotDecoratedWithAsync(Request request, CancellationToken cancel);
    public Task<Response> TaskOfTMethodNotDecoratedWithAsync(Request request, CancellationToken cancel);
```

Remember to return Task and Task&lt;T&gt; instances when they're hot, as discussed in the [Nancy Async Wiki](https://github.com/NancyFx/Nancy/wiki/Async).

Like their synchronous Service Method counterparts, asynchronous Service Methods returning void and Task will return a default response back into Nancy's pipeline; see the [RouteDispatchBuilder](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteDispatchBuilder.cs).WithDefaultResponse(...) method for customising this.

All other method signatures will be routed synchronously (if they're supported), unless you inject your own semantics into the [RouteRegistrar](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteRegistrar.cs) object graph as discussed below.

<a name="injectingNancyContext" />

### 2. Injecting NancyContext into your Services
Sometimes a [NancyContext](https://github.com/NancyFx/Nancy/blob/master/src/Nancy/NancyContext.cs)
will be required by a Service that needs to get at Per-Request constructs
which ordinarily would have been available to you if you were using regular
[NancyModule](https://github.com/NancyFx/Nancy/wiki/Exploring-the-nancy-module)-based
Routing.  A common scenario might be when using other Nancy Plugins, such as
[Nancy.Linker](https://github.com/horsdal/Nancy.Linker/).

A [NancyContext](https://github.com/NancyFx/Nancy/blob/master/src/Nancy/NancyContext.cs)
can be injected into your Service's constructor like any other dependency
that has been registered with Nancy's IoC Container.  However, since Contexts
are scoped Per-Request rather than at the Application level, the
[Bootstrapper](https://github.com/NancyFx/Nancy/wiki/Bootstrapper)
implementation needs to look something like:

```C#
    public class Bootstrapper: DefaultNancyBootstrapper
    {
        protected override void ConfigureRequestContainer(
		    TinyIoCContainer container, NancyContext context)
        {
            base.ConfigureRequestContainer(container, context);
            container.Register((ctx, args) => context);
            container.Register((ctx, args) =>
			    RouteRegistrarFactory.CreateDefaultInstance(ctx.Resolve));
        }

        ...
    }
```

Note that wiring in the
[RouteRegistrar](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteRegistrar.cs)
is not done in the ConfigureApplicationContainer() overload because its
Service Factory now has to be scoped Per-Request.  The
[NancyContext](https://github.com/NancyFx/Nancy/blob/master/src/Nancy/NancyContext.cs)
is effectively closed over as a Singleton for the duration of the Request
until the IoC Child Container dies.

<a name="customisingRegistrarSemantics" />

### 3. Customising RouteRegistrar Semantics
The [RouteRegistrar](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteRegistrar.cs) class provides the Facade by which the [Nancy.ServiceRouting](https://github.com/pete-restall/Nancy.ServiceRouting) library is hooked into [Nancy](https://github.com/NancyFx).  A default instance of the Facade can be created via [RouteRegistrarFactory](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteRegistrarFactory.cs).

Assuming it's been injected into your [NancyModule](https://github.com/NancyFx/Nancy/wiki/Exploring-the-nancy-module) - although it doesn't have to be - it can be tweaked to provide custom behaviour:

```C#
    public class ApiModule: NancyModule
    {
        public ApiModule(RouteRegistrar registrar)
        {
            registrar
                .WithDispatchContext(ctx => ctx
                    .WithServiceFactory(SomeFactoryMethod)
                    .WithDefaultResponse(SomeResponseReturnedForVoidMethods))
                .RegisterServiceInto(this, typeof(AwesomeService));
        }
    }
```

There are more customisations available but they are all accessed via the [RouteRegistrar](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteRegistrar.cs).WithDispatchContext(...) method.

<a name="release2_3_0" />

### 4. Release 2.3.0 Changelog
Added support for Custom Verbs, which are useful for adding meaning to RESTful service requests.

<a name="release2_1_0" />

### 5. Release 2.1.0 Changelog
The significant change for Version 2.1.0 is support for Named Routes, which are useful for automatically building URIs from Routes without the need for magic path strings to be scattered throughout code and Views.
* Added [NamedRouteAttribute](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/NamedRouteAttribute.cs) and associated boilerplate functionality to allow Named Routes
* Updated all dependent NuGet packages to their latest versions

<a name="release2_0_0" />

### 6. Release 2.0.0 Changelog
Version 2.0.0 adds support for asynchronous routing but introduces some breaking changes.  Unless you have implemented your own [IServiceMethodInvocation](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/IServiceMethodInvocation.cs), [IServiceRequestBinder](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/IServiceRequestBinder.cs) or [IServiceRouteResolver](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/IServiceRouteResolver.cs) based on [RouteAttributeServiceRouteResolver](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteAttributeServiceRouteResolver.cs) then you are unlikely to notice any differences from 1.0.0.

The notable breaking changes are:
  - [IServiceMethodInvocation](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/IServiceMethodInvocation.cs) method signatures changed
  - [IServiceRequestBinder](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/IServiceRequestBinder.cs) method signatures changed
  - [RouteAttributeServiceRouteResolver](https://github.com/pete-restall/Nancy.ServiceRouting/blob/master/Nancy.ServiceRouting/RouteAttributeServiceRouteResolver.cs) is now an abstract class used as the base class in a Template Pattern