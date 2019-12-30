# Instance Providers

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Constructors](#constructors)
   - [Delegates](#delegates)
   - [Fields](#fields)
   - [Methods](#methods)
 - [Chaining With `Else(InstanceProvider)`](#chaining)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`InstanceProvider`](TODO) class provides a way to how new instances of a row are obtained during deserialization.  [`InstanceProviders`](TODO) are only used during static deserialization.

<a name="backers" />

# Supported Backers

[`InstanceProvider`](TODO) instances can be backed by constructors, methods, and delegates.

Delegates and methods return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(InstanceProvider)`](TODO) the fallback will be tried.

<a name="constructors" />

## Constructors

Only zero parameter constructors are can back [`InstanceProviders`](TODO), all other constructors must be mediated through a method or delegate.  You can create an [`InstanceProvider`](TODO) backed by a zero parameter constructor with the [`InstanceProvider.ForParameterlessConstructor(ConstructorInfo)`](TODO) method.

Constructors are assumed to never fail, and therefore will never fallback to another [`InstanceProvider`](TODO).  If a constructor is failible, it should be wrapped in a method or delegate that detects failures and returns `false`.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(in ReadContext, out DesiredType)` can back an [`InstanceProvider`](TODO).

Cesil provides [`InstanceProviderDelegate<TInstance>`](TODO) and [`DynamicRowConverter.ForDelegate<TInstance>(InstanceProviderDelegate<TInstance>)`](TODO) which conform to this form.  You can also explicitly cast any delegate to [`InstanceProvider`](TODO), provided it is logically equivalent to [`InstanceProviderDelegate<TInstance>`](TODO).

If a delegate backed [`InstanceProvider`](TODO) returns `false`, the [`InstanceProvider`](TODO) configured by [`Else(InstanceProvider)`](TODO) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](TODO) that exposes the same interface as [`InstanceProviderDelegate<TInstance>`](TODO) can back an [`InstanceProvider`](TODO).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 2 parameters
   - The first parameter must be `in ReadContext`
   - The second parameter must be an `out` parameter of the desired type

You can also explicitly cast any [`MethodInfo`](TODO) to [`InstanceProvider`](TODO), provided it is logically equivalent to [`InstanceProviderDelegate<TInstance>`](TODO).

If a method backed [`InstanceProvider`](TODO) returns `false`, the [`InstanceProvider`](TODO) configured by [`Else(InstanceProvider)`](TODO) (if any) will be tried next.

<a name="chaining" />

# Chaining With `Else(InstanceProvider)`

Delegate and method backed [`InstanceProviders`](TODO) can fail, and indicate that by returning `false`.  If Cesil cannot obtain an instance due to these failures, an exception is raised.

To try another [`InstanceProvider`](TODO) after one fails, you chain them with the [`Else(InstanceProvider)`](TODO) method.  [`Else(InstanceProvider)`](TODO) specifies which [`InstanceProvider`](TODO) to try if the current one fails.

[`Else(InstanceProvider)`](TODO) returns a new [`InstanceProvider`](TODO), the original is not modified.

If a [`InstanceProvider`](TODO) already has fallback [`InstanceProvider`](TODO) specified, the one passed to [`Else(InstanceProvider)`](TODO) will be tried after all the others have failed.  Conceptually, [`Else(InstanceProvider)`](TODO) adds a [`InstanceProvider`](TODO) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) [`MethodInfo`](TODO), [`ConstructorInfo`](TODO) and [`Delegate`](TODO) to [`InstanceProvider`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`InstanceProvider`](TODO), but differ by allowing `null`  values.