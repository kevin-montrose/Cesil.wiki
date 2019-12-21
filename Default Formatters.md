# Default Formatters

 - [Introduction](#introduction)
 - [Supported Types](#supported)
 - [Additional Details](#additional)
   - [Integer Types](#integer)
   - [`float`](#float)
   - [`double`](#double)
   - [`decimal`](#decimal)
   - [`DateTime`](#datetime)
   - [`DateTimeOffset`](#datetimeoffset)
   - [`Guid`](#guid)
   - [`TimeSpan`](#timespan)
   - [Nullables](#nullable)

<a name="introduction" />

# Introduction

Cesil has instances of [`Formatter`](TODO) pre-made for most built-in .NET types.  These are used by the [[Default Type Describer|Default Type Describer]], and can be accessed separately with [`Formatter.GetDefault(TypeInfo)`](TODO).

Every type that has a default `Formatter` also has a [[Default Parsers|Default Parsers]].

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

For most built-in types, formatting is either unambigiuous (like with `string` and `char`) or there's a single `TryFormat` method to use.

For other types, there are additional decisions that must be made to specify how they're formatted.

<a name="integer" />

## Integer Types

Integer types are formatted using the [`InvariantCulture`](TODO)

<a name="float" />

## `float`

The `float` type is formatted using the [`InvariantCulture`](TODO) and a [format string](TODO) of [`"G9"`](TODO).

<a name="double" />

## `double`

The `double` type is formatted using the [`InvariantCulture`](TODO) and a [format string](TODO) of [`"G17"`](TODO).

<a name="decimal" />

## `decimal`

The `decimal` type is formatted using the [`InvariantCulture`](TODO).

<a name="datetime" />

## `DateTime`

The `DateTime` type is first converted to UTC with [`ToUniversalTime`](TODO), if it is not already in UTC.  Formatting a `DateTime` with a local or unknown [`DateTimeKind`](TODO) can lead to ambiguous strings.

It is then formatted using the [`InvariantCulture`](TODO) and a [format string](TODO) of [`"u"`](TODO).

<a name="datetimeoffset" />

## `DateTimeOffset`

The `DateTimeOffset` type is formatted using the [`InvariantCulture`](TODO) and a [format string](TODO) of [`"u"`](TODO).

<a name="guid" />

## `Guid`

The `Guid` type is formatted using a [format string](TODO) of [`"D"`](TODO).

<a name="timespan" />

## `TimeSpan`

The `TimeSpan` type is formatted using a [format string](TODO) of [`"c"`](TODO).

<a name="nullable" />

## Nullables

For any nullable value type, the `null` value is formatted as the empty string.