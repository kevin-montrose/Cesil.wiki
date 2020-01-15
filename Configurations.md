# Configurations

- [Introduction](#introduction)
- [Creating Configurations](#creating)
- [Thread Safety](#thread-safety)

<a name="introduction" />

# Introduction

Cesil distinguishes between [[Options|Options]] and configurations:

 - A set of [[Options|Options]] describes the format being read or written
 - A configuration binds a set of [[Options|Options]] to a type

Cesil supports binding to static types, and binding to .NET's `dynamic` (a ["static dynamic type"](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/types/using-type-dynamic)).

Once bound, a configuration is responsible for creating readers and writers.  Cesil represents a bound configuration with the [`IBoundConfiguration<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) interface.

<a name="creating" />

# Creating Configurations

All methods for creating [`IBoundConfiguration<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) are on [`Configuration`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html).

To bind to a static type `T` call [`Configuration.For<T>()`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_For__1) (to use default [`Options.Default`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_Default) for [[Options|Options]]), or call [`Configuration.For<T>(Options)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_For__1_Cesil_Options_) (to use custom [[Options|Options]]).

To bind to `dynamic` call [`Configuration.ForDynamic()`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_ForDynamic) (to use default [`Options.DynamicDefault`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_DynamicDefault) for [[Options|Options]]), or call [`Configuration.ForDynamic(Options)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_ForDynamic_Cesil_Options_) (to use custom [[Options|Options]]).

<a name="thread-safety" />

# Thread Safety

All of the members of `Configuration` are thread safe, as are the members on the returned [`IBoundConfiguration<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) instances.