# Resets

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html) class represents a callback that occurs prior to setting a member during deserialization.  [`Resets`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html) are only used during static deserialization.

The name is taken from the [`ResetXXX()` pattern introduced by Windows Forms](https://docs.microsoft.com/en-us/dotnet/framework/winforms/controls/defining-default-values-with-the-shouldserialize-and-reset-methods), and adopted by other deserializers in the .NET world (like System.XML, and protobuf-net).

<a name="backers" />

# Supported Backers

[`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html) instances can be backed by methods, and delegates.

<a name="delegates" />

## Delegates

A [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html) may be backed by two different types of delegates:

 - delegates of the form `void Name(in ReadContext)`
 - delegates of the form `void Name(RowType, in ReadContext)`

They differ by whether or not they take the row being deserialized as a parameter.

Cesil provides [`StaticResetDelegate`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticResetDelegate.html), [`ResetDelegate<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ResetDelegate-1.html) and [`Reset.ForDelegate<...>(...)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html#Cesil_Reset_ForDelegate__1_Cesil_ResetDelegate___0__) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html), provided it is logically equivalent to [`StaticResetDelegate`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticResetDelegate.html) or [`ResetDelegate<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.ResetDelegate-1.html).

<a name="methods" />

## Methods

A [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html) can be backed by many different kinds of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0).

All supported methods must have a void return.

A static method must either:

 - have zero parameters or
 - have one parameter of the row type or
 - have one parameter of [`in ReadContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html) type or
 - have two parameters, the first of the row type and the second of [`in ReadContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html) type

An instance method must:

 - be on the row type and have zero parameters
 - be on the row type, and take a single [`in ReadContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html) parameter

Use the [`Reset.ForMethod(MethodInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html#Cesil_Reset_ForMethod_MethodInfo_) method to create a [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html) backed by a method.  You can also explicitly cast any [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) to a [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html), provided it follows the above rules.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html), but differ by allowing `null`  values.