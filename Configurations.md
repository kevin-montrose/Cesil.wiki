# Configurations

- [Introduction](#introduction)
- [Creating Configurations](#creating)
- [Thread Safety](#thread-safety)

<a name="introduction" />

# Introduction

Cesil distinguishes between [[`Options`|Options]] and configurations:

 - A set of [[`Options`|Options]] described the format being read or written
 - A configuration binds a set of [[`Options`|Options]] to a type

Cesil supports binding static types, and to .NET's `dynamic` (a ["static dynamic type"](TODO)).

Once bound, a configuration is responsible for creating readers and writers.  Cesil represents a bound configuration with the [`IBoundConfiguration<T>`](TODO) interface.

<a name="creating" />

# Creating Configurations

All methods for creating [`IBoundConfiguration<T>`](TODO) are on [`Configuration`](TODO).

To bind to a static type `T`, call [`Configuration.For<T>()`](TODO) to use default [`Options.Default`](TODO) for [[`Options`|Options]] or [`Configuration.For<T>(Options)`](TODO) to use custom [[`Options`|Options]].

To bind to `dynamic`, call [`Configuration.ForDynamic()`](TODO) to use default [`Options.Default`](TODO) for [[`Options`|Options]] or [`Configuration.ForDynamic(Options)`](TODO) to use custom [[`Options`|Options]].

<a name="thread-safety" />

# Thread Safety

All of the members of `Configuration` are thread safe, as are the members on the returned [`IBoundConfiguration<T>`](TODO) instances.