# Open Questions

 - [Introduction](#introduction)
 - [Open Questions](#questions)
   * [`TypeInfo` VS `Type`](#typeinfo)
   * ["Static" Delegate Naming](#delegates)
   * [Chaining Of `Getter`, `Reset`, `Setter`, and `ShouldSerialize`](#chaining)
   * [Wrappers With `GetDefault(...)`](#defaults)
   * [Missing Supported Types](#types)
   * [Missing "Stream" Types](#streams)
   * [Nullable Reference Treatment](#nullable)
   * [Asynchronous Wrappers](#async-wrappers)
   * [Missing Extension Points](#extensions)

<a name="introduction" />

# Introduction

A number of pieces in Cesil's design are still "up for debate" while it is pre-1.0.  Some, and perhaps all, of these will eventually be discussed at length in a blog series.  For now, this document serves as a repository for future reference.

<a name="questions" />

# Open Questions

<a name="typeinfo" />

## [`TypeInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.typeinfo?view=netcore-3.0) VS [`Type`](https://docs.microsoft.com/en-us/dotnet/api/system.type?view=netcore-3.0)

For configuration purposes Cesil uses the [`TypeInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.typeinfo?view=netcore-3.0) class in preference of the [`Type`](https://docs.microsoft.com/en-us/dotnet/api/system.type?view=netcore-3.0) class.  [`TypeInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.typeinfo?view=netcore-3.0) is newer, and lacks a number of historical "mistakes" of [`Type`](https://docs.microsoft.com/en-us/dotnet/api/system.type?view=netcore-3.0) like array returns.

That said, [`TypeInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.typeinfo?view=netcore-3.0) requires extra calisthenics to use.

The open question is: Should Cesil interfaces use [`TypeInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.typeinfo?view=netcore-3.0), [`Type`](https://docs.microsoft.com/en-us/dotnet/api/system.type?view=netcore-3.0), or something else (perhaps both)?

<a name="delegates" />

## "Static" Delegate Naming

For the wrapper types [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html), [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html), [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html), and [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) Cesil defines multiple delegates that could back them, one that takes a row type and one that is "static" and takes no row type.

Cesil currently gives these "static" delegates a different name, [`StaticGetterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticGetterDelegate-1.html) vs [`GetterDelegate<TRow, TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.GetterDelegate-2.html) for example.  Another alternative would be to use overrides, and simply vary the number of parameters the delegate takes but keep the names the same.

The open question is: Should Cesil distinguish delegates purely on parameter counts, or should it stick to using different names?

<a name="chaining" />

## Chaining Of [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html), [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html), [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html), and [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html)

The wrapper types [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html), [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html), [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html), and [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) do not implement the `Else(...)` pattern that other wrappers ([`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html), [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html), [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html), and [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html)) do.

This is a consequence of all those concepts being inherited from "proper" .NET where failure is not considered.

While it is possible for consumers to construct their own chaining for these wrappers, Cesil could also offer this "out of the box" at the cost of some additional conceptual (and code, especially in the cases of [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) and [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html)) complexity.

The open question is: Should all wrapper types in Cesil support the `Else(...)` pattern?

<a name="defaults" />

## Wrappers With `GetDefault(...)`

[`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) and [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) wrappers have `GetDefault(...)` methods which return the "reasonable and expected" default for a given type - this happens coincides with what the [[Default Type Describer|Default Type Describer]] uses for parsing and formatting.

There's no particular reason that the equivalent `GetDefault(...)` methods couldn't be added to other wrappers, where the contract would be rough "whatever the [[Default Type Describer|Default Type Describer]] does for this member/type/etc."  That said, expected default behavior will probably be less clear to consumers for things other than parsing and formatting.

The open question is: Should all wrapper types in Cesil have a `GetDefault(...)` method?

<a name="types" />

## Missing Supported Types

Cesil has built in support for parsing and formatting:
 - Enums, including `[Flags]`
 - [`string`](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netcore-3.0)
 - [`Version`](https://docs.microsoft.com/en-us/dotnet/api/system.version?view=netcore-3.0)
 - [`bool`](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=netcore-3.0)
 - [`char`](https://docs.microsoft.com/en-us/dotnet/api/system.char?view=netcore-3.0)
 - [`DateTime`](https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=netcore-3.0)
 - [`DateTimeOffset`](https://docs.microsoft.com/en-us/dotnet/api/system.datetimeoffset?view=netcore-3.0)
 - [`byte`](https://docs.microsoft.com/en-us/dotnet/api/system.byte?view=netcore-3.0)
 - [`sbyte`](https://docs.microsoft.com/en-us/dotnet/api/system.sbyte?view=netcore-3.0)
 - [`short`](https://docs.microsoft.com/en-us/dotnet/api/system.uint16?view=netcore-3.0)
 - [`ushort`](https://docs.microsoft.com/en-us/dotnet/api/system.int16?view=netcore-3.0)
 - [`int`](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=netcore-3.0)
 - [`uint`](https://docs.microsoft.com/en-us/dotnet/api/system.uint32?view=netcore-3.0)
 - [`long`](https://docs.microsoft.com/en-us/dotnet/api/system.int64?view=netcore-3.0)
 - [`ulong`](https://docs.microsoft.com/en-us/dotnet/api/system.uint64?view=netcore-3.0)
 - [`float`](https://docs.microsoft.com/en-us/dotnet/api/system.single?view=netcore-3.0)
 - [`double`](https://docs.microsoft.com/en-us/dotnet/api/system.double?view=netcore-3.0)
 - [`decimal`](https://docs.microsoft.com/en-us/dotnet/api/system.decimal?view=netcore-3.0)
 - [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/system.guid?view=netcore-3.0)
 - [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/system.timespan?view=netcore-3.0)
 - [`Index`](https://docs.microsoft.com/en-us/dotnet/api/system.index?view=netcore-3.0)
 - [`Range`](https://docs.microsoft.com/en-us/dotnet/api/system.range?view=netcore-3.0)
 - [`Uri`](https://docs.microsoft.com/en-us/dotnet/api/system.uri?view=netcore-3.0)

The open question is: Are there any other types that Cesil should support by default?

<a name="streams" />

## Missing "Stream" Types

Cesil supports reading from:
 - [`TextReader`](https://docs.microsoft.com/en-us/dotnet/api/system.io.textreader?view=netcore-3.0)
 - [`ReadOnlySequence<byte|char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.readonlysequence-1?view=netcore-3.0)
 - [`PipeReader`](https://docs.microsoft.com/en-us/dotnet/api/system.io.pipelines.pipereader?view=dotnet-plat-ext-3.0)

Cesil supports writing to:
 - [`TextWriter`](https://docs.microsoft.com/en-us/dotnet/api/system.io.textwriter?view=netcore-3.0)
 - [`IBufferWriter<byte|char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1?view=netcore-3.0)
 - [`PipeWriter`](https://docs.microsoft.com/en-us/dotnet/api/system.io.pipelines.pipewriter?view=dotnet-plat-ext-3.0)

The open question is: Are there any other "stream" types that Cesil should support reading from or writing to?

<a name="nullable" />

## Nullable Reference Treatment

Cesil will deserialize null into a [C# 8 non-nullable reference type](https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references), as non-nullablility is a compile-time construct - the actual runtime value is perfectly nullable.  Put another way, while Cesil itself carries null annotations it's runtime behavior is nullability agnostic.

Cesil _could_ detect nullablility annotations and change it's behavior to match, though this puts consumers in an odd spot if the _consumer_ has not enabled nullable reference types but the type being read (or written) is from a package with annotations.  Concretely, Cesil could fail to set a member to null when the consumer writing the same null assignment would succeed - which would be quite odd behavior.

On the other hand, Cesil's current behavior makes it very easy to subvert non-null reference type checks.

This discussion is complicated by the fact that, at time of writing in 2020, most C# code is not nullable reference aware.  It seems reasonable to expect that Cesil will regularly be used in mix-nullable code bases.

The open question is: Should Cesil inspect nullable annotations and change it's default behavior to prevent `null` from being assigned to members bearing non-null annotations?

<a name="async-wrappers" />

## Asynchronous Wrappers

Cesil's has a number of wrapper types that abstract various parts of read and write operations.

All of these wrappers can only be backed by synchronous operations, ie. methods or delegates that block until completion.  While this it is obviously necessary to support synchronous operations, Cesil lacks any support for asynchronous [`Getters`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html), [`Formatters`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html), [`InstanceProviders`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html), [`Parsers`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html), [`Resets`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html), [`Setters`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html), and [`ShouldSerializes`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html).

Adding support for asynchronous wrappers would increase configuration complexity, but that would probably be manageable.  A bigger question would be how to handle the combination of asynchronous wrappers and synchronous reading and writing.  In all likelihood this would lead to cases where some kinds of [[Options|Options]] could only be used with async readers or writers.

There are three open questions:
 - Should Cesil allow wrappers to be backed by asynchronous delegates and methods?
 - If so, how should asynchronous wrappers in a synchronous context behave?
 - Finally, what sorts of return types should asynchronous wrappers support (that is, just `ValueTask` or maybe anything with a `GetAwaiter()` method)?

<a name="extensions" />

## Missing Extension Points

Cesil gives consumers ways to make decisions when readers and writers are created, when values are fetched, when values are written, when rows are created, when values are set on rows, before values are set on rows, when dynamic rows are converted, and when dynamic cells are converted.  Cesil also exposes lots of [[Contexts|Contexts]] during these operations, and allows for a consumer provided value to be passed alongside these contexts.

The open question is: Are there any extension points that are missing that Cesil should add?