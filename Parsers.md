# Parsers

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Constructors](#constructors)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Defaults](#defaults)
 - [Chaining With `Else(Parser)`](#chaining)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) class provides a way to map a sequence of characters to a instance of some type as part of deserializing a cell.  [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) is used as part of both static and dynamic deserialization.

<a name="backers" />

# Supported Backers

[`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) instances can be backed by constructors, methods, and delegates.

Delegates and methods return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) the fallback will be tried.

<a name="constructors" />

## Constructors

Two kinds of [`ConstructorInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0) can back a [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html).

 - [`ConstructorInfos`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0) that takes a single parameter of [`ReadOnlySpan<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.readonlyspan-1?view=netcore-3.0)
 - [`ConstructorInfos`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0) that takes two parameters, the first being [`ReadOnlySpan<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.readonlyspan-1?view=netcore-3.0) and the second [`in ReadContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html)

Constructors are assumed to never fail, and therefore will never fallback to another [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html).  If a constructor is failible, it should be wrapped in a method or delegate that detects failures and returns `false`.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(ReadOnlySpan<char>, in ReadContext, out DesiredValue)` can back a [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html).

Cesil provides [`ParserDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ParserDelegate-1.html) and [`Parser.ForDelegate<TOutput>(ParserDelegate<TOutput>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_ForDelegate__1_Cesil_ParserDelegate___0__) which conform to this form.  You can also explicitly cast any delegate to [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html), provided it is logically equivalent to [`ParserDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ParserDelegate-1.html).

If a delegate backed [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) returns `false`, the [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) configured by [`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) that exposes the same interface as [`ParserDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ParserDelegate-1.html) can back a [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 3 parameters
   - The first parameter must be [`ReadOnlySpan<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.readonlyspan-1?view=netcore-3.0)
   - The second parameter must be [`in ReadContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html)
   - The third parameter must be [`IBufferWriter<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1?view=netcore-3.0)

You can also explicitly cast any [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) to [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html), provided it is logically equivalent to [`ParserDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ParserDelegate-1.html).

If a method backed [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) returns `false`, the [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) configured by [`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) (if any) will be tried next.

<a name="defaults" />

# Defaults

Cesil provides a number of [[Default Parsers|Default Parsers]], obtainable with [`Parser.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_GetDefault_TypeInfo_).

These [`Parsers`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) all correctly report failure, and thus support [chaining](#chaining).

<a name="chaining" />

# Chaining With `Else(Parser)`

Delegate and method backed [`Parsers`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) can fail, and indicate that by returning `false`.  If Cesil cannot parse a character sequence, an exception is raised.

To try another [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) after one fails, you chain them with the [`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) method.  [`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) specifies which [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) to try if the current one fails.

[`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) returns a new [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html), the original is not modified.

If a [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) already has a fallback [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) specified, the one passed to [`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) will be tried after all the others have failed.  Conceptually, [`Else(Parser)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_Else_Cesil_Parser_) adds a [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), [`ConstructorInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0) and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html), but differ by allowing `null`  values.