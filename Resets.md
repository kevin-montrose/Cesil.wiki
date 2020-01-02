# Resets

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`Reset`](TODO) class represents a callback that occurs prior to setting a member during deserialization.  [`Resets`](TODO) are only used during static deserialization.

The name is taken from the [`ResetXXX()` pattern introduced by Windows Forms](https://docs.microsoft.com/en-us/dotnet/framework/winforms/controls/defining-default-values-with-the-shouldserialize-and-reset-methods), and adopted by other deserializers in the .NET world (like System.XML, and protobuf-net).

<a name="backers" />

# Supported Backers

[`Reset`](TODO) instances can be backed by methods, and delegates.

<a name="delegates" />

## Delegates

A [`Reset`](TODO) may be backed by two different types of delegates:

 - delegates of the form `void Name(in ReadContext)`
 - delegates of the form `void Name(RowType, in ReadContext)`

They differ by whether or not they take the row being deserialized as a parameter.

Cesil provides [`StaticResetDelegate`](TODO), [`ResetDelegate<TRow>`](TODO) and [`Reset.ForDelegate<...>(...))`](TODO) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`Reset`](TODO), provided it is logically equivalent to [`StaticResetDelegate`](TODO) or [`ResetDelegate<TRow>`](TODO).

<a name="methods" />

## Methods

A [`Reset`](TODO) can be backed by many different kinds of [`MethodInfo`](TODO).

All supported methods must have a void return.

A static method must either:

 - have zero parameters or
 - have one parameter of the row type or
 - have one parameter of `in ReadContext` type or
 - have two parameters, the first of the row type and the second of `in ReadContext` type

An instance method must:

 - be on the row type and have zero parameters
 - be on the row tyep, and take a single `in ReadContext` parameter

Use the [`Reset.ForMethod(MethodInfo)`](TODO) method to create a [`Reset`](TODO) backed by a method.  You can also explicitly cast any [`MethodInfo`](TODO) to a [`Reset`](TODO), provided it follows the above rules.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) [`MethodInfo`](TODO), and [`Delegate`](TODO) to [`Reset`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Reset`](TODO), but differ by allowing `null`  values.