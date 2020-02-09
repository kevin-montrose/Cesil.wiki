# Setters

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Constructor Parameters](#cons-parameters)
   - [Delegates](#delegates)
   - [Fields](#fields)
   - [Methods](#methods)
   - [Properties](#properties)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) class provides a way to control how a value read from a cell is assigned to a member during deserialization.  [`Setters`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) are used during static and dynamic deserialization.

<a name="backers" />

# Supported Backers

[`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) instances can be backed by methods, fields, constructor parameters, and delegates.  All backers directly take a value, there is no notion of failure.

<a name="cons-parameters" />

## Constructor Parameters

A [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) can be backed by a parameter to a constructor, provided that the constructor is also used to back the [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) returned by the associated [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html).

Use the [`Setter.ForConstructorParameter(ParameterInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html#Cesil_Setter_ForConstructorParameter_ParameterInfo_) method to create a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) backed by a constructor parameter.  You can also explicitly cast any [`ParameterInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.parameterinfo?view=netcore-3.0) to a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html).

<a name="delegates" />

## Delegates

A [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) may be backed by two different types of delegates:

 - delegates of the form `void Name(Value, in ReadContext)`
 - delegates of the form `void Name(RowType, ValueType, in ReadContext)`

They differ by whether or not they take the row being deserialized as a parameter.

Cesil provides [`StaticSetterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticSetterDelegate-1.html), [`SetterDelegate<TRow, TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.SetterDelegate-2.html) and [`Setter.ForDelegate<...>(...))`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html#Cesil_Setter_ForDelegate__1_Cesil_StaticSetterDelegate___0__) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html), provided it is logically equivalent to [`StaticSetterDelegate<TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.StaticSetterDelegate-1.html) or [`SetterDelegate<TRow, TValue>`](https://kevin-montrose.github.io/Cesil/api/Cesil.SetterDelegate-2.html).

<a name="fields" />

## Fields

Any [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0) may back a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html).  If it is an instance field, it must be on the row type or a type it is assignable to.

Use the [`Setter.ForField(FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html#Cesil_Setter_ForField_FieldInfo_) method to create a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) backed by a field.  You can also explicitly cast any [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0) to a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html).

<a name="methods" />

## Methods

A [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) can be backed by many different kinds of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0).

All supported methods must have a void return.

A static method must do one of the following:

 - take a single parameter of the value or
 - take two parameters, the first being the row and the second being the value or
 - take two parameters, the first being the value and the second being an `in ReadContext` or
 - take three parameters, the first being the row, the second being the value, and the third being a `in ReadContext`

An instance method must do one of the following:

 - be on the row type and take a single parameter of the value
 - be on the row type and take two parameters, the value and an `in ReadContext`

Use the [`Setter.ForMethod(MethodInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html#Cesil_Setter_ForMethod_MethodInfo_) method to create a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) backed by a method.  You can also explicitly cast any [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) to a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html), provided it follows the above rules.

<a name="properties" />

## Properties

There is a convenience method of [`Setter.ForProperty(PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html#Cesil_Setter_ForProperty_PropertyInfo_) for backing a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) with a property.

It is logically equivalent to passing a property's `set` method to [`Setter.ForMethod(MethodInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html#Cesil_Setter_ForMethod_MethodInfo_).

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) of [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0), [`ParameterInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.parameterinfo?view=netcore-3.0), and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html), but differ by allowing `null`  values.