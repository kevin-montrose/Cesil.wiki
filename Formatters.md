# Formatters

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Defaults](#defaults)
 - [Chaining With `Else(Formatter)`](#chaining)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) class provides a way to control exactly what characters are written when serializing a cell of a particular type.  Formatters are used in both static and dynamic serialization - in static serialization a [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) is specified for an entire column, while in dynamic serialization the [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) can vary per-cell.

There are a number of [[Default Formatters|Default Formatters]] provided by Cesil, which may be adequate for your needs.  They can be obtained with [`Formatter.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_GetDefault_TypeInfo_).

<a name="backers" />

# Supported Backers

[`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) instances can be backed by methods and delegates.  Both return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) the fallback will be tried.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(FormattingType, in WriteContext, IBufferWriter<char>)` can back a [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html).

Cesil provides [`FormatterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.FormatterDelegate-1.html) and [`Formatter.ForDelegate<TValue>(FormatterDelegate<TValue>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_ForDelegate__1_Cesil_FormatterDelegate___0__) which conform to this form.  You can also explicitly cast any delegate to [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html), provided it is logically equivalent to [`FormatterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.FormatterDelegate-1.html).

If a delegate backed [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) returns `false`, the [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) configured by [`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) that exposes the same interface as [`FormatterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.FormatterDelegate-1.html) can back a [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 3 parameters
   - The first parameter can be any type
   - The second parameter must be [`in WriteContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html)
   - The third parameter must be [`IBufferWriter<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1?view=netcore-3.0)

If a method backed [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) returns `false`, the [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) configured by [`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) (if any) will be tried next.

<a name="defaults" />

# Defaults

Cesil provides a number of [[Default Formatters|Default Formatters]], obtainable with [`Formatter.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_GetDefault_TypeInfo_).

These [`Formatters`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) all correctly report failure, and thus support [chaining](#chaining).

<a name="chaining" />

# Chaining With `Else(Formatter)`

[`Formatters`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) can fail, indicated by it's backer returning `false`.  If Cesil cannot format a value, an exception will be raised.

To try another [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) after one fails, you chain them with the [`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) method.  [`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) specifies which [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) to try if the current one fails.

In order to support this behavior, a failing [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) must not write to the [`IBufferWriter<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1?view=netcore-3.0).  Requesting a `Span<char>` or `Memory<char>` does not count as a write, [`Advance(int)`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1.advance?view=netcore-3.0#System_Buffers_IBufferWriter_1_Advance_System_Int32_) "commits" to writing.  Be aware of helper methods that call [`Advance(int)`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1.advance?view=netcore-3.0#System_Buffers_IBufferWriter_1_Advance_System_Int32_) internally, as they may write even in a failure case.

[`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) returns a new [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html), the original is not modified.

If a [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) already has a fallback [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) specified, the one passed to [`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) will be tried after all the others have failed.  Conceptually, [`Else(Formatter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_Else_Cesil_Formatter_) adds a [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html), but differ by allowing `null`  values.