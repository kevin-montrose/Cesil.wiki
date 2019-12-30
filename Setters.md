# Setters

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Fields](#fields)
   - [Methods](#methods)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`Setter`](TODO) class provides a way to control how a value read from a cell is assigned during deserialization.  [`Setters`](TODO) are used during static and dynamic deserialization.

<a name="backers" />

# Supported Backers

[`Setter`](TODO) instances can be backed by methods, fields, and delegates.  All backers directly take a value, there is no notion of failure.

<a name="delegates" />

## Delegates

A [`Setter`](TODO) may be backed by two different types of delegates:

 - delegates of the form `void Name(Value)`
 - delegates of the form `void Name(RowType, ValueType)`

They differ by whether or not they take the row being deserialized as a parameter.

Cesil provides [`StaticSetterDelegate<TValue>`](TODO), [`SetterDelegate<TRow, TValue>`](TODO) and [`Setter.ForDelegate<...>(...))`](TODO) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`Setter`](TODO), provided it is logically equivalent to [`StaticSetterDelegate<TValue>`](TODO) or [`SetterDelegate<TRow, TValue>`](TODO).

<a name="fields" />

## Fields

Any [`FieldInfo`](TODO) may back a [`Setter`](TODO).  If it is an instance field, it must be on the row type or a type it is assignable to.

Use the [`Setter.ForField(FieldInfo)`](TODO) method to create a [`Setter`](TODO) backed by a field.  You can also explicit cast any [`FieldInfo`](TODO) to a [`Setter`](TODO).

<a name="methods" />

## Methods

A [`Setter`](TODO) can be backed by many different kinds of [`MethodInfo`](TODO).

All supported methods must have a void return.

A static method must either:

 - take a single parameter of the value
 - take two parameters, the first being the row and the second being the value

An instance method must:

 - take a single parameter of the value
 - must be on the row type

Use the [`Setter.ForMethod(MethodInfo)`](TODO) method to create a [`Setter`](TODO) backed by a method.  You can also explicitly cast any [`MethodInfo`](TODO) to a [`Setter`](TODO), provided it follows the above rules.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) [`MethodInfo`](TODO), [`FieldInfo`](TODO) and [`Delegate`](TODO) to [`Setter`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Setter`](TODO), but differ by allowing `null`  values.