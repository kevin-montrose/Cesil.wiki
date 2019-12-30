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

The [`Formatter`](TODO) class provides a way to control exactly what characters are written when serializing a cell of a particular type.  Formatters are used in both static and dynamic serialization - in static serialization a [`Formatter`](TODO) is specified for an entire column, while in dynamic serialization the [`Formatter`](TODO) can vary per-cell.

There are a number of [[Default Formatters|Default Formatters]] provided by Cesil, which may be adequate for your needs.  They can be obtained with [`Formatter.GetDefault(TypeInfo)`](TODO).

<a name="backers" />

# Supported Backers

[`Formatter`](TODO) instances can be backed by methods and delegates.  Both return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(Formatter)`](TODO) the fallback will be tried.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(FormattingType, in WriteContext, IBufferWriter<char>)` can back a [`Formatter`](TODO).

Cesil provides [`FormatterDelegate<TValue>`](TODO) and [`Formatter.ForDelegate<TValue>(FormatterDelegate<TValue>)`](TODO) which conform to this form.  You can also explicitly cast any delegate to [`Formatter`](TODO), provided it is logically equivalent to [`FormatterDelegate<TValue>`](TODO).

If a delegate backed [`Formatter`](TODO) returns `false`, the [`Formatter`](TODO) configured by [`Else(Formatter)`](TODO) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](TODO) that exposes the same interface as [`FormatterDelegate<TValue>`](TODO) can back a [`Formatter`](TODO).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 3 parameters
   - The first parameter can be any type
   - The second parameter must be `in WriteContext`
   - The third parameter must be `IBufferWriter<char>`

If a method backed [`Formatter`](TODO) returns `false`, the [`Formatter`](TODO) configured by [`Else(Formatter)`](TODO) (if any) will be tried next.

<a name="defaults" />

# Defaults

Cesil provides a number of [[Default Formatters|Default Formatters]], obtainable with [`Formatter.GetDefault(TypeInfo)`](TODO).

These [`Formatters`](TODO) all correctly report failure, and thus support [chaining](#chaining).

<a name="chaining" />

# Chaining With `Else(Formatter)`

[`Formatters`](TODO) can fail, indicated by it's backer returning `false`.  If Cesil cannot format a value, an exception will be raised.

To try another [`Formatter`](TODO) after one fails, you chain them with the [`Else(Formatter)`](TODO) method.  [`Else(Formatter)`](TODO) specifies which [`Formatter`](TODO) to try if the current one fails.

In order to support this behavior, a failing [`Formatter`](TODO) must not write to the [`IBufferWriter<char>`](TODO).  Requesting a `Span<char>` or `Memory<char>` does not count as a write, `Advance(int)` "commits" to writing.  Be aware of helper methods that call `Advance(int)` internally, as they may write even in a failure case.

[`Else(Formatter)`](TODO) returns a new [`Formatter`](TODO), the original is not modified.

If a [`Formatter`](TODO) already has fallback [`Formatter`](TODO) specified, the one passed to [`Else(Formatter)`](TODO) will be tried after all the others have failed.  Conceptually, [`Else(Formatter)`](TODO) adds a [`Formatter`](TODO) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) [`MethodInfo`](TODO), and [`Delegate`](TODO) to [`Formatter`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Formatter`](TODO), but differ by allowing `null`  values.