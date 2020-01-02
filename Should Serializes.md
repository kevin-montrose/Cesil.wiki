# ShouldSerializes

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`ShouldSerialize`](TODO) class represents a callback that occurs prior to serializing a member into a cell, and allows suppression decisions to be made on a per-row basis.  [`ShouldSerializes`](TODO) are only used during static serialization.

The name is taken from the [`ShouldSerializeXXX()` pattern introduced by Windows Forms](https://docs.microsoft.com/en-us/dotnet/framework/winforms/controls/defining-default-values-with-the-shouldserialize-and-reset-methods), and adopted by other serializers in the .NET world (like System.XML, and protobuf-net).

<a name="backers" />

# Supported Backers

[`ShouldSerialize`](TODO) instances can be backed by methods, and delegates.

<a name="delegates" />

## Delegates

A [`ShouldSerialize`](TODO) may be backed by two different types of delegates:

 - delegates of the form `bool Name(in WriteContext)`
 - delegates of the form `bool Name(RowType, in WriteContext)`

They differ by whether or not they take the row being serialized as a parameter.

If a delegate backing a [`ShouldSerialize`](TODO) returns `false`, the associated member will not be written for the current row.

Cesil provides [`StaticShouldSerializeDelegate`](TODO), [`ShouldSerializeDelegate<TRow>`](TODO) and [`ShouldSerialize.ForDelegate<...>(...))`](TODO) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`ShouldSerialize`](TODO), provided it is logically equivalent to [`StaticShouldSerializeDelegate`](TODO) or [`ShouldSerializeDelegate<TRow>`](TODO).

<a name="methods" />

## Methods

A [`ShouldSerialize`](TODO) can be backed by many different kinds of [`MethodInfo`](TODO).

All supported methods must have a boolean return.

A static method:

 - have zero parameters or
 - have one parameter of the row type or
 - have one parameter of type `in WriteContext` or
 - have two parameters, the first of the row type and the second of type `in WriteContext`

An instance method must:

 - be on the row type and take zero parameters or
 - be on the row type and take one parameter of type `in WriteContext`

Use the [`ShouldSerialize.ForMethod(MethodInfo)`](TODO) method to create a [`ShouldSerialize`](TODO) backed by a method.  You can also explicitly cast any [`MethodInfo`](TODO) to a [`ShouldSerialize`](TODO), provided it follows the above rules.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) [`MethodInfo`](TODO), and [`Delegate`](TODO) to [`ShouldSerialize`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`ShouldSerialize`](TODO), but differ by allowing `null`  values.