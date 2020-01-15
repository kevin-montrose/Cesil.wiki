# ShouldSerializes

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) class represents a callback that occurs prior to serializing a member into a cell, and allows suppression decisions to be made on a per-row basis.  [`ShouldSerializes`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) are only used during static serialization.

The name is taken from the [`ShouldSerializeXXX()` pattern introduced by Windows Forms](https://docs.microsoft.com/en-us/dotnet/framework/winforms/controls/defining-default-values-with-the-shouldserialize-and-reset-methods), and adopted by other serializers in the .NET world (like System.XML, and protobuf-net).

<a name="backers" />

# Supported Backers

[`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) instances can be backed by methods, and delegates.

<a name="delegates" />

## Delegates

A [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) may be backed by two different types of delegates:

 - delegates of the form `bool Name(in WriteContext)`
 - delegates of the form `bool Name(RowType, in WriteContext)`

They differ by whether or not they take the row being serialized as a parameter.

If a delegate backing a [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) returns `false`, the associated member will not be written for the current row.

Cesil provides [`StaticShouldSerializeDelegate`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticShouldSerializeDelegate.html), [`ShouldSerializeDelegate<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerializeDelegate-1.html) and [`ShouldSerialize.ForDelegate<...>(...))`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html#Cesil_ShouldSerialize_ForDelegate_Cesil_StaticShouldSerializeDelegate_) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html), provided it is logically equivalent to [`StaticShouldSerializeDelegate`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticShouldSerializeDelegate.html) or [`ShouldSerializeDelegate<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerializeDelegate-1.html).

<a name="methods" />

## Methods

A [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) can be backed by many different kinds of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0).

All supported methods must have a boolean return.

A static method:

 - have zero parameters or
 - have one parameter of the row type or
 - have one parameter of type [`in WriteContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html) or
 - have two parameters, the first of the row type and the second of type [`in WriteContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html)

An instance method must:

 - be on the row type and take zero parameters or
 - be on the row type and take one parameter of type [`in WriteContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html)

Use the [`ShouldSerialize.ForMethod(MethodInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html#Cesil_ShouldSerialize_ForMethod_MethodInfo_) method to create a [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) backed by a method.  You can also explicitly cast any [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) to a [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html), provided it follows the above rules.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html), but differ by allowing `null`  values.