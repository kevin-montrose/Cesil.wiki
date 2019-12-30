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

The [`Parser`](TODO) class provides a way to map a sequence of characters to a instance of some type as part of deserializing a cell.  [`Parser`](TODO) is used as part of both static and dynamic deserialization.

<a name="backers" />

# Supported Backers

[`Parser`](TODO) instances can be backed by constructors, methods, and delegates.

Delegates and methods return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(Parser)`](TODO) the fallback will be tried.

<a name="constructors" />

## Constructors

Two kinds of [`ConstructorInfo`](TODO) can back a [`Parser`](TODO).

 - [`ConstructorInfos`](TODO) that takes a single parameter of [`ReadOnlySpan<char>`](TODO)
 - [`ConstructorInfos`](TODO) that takes two parameters, the first being [`ReadOnlySpan<char>`](TODO) and the second `in ReadContext`

Constructors are assumed to never fail, and therefore will never fallback to another [`Parser`](TODO).  If a constructor is failible, it should be wrapped in a method or delegate that detects failures and returns `false`.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(ReadOnlySpan<char>, in ReadContext, out DesiredValue)` can back a [`Parser`](TODO).

Cesil provides [`ParserDelegate<TOutput>`](TODO) and [`Parser.ForDelegate<TOutput>(ParserDelegate<TOutput>)`](TODO) which conform to this form.  You can also explicitly cast any delegate to [`Parser`](TODO), provided it is logically equivalent to [`ParserDelegate<TOutput>`](TODO).

If a delegate backed [`Parser`](TODO) returns `false`, the [`Parser`](TODO) configured by [`Else(Parser)`](TODO) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](TODO) that exposes the same interface as [`ParserDelegate<TOutput>`](TODO) can back a [`Parser`](TODO).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 3 parameters
   - The first parameter must be [`ReadOnlySpan<char>`](TODO)
   - The second parameter must be `in ReadContext`
   - The third parameter must be `IBufferWriter<char>`

You can also explicitly cast any [`MethodInfo`](TODO) to [`Parser`](TODO), provided it is logically equivalent to [`ParserDelegate<TOutput>`](TODO).

If a method backed [`Parser`](TODO) returns `false`, the [`Parser`](TODO) configured by [`Else(Parser)`](TODO) (if any) will be tried next.

<a name="defaults" />

# Defaults

Cesil provides a number of [[Default Parsers|Default Parsers]], obtainable with [`Parser.GetDefault(TypeInfo)`](TODO).

These [`Parsers`](TODO) all correctly report failure, and thus support [chaining](#chaining).

<a name="chaining" />

# Chaining With `Else(Parser)`

Delegate and method backed [`Parsers`](TODO) can fail, and indicate that by returning `false`.  If Cesil cannot parse a character sequence, an exception is raised.

To try another [`Parser`](TODO) after one fails, you chain them with the [`Else(Parser)`](TODO) method.  [`Else(Parser)`](TODO) specifies which [`Parser`](TODO) to try if the current one fails.

[`Else(Parser)`](TODO) returns a new [`Parser`](TODO), the original is not modified.

If a [`Parser`](TODO) already has fallback [`Parser`](TODO) specified, the one passed to [`Else(Parser)`](TODO) will be tried after all the others have failed.  Conceptually, [`Else(Parser)`](TODO) adds a [`Parser`](TODO) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) [`MethodInfo`](TODO), [`ConstructorInfo`](TODO) and [`Delegate`](TODO) to [`Parser`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Parser`](TODO), but differ by allowing `null`  values.