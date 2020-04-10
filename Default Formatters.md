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
   - [`Uri`](#uri)
   - [Nullables](#nullable)

<a name="introduction" />

# Introduction

Cesil has instances of [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) pre-made for most built-in .NET types.  These are used by the [[Default Type Describer|Default Type Describer]], and can be accessed separately with [`Formatter.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_GetDefault_TypeInfo_).

Every type that has a default `Formatter` also has a [[Default Parser|Default Parsers]].

<a name="supported" />

# Supported Types

 - Enums, including `[Flags]`
 - [`string`](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netcore-3.0)
 - [`Version`](https://docs.microsoft.com/en-us/dotnet/api/system.version?view=netcore-3.0)
 - [`bool`](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=netcore-3.0)
 - [`char`](https://docs.microsoft.com/en-us/dotnet/api/system.char?view=netcore-3.0)
 - [`DateTime`](https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=netcore-3.0)
 - [`DateTimeOffset`](https://docs.microsoft.com/en-us/dotnet/api/system.datetimeoffset?view=netcore-3.0)
 - [`byte`](https://docs.microsoft.com/en-us/dotnet/api/system.byte?view=netcore-3.0)
 - [`sbyte`](https://docs.microsoft.com/en-us/dotnet/api/system.sbyte?view=netcore-3.0)
 - [`short`](https://docs.microsoft.com/en-us/dotnet/api/system.uint16?view=netcore-3.0)
 - [`ushort`](https://docs.microsoft.com/en-us/dotnet/api/system.int16?view=netcore-3.0)
 - [`int`](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=netcore-3.0)
 - [`uint`](https://docs.microsoft.com/en-us/dotnet/api/system.uint32?view=netcore-3.0)
 - [`long`](https://docs.microsoft.com/en-us/dotnet/api/system.int64?view=netcore-3.0)
 - [`ulong`](https://docs.microsoft.com/en-us/dotnet/api/system.uint64?view=netcore-3.0)
 - [`float`](https://docs.microsoft.com/en-us/dotnet/api/system.single?view=netcore-3.0)
 - [`double`](https://docs.microsoft.com/en-us/dotnet/api/system.double?view=netcore-3.0)
 - [`decimal`](https://docs.microsoft.com/en-us/dotnet/api/system.decimal?view=netcore-3.0)
 - [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/system.guid?view=netcore-3.0)
 - [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/system.timespan?view=netcore-3.0)
 - [`Index`](https://docs.microsoft.com/en-us/dotnet/api/system.index?view=netcore-3.0)
 - [`Range`](https://docs.microsoft.com/en-us/dotnet/api/system.range?view=netcore-3.0)
 - [`Uri`](https://docs.microsoft.com/en-us/dotnet/api/system.uri?view=netcore-3.0)

For value types, their [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1?view=netcore-3.0) equivalent is also supported.

<a name="additional" />

# Additional Details

For most built-in types, formatting is either unambigiuous (like with `string` and `char`) or there's a single `TryFormat` method to use.

For other types, there are additional decisions that must be made to specify how they're formatted.

<a name="integer" />

## Integer Types

Integer types are formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=netcore-3.0)

<a name="float" />

## `float`

The `float` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=netcore-3.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=netcore-3.0) of [`"G9"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=netcore-3.0#the-general-g-format-specifier).

<a name="double" />

## `double`

The `double` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=netcore-3.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=netcore-3.0) of [`"G17"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=netcore-3.0#the-general-g-format-specifier).

<a name="decimal" />

## `decimal`

The `decimal` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=netcore-3.0).

<a name="datetime" />

## `DateTime`

The `DateTime` type is first converted to UTC with [`ToUniversalTime`](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.touniversaltime?view=netcore-3.0), if it is not already in UTC.  Formatting a `DateTime` with a local or unknown [`DateTimeKind`](https://docs.microsoft.com/en-us/dotnet/api/system.datetimekind?view=netcore-3.0) can lead to ambiguous strings.

It is then formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=netcore-3.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=netcore-3.0) of [`"u"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=netcore-3.0#the-universal-sortable-u-format-specifier).

<a name="datetimeoffset" />

## `DateTimeOffset`

The `DateTimeOffset` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=netcore-3.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=netcore-3.0) of [`"u"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=netcore-3.0#the-universal-sortable-u-format-specifier).

<a name="guid" />

## `Guid`

The `Guid` type is formatted using a [format string](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=netcore-3.0#System_Guid_ToString_System_String_) of `"D"`.

<a name="timespan" />

## `TimeSpan`

The `TimeSpan` type is formatted using a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-timespan-format-strings?view=netcore-3.0) of [`"c"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-timespan-format-strings?view=netcore-3.0#the-constant-c-format-specifier).

<a name="uri" />

## `Uri`

The `Uri` type is formatted by calling [`ToString()`](https://docs.microsoft.com/en-us/dotnet/api/system.uri.tostring?view=netcore-3.0), which returns a canonical form of the `Uri`.  Accordingly, only the `?`, `#`, and `%` characters are escaped and the port is elided if it is the default for the `Uri's` scheme.

`Uri` is parsed by first parsing the value as a string, and then calling [`Uri.TryCreate`](https://docs.microsoft.com/en-us/dotnet/api/system.uri.trycreate?view=netcore-3.0#System_Uri_TryCreate_System_String_System_UriKind_System_Uri__) with that string and [`UriKind.RelativeOrAbsolute`](https://docs.microsoft.com/en-us/dotnet/api/system.urikind?view=netcore-3.0).

<a name="nullable" />

## Nullables

For any nullable value type, the `null` value is formatted as the empty string.