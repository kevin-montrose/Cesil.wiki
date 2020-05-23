# Instance Providers

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Constructors](#constructors)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Defaults](#defaults)  
 - [Chaining With `Else(InstanceProvider)`](#chaining)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) class provides a way to control how instances of a row are obtained during deserialization.  [`InstanceProviders`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) are only used during static deserialization.

<a name="backers" />

# Supported Backers

[`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) instances can be backed by constructors, methods, and delegates.

Delegates and methods return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) the fallback will be tried.

<a name="constructors" />

## Constructors

Two kinds of constructors are supported, those taking zero parameters and those taking some set of parameters that have corresponding [`Setters`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html).

You can create an [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) backed by a zero parameter constructor with the [`InstanceProvider.ForParameterlessConstructor(ConstructorInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_ForParameterlessConstructor_ConstructorInfo_) method.

You can create an [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) backed by a constructor taking parameters with the [`InstanceProvider.ForConstructorWithParameters(ConstructorInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_ForConstructorWithParameters_ConstructorInfo_) method.  [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) of this kind will not be invoked until all values are available for the corresponding setters, and row reuse is not supported.

Constructors are assumed to never fail, and therefore will never fallback to another [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html).  If a constructor is fallible, it should be wrapped in a method or delegate that detects failures and returns `false`.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(in ReadContext, out DesiredType)` can back an [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html).

Cesil provides [`InstanceProviderDelegate<TInstance>`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProviderDelegate-1.html) and [`DynamicRowConverter.ForDelegate<TInstance>(InstanceProviderDelegate<TInstance>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_ForDelegate__1_Cesil_InstanceProviderDelegate___0__) which conform to this form.  You can also explicitly cast any delegate to [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html), provided it is logically equivalent to [`InstanceProviderDelegate<TInstance>`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProviderDelegate-1.html).

If a delegate backed [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) returns `false`, the [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) configured by [`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) that exposes the same interface as [`InstanceProviderDelegate<TInstance>`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProviderDelegate-1.html) can back an [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 2 parameters
   - The first parameter must be `in ReadContext`
   - The second parameter must be an `out` parameter of the desired type

Use the [`InstanceProvider.ForMethod(MethodInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_ForMethod_MethodInfo_) method to create a [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) backed by a method.  You can also explicitly cast any [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) to [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html), provided it is logically equivalent to [`InstanceProviderDelegate<TInstance>`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProviderDelegate-1.html).

If a method backed [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) returns `false`, the [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) configured by [`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) (if any) will be tried next.

<a name="defaults" />

## Defaults

For convenience, [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) has a [`GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_GetDefault_TypeInfo_) method which will return an [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) for any of the following:

 - All value types, the returned provider will create the default value
 - Reference types with a public zero parameter constructors, the returned provider will invoke the zero parameter constructor
 - [`string`](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netcore-3.0), the returned provider will create a null value
 - [`Version`](https://docs.microsoft.com/en-us/dotnet/api/system.version?view=netcore-3.0), the returned provider will create a null value
 - [`Uri`](https://docs.microsoft.com/en-us/dotnet/api/system.uri?view=netcore-3.0), the returned provider will create a null value

These default [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) are used by the [[Default Type Describer]] to implement [`ITypeDescriber.GetInstanceProvider(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html#Cesil_ITypeDescriber_GetInstanceProvider_TypeInfo_).

<a name="chaining" />

# Chaining With `Else(InstanceProvider)`

Delegate and method backed [`InstanceProviders`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) can fail, and indicate that by returning `false`.  If Cesil cannot obtain an instance due to these failures, an exception is raised.

To try another [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) after one fails, you chain them with the [`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) method.  [`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) specifies which [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) to try if the current one fails.

[`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) returns a new [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html), the original is not modified.

If a [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) already has a fallback [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) specified, the one passed to [`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) will be tried after all the others have failed.  Conceptually, [`Else(InstanceProvider)`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html#Cesil_InstanceProvider_Else_Cesil_InstanceProvider_) adds a [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), [`ConstructorInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0) and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`InstanceProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html), but differ by allowing `null`  values.