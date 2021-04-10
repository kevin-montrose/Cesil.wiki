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
   - [Native Integers](#native-ints)

<a name="introduction" />

# Introduction

Cesil has instances of [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) pre-made for most built-in .NET types.  These are used by the [[Default Type Describer|Default Type Describer]], and can be accessed separately with [`Formatter.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_GetDefault_TypeInfo_).

Every type that has a default `Formatter` also has a [[Default Parser|Default Parsers]].

<a name="supported" />

# Supported Types

 - Enums, including `[Flags]`
 - [`string`](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0)
 - [`Version`](https://docs.microsoft.com/en-us/dotnet/api/system.version?view=net-5.0)
 - [`bool`](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-5.0)
 - [`char`](https://docs.microsoft.com/en-us/dotnet/api/system.char?view=net-5.0)
 - [`DateTime`](https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0)
 - [`DateTimeOffset`](https://docs.microsoft.com/en-us/dotnet/api/system.datetimeoffset?view=net-5.0)
 - [`byte`](https://docs.microsoft.com/en-us/dotnet/api/system.byte?view=net-5.0)
 - [`sbyte`](https://docs.microsoft.com/en-us/dotnet/api/system.sbyte?view=net-5.0)
 - [`short`](https://docs.microsoft.com/en-us/dotnet/api/system.uint16?view=net-5.0)
 - [`ushort`](https://docs.microsoft.com/en-us/dotnet/api/system.int16?view=net-5.0)
 - [`int`](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-5.0)
 - [`uint`](https://docs.microsoft.com/en-us/dotnet/api/system.uint32?view=net-5.0)
 - [`long`](https://docs.microsoft.com/en-us/dotnet/api/system.int64?view=net-5.0)
 - [`ulong`](https://docs.microsoft.com/en-us/dotnet/api/system.uint64?view=net-5.0)
 - [`float`](https://docs.microsoft.com/en-us/dotnet/api/system.single?view=net-5.0)
 - [`double`](https://docs.microsoft.com/en-us/dotnet/api/system.double?view=net-5.0)
 - [`decimal`](https://docs.microsoft.com/en-us/dotnet/api/system.decimal?view=net-5.0)
 - [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/system.guid?view=net-5.0)
 - [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/system.timespan?view=net-5.0)
 - [`Index`](https://docs.microsoft.com/en-us/dotnet/api/system.index?view=net-5.0)
 - [`Range`](https://docs.microsoft.com/en-us/dotnet/api/system.range?view=net-5.0)
 - [`Uri`](https://docs.microsoft.com/en-us/dotnet/api/system.uri?view=net-5.0)
 - [`nint`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-9.0/native-integers)
 - [`nuint`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-9.0/native-integers)

For value types, their [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1?view=net-5.0) equivalent is also supported.

As a consequence of `nint` and `nuint` support, the types `IntPtr` and `UIntPtr` are also supported - though use under the latter names is discouraged.

<a name="additional" />

# Additional Details

For most built-in types, formatting is either unambiguous (like with `string` and `char`) or there's a single `TryFormat` method to use.

For other types, there are additional decisions that must be made to specify how they're formatted.

<a name="integer" />

## Integer Types

Integer types are formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=net-5.0)

<a name="float" />

## `float`

The `float` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=net-5.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=net-5.0) of [`"G9"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=net-5.0#the-general-g-format-specifier).

<a name="double" />

## `double`

The `double` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=net-5.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=net-5.0) of [`"G17"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings?view=net-5.0#the-general-g-format-specifier).

<a name="decimal" />

## `decimal`

The `decimal` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=net-5.0).

<a name="datetime" />

## `DateTime`

The `DateTime` type is first converted to UTC with [`ToUniversalTime`](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.touniversaltime?view=net-5.0), if it is not already in UTC.  Formatting a `DateTime` with a local or unknown [`DateTimeKind`](https://docs.microsoft.com/en-us/dotnet/api/system.datetimekind?view=net-5.0) can lead to ambiguous strings.

It is then formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=net-5.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=net-5.0) of [`"u"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=net-5.0#the-universal-sortable-u-format-specifier).

<a name="datetimeoffset" />

## `DateTimeOffset`

The `DateTimeOffset` type is formatted using the [`InvariantCulture`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture?view=net-5.0) and a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=net-5.0) of [`"u"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings?view=net-5.0#the-universal-sortable-u-format-specifier).

<a name="guid" />

## `Guid`

The `Guid` type is formatted using a [format string](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=net-5.0#System_Guid_ToString_System_String_) of `"D"`.

<a name="timespan" />

## `TimeSpan`

The `TimeSpan` type is formatted using a [format string](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-timespan-format-strings?view=net-5.0) of [`"c"`](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-timespan-format-strings?view=net-5.0#the-constant-c-format-specifier).

<a name="uri" />

## `Uri`

The `Uri` type is formatted by calling [`ToString()`](https://docs.microsoft.com/en-us/dotnet/api/system.uri.tostring?view=net-5.0), which returns a canonical form of the `Uri`.  Accordingly, only the `?`, `#`, and `%` characters are escaped and the port is elided if it is the default for the `Uri's` scheme.

<a name="nullable" />

## Nullables

For any nullable value type, the `null` value is formatted as the empty string.  Likewise, `null` `strings`, `Versions`, and `Uris` are formatted as the empty string.

<a name="native-ints" />

## Native Integers

The `nint` and `nuint` types should be used with care, as the range of valid values differs based on whether code is executing as 32 or 64-bit.  Accordingly Cesil may be unable to parse values that were formatted by a process with different bittedness despite have identical declarations in both processes.