# Default Parsers

 - [Introduction](#introduction)
 - [Supported Types](#supported)
 - [Additional Details](#additional)
   - [Enums](#enums)
   - [`[Flags]` Enums](#flags)
   - [`DateTime` And `DateTimeOffset`](#dates)
   - [Signed Integer Types](#signed)
   - [Unsigned Integer Types](#unsigned)
   - [Floating Point Types](#floating)
   - [`Guid`](#guid)
   - [`TimeSpan`](#timespan)
   - [`Index` & `Range`](#index-range)
   - [Nullables vs Non-Nullables](#nullable)

<a name="introduction" />

# Introduction

Cesil has instances of [`Parser`](TODO) pre-made for most built-in .NET types.  These are used by the [[Default Type Describer|Default Type Describer]], and can be accessed separately with [`Parser.GetDefault(TypeInfo)`](TODO).

Every type that has a default `Parser` also has a [[Default Formatter|Default Formatters]].

<a name="supported" />

# Supported Types

 - Enums, including `[Flags]`
 - [`string`](TODO)
 - [`Version`](TODO)
 - [`bool`](TODO)
 - [`char`](TODO)
 - [`DateTime`](TODO)
 - [`DateTimeOffset`](TODO)
 - [`byte`](TODO)
 - [`sbyte`](TODO)
 - [`short`](TODO)
 - [`ushort`](TODO)
 - [`int`](TODO)
 - [`uint`](TODO)
 - [`long`](TODO)
 - [`ulong`](TODO)
 - [`float`](TODO)
 - [`double`](TODO)
 - [`decimal`](TODO)
 - [`Guid`](TODO)
 - [`TimeSpan`](TODO)
 - [`Index`](TODO)
 - [`Range`](TODO)

For value types, their [`Nullable`](TODO) equivalent is also supported.

<a name="additional" />

# Additional Details

For many of the built-in types, there are additional decisions that must be made to specify how they're parsed unambiguously.

<a name="enums" />

## Enums

Enums values are parsed as exact matches, but case insensitive.

<a name="flags" />

## `[Flags]` Enums

`[Flags]` enums must have each flag separated by a comma and a space.

<a name="dates" />

## `DateTime` And `DateTimeOffset`

`DateTime` and `DateTimeOffset` are parsed in the invariant culture, with no [`DateTimeStyles.None`](TODO)

<a name="signed" />

## Signed Integer Types

All signed integer types (`sbyte`, `short`, `int`, and `long`) are parsed in the invariant culture, with [`NumberStyles.AllowLeadingSign`](TODO).

<a name="unsigned" />

## Unsigned Integer Types

All unsigned integer types (`byte`, `ushort`, `uint`, and `ulong`) are parsed in the invariant culture, with [`NumberStyles.None`](TODO).

<a name="floating" />

## Floating Point Types

All floating point types (`float`, `double`, and `decimal`) are parsed in the invariant culture, with [`NumberStyles.AllowLeadingSign`](TODO) and [`NumberStyles.AllowDecimalPoint`](TODO).

<a name="guid" />

## `Guid`

[`Guid`](TODO) can be any of the [N](TODO), [D](TODO), [B](TODO), [P](TODO), or [X formats](TODO).

<a name="timespan" />

## `TimeSpan`

[`TimeSpan`](TODO) is parsed using [`TimeSpan.TryParse`](TODO), which accepts any string in the format `[ws][-]{ d | [d.]hh:mm[:ss[.ff]] }[ws]`.

<a name="index-range" />

## `Index` & `Range`

[`Index`](TODO) and [`Range`](TODO) are new types .NET Standard 2.1 / .NET Core 3.0.

[`Index`](TODO) must be formatted as `[^]\d+`, and [`Range`](TODO) as `[(index)]..[(index)]`.

<a name="nullable" />

## Nullables vs Non-Nullables

If the cell being parsed is empty and the target type is a value type, [`Parser`](TODO) behavior differs based on whether the target type is nullable.

If nullable, an empty cell parses to `null`.  If non-nullable, an empty cell is an error - and the parser returns false.