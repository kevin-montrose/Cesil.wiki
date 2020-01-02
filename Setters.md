# Setters

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Delegates](#delegates)
   - [Fields](#fields)
   - [Methods](#methods)
   - [Properties](#properties)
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

 - delegates of the form `void Name(Value, in ReadContext)`
 - delegates of the form `void Name(RowType, ValueType, in ReadContext)`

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

A static method must do one of the following:

 - take a single parameter of the value or
 - take two parameters, the first being the row and the second being the value or
 - take two parameters, the first being the value and the second being an `in ReadContext` or
 - take three parameters, the first being the row, the second being the value, and the third being a `in ReadContext`

An instance method must do one of the following:

 - be on the row type and take a single parameter of the value
 - be on the row type and take two parameters, the value and an `in ReadContext`

Use the [`Setter.ForMethod(MethodInfo)`](TODO) method to create a [`Setter`](TODO) backed by a method.  You can also explicitly cast any [`MethodInfo`](TODO) to a [`Setter`](TODO), provided it follows the above rules.

<a name="properties" />

## Properties

There is a convenience method of [`Setter.ForProperty(PropertyInfo)`](TODO) for backing a `Setter` with a property.

It is logically equivalent to passing a properties `set` method to [`Setter.ForMethod(MethodInfo)`](TODO).

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) [`MethodInfo`](TODO), [`FieldInfo`](TODO) and [`Delegate`](TODO) to [`Setter`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Setter`](TODO), but differ by allowing `null`  values.