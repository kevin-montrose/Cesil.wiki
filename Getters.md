# Getters

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Fields](#fields)
   - [Methods](#methods)
   - [Properties](#properties)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) class provides a way to control how a value for a cell is read during serialization.  Getters are used in static serialization and in dynamic serialization if the type serialized is not "Dynamic Language Runtime (DLR) aware."

<a name="backers" />

# Supported Backers

[`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) instances can be backed by methods, fields, and delegates.  All backers directly return a value, there is no notion of failure.

<a name="delegates" />

## Delegates

A [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) may be backed by two different types of delegates:

 - delegates of the form `DesiredType Name(in WriteContext)`
 - delegates of the form `DesiredType Name(RowType, in WriteContext)`

They differ by whether or not they take the row being serialized as a parameter.

Cesil provides [`StaticGetterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticGetterDelegate-1.html), [`GetterDelegate<TRow, TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.GetterDelegate-2.html) and [`Getter.ForDelegate<...>(...))`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html#Cesil_Getter_ForDelegate__1_Cesil_StaticGetterDelegate___0__) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html), provided it is logically equivalent to [`StaticGetterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticGetterDelegate-1.html) or [`GetterDelegate<TRow, TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.GetterDelegate-2.html).

<a name="fields" />

## Fields

Any [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0) may back a [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html).  If it is an instance field, it must be on the row type or a type it is assignable to.

Use the [`Getter.ForField(FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html#Cesil_Getter_ForField_FieldInfo_) method to create a [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) backed by a field.  You can also explicit cast any [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0) to a [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html).

<a name="methods" />

## Methods

A [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) can be backed by many different kinds of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0).

All supported methods must return a non-void value.

A static method must either:

 - have zero parameters or
 - have one parameter of the row type or
 - have one parameter of type `in WriteContext` or
 - have two parameters, the first of the row type and the second of `in WriteContext`

An instance method must:

 - be on the row type and have zero parameters
 - be on the row type and have a single parameter of `in WriteContext`

Use the [`Getter.ForMethod(MethodInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html#Cesil_Getter_ForMethod_MethodInfo_) method to create a [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) backed by a method.  You can also explicitly cast any [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) to a [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html), provided it follows the above rules.

<a name="properties" />

## Properties

There is a convenience method of [`Getter.ForProperty(PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html#Cesil_Getter_ForProperty_PropertyInfo_) for backing a `Getter` with a property.

It is logically equivalent to passing a property's `get` method to [`Getter.ForMethod(MethodInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html).

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0) and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html), but differ by allowing `null`  values.