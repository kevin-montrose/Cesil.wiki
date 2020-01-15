# Dynamic Row Converters

 - [Introduction](#introduction)
 - [Supported Backers](#backers)
   - [Constructors](#constructors)
   - [Delegates](#delegates)
   - [Methods](#methods)
 - [Chaining With `Else(DynamicRowConverter)`](#chaining)
 - [Explicit Casts](#casts)

<a name="introduction" />

# Introduction

The [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) class provides a way to control what happens when a row read into a `dynamic` variable is cast to a static type.  You obtain `dynamic` rows using an [`IReader<dynamic>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) or [`IAsyncReader<dynamic>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html) created by a [`IBoundConfiguration<dynamic>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) you made with a call to [`Configuration.ForDynamic(Options)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_ForDynamic).

There is one kind of cast that will always succeed, and will not consult a [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) - casts to [`IDisposable`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable?view=netcore-3.0).  This is to allow disposal to always function appropriately, whether done explicitly with calls to [`IDisposable.Dispose()`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose?view=netcore-3.0#System_IDisposable_Dispose) or implicit with `using` statements.

The [[Default Type Describer|Default Type Describer#dd-rows]] supports common conversions and may be adequate for your needs.

<a name="backers" />

# Supported Backers

[`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) instances can be backed by constructors, methods, and delegates.

Delegates and methods return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) the fallback will be tried.

<a name="constructors" />

## Constructors

Three kinds of constructors are supported:

 - Constructors taking a single `dynamic` (or, equivalently, `object`) parameter
   * Created with [`DynamicRowConverter.ForConstructorTakingDynamic(ConstructorInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_ForConstructorTakingDynamic_ConstructorInfo_)
   * You may also explicitly cast such a [`ConstructorInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0) to a [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html)
 - Constructors taking some number of parameters, paired with a [`ColumnIdentifier`](https://kevin-montrose.github.io/Cesil/api/Cesil.ColumnIdentifier.html) set mapping columns to specific parameters
   * Created with [`DynamicRowConverter.ForConstructorTakingTypedParameters(ConstructorInfo, IEnumerable<ColumnIdentifier>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_ForConstructorTakingTypedParameters_ConstructorInfo_System_Collections_Generic_IEnumerable_Cesil_ColumnIdentifier__)
 - Constructors taking no parameters, paired with a [`Setter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Setter.html) and [`ColumnIdentifier`](https://kevin-montrose.github.io/Cesil/api/Cesil.ColumnIdentifier.html) set mapping columns to specific setters
   * Created with [`DynamicRowConverter.ForEmptyConstructorAndSetters(ConstructorInfo, IEnumerable<Setter>, IEnumerable<ColumnIdentifier>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_ForEmptyConstructorAndSetters_ConstructorInfo_System_Collections_Generic_IEnumerable_Cesil_Setter__System_Collections_Generic_IEnumerable_Cesil_ColumnIdentifier__)

Constructors are assumed to never fail, and therefore will never fallback to another [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html).  If a constructor is failible, it should be wrapped in a method or delegate that detects failures and returns `false`.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(object, in ReadContext, out DesiredType)` can back a [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html).

Cesil provides [`DynamicRowConverterDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverterDelegate-1.html) and [`DynamicRowConverter.ForDelegate<TOutput>(DynamicRowConverterDelegate<TOutput>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_ForDelegate__1_Cesil_DynamicRowConverterDelegate___0__) which conform to this form.  You can also explicitly cast any delegate to [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html), provided it is logically equivalent to [`DynamicRowConverterDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_ForDelegate__1_Cesil_DynamicRowConverterDelegate___0__).

If a delegate backed [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) returns `false`, the [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) configured by [`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0) that exposes the same interface as [`DynamicRowConverterDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverterDelegate-1.html) can back a [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 3 parameters
   - The first parameter must be `dynamic` or `object`
   - The second parameter must be `in ReadContext`
   - The third parameter must be an `out` parameter of the desired type

If a method backed [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) returns `false`, the [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) configured by [`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) (if any) will be tried next.

<a name="chaining" />

# Chaining With `Else(DynamicRowConverter)`

Delegate and method backed [`DynamicRowConverters`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) can fail, and indicate that by returning `false`.  If Cesil cannot convert a row due to these failures, an exception will be raised.

To try another [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) after one fails, you chain them with the [`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) method.  [`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) specifies which [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) to try if the current one fails.

[`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) returns a new [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html), the original is not modified.

If a [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) already has a fallback [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) specified, the one passed to [`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) will be tried after all the others have failed.  Conceptually, [`Else(DynamicRowConverter)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_Else_Cesil_DynamicRowConverter_) adds a [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#explicit-conversions) from [`ConstructorInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0), [`MethodInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netcore-3.0), and [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) to [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`DynamicRowConverter`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html), but differ in a few ways.

For all explicit casts, unlike the `ForXXX(...)` methods, `null` values are allowed (returning `null` themselves).

The [`ConstructorInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.constructorinfo?view=netcore-3.0) explicit cast only accepts constructors that accept a single `object` or `dynamic` parameter, other types of constructors must use the appropriate `ForXXX(...)` methods.

The [`Delegate`](https://docs.microsoft.com/en-us/dotnet/api/system.delegate?view=netcore-3.0) explicit cast accepts non-[`DynamicRowConverterDelegate<TOutput>`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverterDelegate-1.html) delegates, unlike the [`DynamicRowConverter.ForDelegate<TOutput>(DynamicRowConverterDelegate<TOutput>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowConverter.html#Cesil_DynamicRowConverter_ForDelegate__1_Cesil_DynamicRowConverterDelegate___0__) method.