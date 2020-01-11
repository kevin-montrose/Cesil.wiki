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

The [`DynamicRowConverter`](TODO) class provides a way to control what happens when a row read into a `dynamic` variable is cast to a static type.  You obtain `dynamic` rows using an [`IReader<dynamic>`](TODO) or [`IAsyncReader<dynamic>`](TODO) created by a [`IBoundConfiguration<dynamic>`](TODO) you made with a call to [`Configuration.ForDynamic(Options)`](TODO).

There is one kind of cast that will always succeed, and will not consult a [`DynamicRowConverter`](TODO): casts to [`IDisposable`](TODO).  This is to allow disposal to always function appropriately, whether done explicitly with calls to [`IDisposable.Dispose()`](TODO) or implicit with `using` statements.

The [[Default Type Describer|Default Type Describer#dd-rows]] supports common conversions and may be adequate for your needs.

<a name="backers" />

# Supported Backers

[`DynamicRowConverter`](TODO) instances can be backed by constructors, methods, and delegates.

Delegates and methods return a `bool` value where `true` indicates success and `false` indicates failure.  If a delegate or method fails and a fallback has been configured with [`Else(DynamicRowConverter)`](TODO) the fallback will be tried.

<a name="constructors" />

## Constructors

Three kinds of constructors are supported:

 - Constructors taking a single `dynamic` (or, equivalently, `object`) parameter
   * Created with [`DynamicRowConverter.ForConstructorTakingDynamic(ConstructorInfo)`](TODO)
   * You may also explicitly cast such a [`ConstructorInfo`](TODO) to a [`DynamicRowConverter`](TODO)
 - Constructors taking some number of parameters, paired with a [`ColumnIdentifier`](TODO) set mapping columns to specific parameters
   * Created with [`DynamicRowConverter.ForConstructorTakingTypedParameters(ConstructorInfo, IEnumerable<ColumnIdentifier>)`](TODO)
 - Constructors taking no parameters, paired with a [`Setter`](TODO) and [`ColumnIdentifier`](TODO) set mapping columns to specific setters
   * Created with [`DynamicRowConverter.ForEmptyConstructorAndSetters(ConstructorInfo, IEnumerable<Setter>, IEnumerable<ColumnIdentifier>)`](TODO)

Constructors are assumed to never fail, and therefore will never fallback to another `DynamicRowConverter`.  If a constructor is failible, it should be wrapped in a method or delegate that detects failures and returns `false`.

<a name="delegates" />

## Delegates

Any delegate of the form `bool Name(object, in ReadContext, out DesiredType)` can back a [`DynamicRowConverter`](TODO).

Cesil provides [`DynamicRowConverterDelegate<TOutput>`](TODO) and [`DynamicRowConverter.ForDelegate<TOutput>(DynamicRowConverterDelegate<TOutput>)`](TODO) which conform to this form.  You can also explicitly cast any delegate to [`DynamicRowConverter`](TODO), provided it is logically equivalent to [`DynamicRowConverterDelegate<TOutput>`](TODO).

If a delegate backed [`DynamicRowConverter`](TODO) returns `false`, the [`DynamicRowConverter`](TODO) configured by [`Else(DynamicRowConverter)`](TODO) (if any) will be tried next.

<a name="methods" />

## Methods

Any static [`MethodInfo`](TODO) that exposes the same interface as [`DynamicRowConverterDelegate<TOutput>`](TODO) can back a [`DynamicRowConverter`](TODO).

Concretely, the method must:

 - be static
 - return a `bool`
 - have 3 parameters
   - The first parameter must be `dynamic` or `object`
   - The second parameter must be `in ReadContext`
   - The third parameter must be an `out` parameter of the desired type

If a method backed [`DynamicRowConverter`](TODO) returns `false`, the [`DynamicRowConverter`](TODO) configured by [`Else(DynamicRowConverter)`](TODO) (if any) will be tried next.

<a name="chaining" />

# Chaining With `Else(DynamicRowConverter)`

Delegate and method backed [`DynamicRowConverters`](TODO) can fail, and indicate that by returning `false`.  If Cesil cannot convert a row due to these failures, an exception will be raised.

To try another [`DynamicRowConverter`](TODO) after one fails, you chain them with the [`Else(DynamicRowConverter)`](TODO) method.  [`Else(DynamicRowConverter)`](TODO) specifies which [`DynamicRowConverter`](TODO) to try if the current one fails.

[`Else(DynamicRowConverter)`](TODO) returns a new [`DynamicRowConverter`](TODO), the original is not modified.

If a [`DynamicRowConverter`](TODO) already has fallback [`DynamicRowConverter`](TODO) specified, the one passed to [`Else(DynamicRowConverter)`](TODO) will be tried after all the others have failed.  Conceptually, [`Else(DynamicRowConverter)`](TODO) adds a [`DynamicRowConverter`](TODO) to the end of a list of fallbacks to try.

<a name="casts" />

# Explicit Casts

Cesil provides [explicit casts](TODO) from [`ConstructorInfo`](TODO), [`MethodInfo`](TODO), and [`Delegate`](TODO) to [`DynamicRowConverter`](TODO).  These are roughly equivalent to calling the static `ForXXX(...)` methods on [`DynamicRowConverter`](TODO), but differ in a few ways.

For all explicit casts, unlike the `ForXXX(...)` methods, `null` values are allowed (returning `null` themselves).

The [`ConstructorInfo`](TODO) explicit cast only accepts constructors that accept a single `object` or `dynamic` parameter, other types of constructors must use the appropriate `ForXXX(...)` methods.

The [`Delegate`](TODO) explicit cast accepts non-[`DynamicRowConverterDelegate<TOutput>`](TODO) delegates, unlike the [`DynamicRowConverter.ForDelegate<TOutput>(DynamicRowConverterDelegate<TOutput>)`] method.