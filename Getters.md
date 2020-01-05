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

The [`Getter`](TODO) class provides a way to control how a value for a cell is read during serialization.  Getters are used in static serialization and in dynamic serialization if the type serialized is not "Dynamic Language Runtime (DLR) aware."

<a name="backers" />

# Supported Backers

[`Getter`](TODO) instances can be backed by methods, fields, and delegates.  All backers directly return a value, there is no notion of failure.

<a name="delegates" />

## Delegates

A [`Getter`](TODO) may be backed by two different types of delegates:

 - delegates of the form `DesiredType Name(in WriteContext)`
 - delegates of the form `DesiredType Name(RowType, in WriteContext)`

They differ by whether or not they take the row being serialized as a parameter.

Cesil provides [`StaticGetterDelegate<TValue>`](TODO), [`GetterDelegate<TRow, TValue>`](TODO) and [`Getter.ForDelegate<...>(...))`](TODO) overloads which conform to these forms.  You can also explicitly cast any delegate to a [`Getter`](TODO), provided it is logically equivalent to [`StaticGetterDelegate<TValue>`](TODO) or [`GetterDelegate<TRow, TValue>`](TODO).

<a name="fields" />

## Fields

Any [`FieldInfo`](TODO) may back a [`Getter`](TODO).  If it is an instance field, it must be on the row type or a type it is assignable to.

Use the [`Getter.ForField(FieldInfo)`](TODO) method to create a [`Getter`](TODO) backed by a field.  You can also explicit cast any [`FieldInfo`](TODO) to a [`Getter`](TODO).

<a name="methods" />

## Methods

A [`Getter`](TODO) can be backed by many different kinds of [`MethodInfo`](TODO).

All supported methods must return a non-void value.

A static method must either:

 - have zero parameters or
 - have one parameter of the row type or
 - have one parameter of type `in WriteContext` or
 - have two parameters, the first of the row type and the second of `in WriteContext`

An instance method must:

 - be on the row type and have zero parameters
 - be on the row type and have a single parameter of `in WriteContext`

Use the [`Getter.ForMethod(MethodInfo)`](TODO) method to create a [`Getter`](TODO) backed by a method.  You can also explicitly cast any [`MethodInfo`](TODO) to a [`Getter`](TODO), provided it follows the above rules.

<a name="properties" />

## Properties

There is a convenience method of [`Getter.ForProperty(PropertyInfo)`](TODO) for backing a `Getter` with a property.

It is logically equivalent to passing a properties `get` method to [`Getter.ForMethod(MethodInfo)`](TODO).

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) of [`MethodInfo`](TODO), [`FieldInfo`](TODO) and [`Delegate`](TODO) to [`Getter`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`Getter`](TODO), but differ by allowing `null`  values.