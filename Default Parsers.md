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
   - [`Uri`](#uri)
   - [Nullables vs Non-Nullables](#nullable)
   - [Native Integers](#native-ints)

<a name="introduction" />

# Introduction

Cesil has instances of [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) pre-made for most built-in .NET types.  These are used by the [[Default Type Describer|Default Type Describer]], and can be accessed separately with [`Parser.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_GetDefault_TypeInfo_).

Every type that has a default `Parser` also has a [[Default Formatter|Default Formatters]].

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

For many of the built-in types, there are additional decisions that must be made to specify how they're parsed unambiguously.

<a name="enums" />

## Enums

Enums values are parsed as exact matches, but case insensitive.

In particular, the integer versions of an `enum` _will not_ parse successfully.

<a name="flags" />

## `[Flags]` Enums

`[Flags]` enums must have each flag separated by a comma and a space.

<a name="dates" />

## `DateTime` And `DateTimeOffset`

`DateTime` and `DateTimeOffset` are parsed in the invariant culture, with [`DateTimeStyles.None`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.datetimestyles?view=net-5.0)

<a name="signed" />

## Signed Integer Types

All signed integer types (`sbyte`, `short`, `int`, and `long`) are parsed in the invariant culture, with [`NumberStyles.AllowLeadingSign`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles?view=net-5.0).

<a name="unsigned" />

## Unsigned Integer Types

All unsigned integer types (`byte`, `ushort`, `uint`, and `ulong`) are parsed in the invariant culture, with [`NumberStyles.None`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles?view=net-5.0).

<a name="floating" />

## Floating Point Types

All floating point types (`float`, `double`, and `decimal`) are parsed in the invariant culture, with [`NumberStyles.AllowLeadingSign`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles?view=net-5.0) and [`NumberStyles.AllowDecimalPoint`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.numberstyles?view=net-5.0).

<a name="guid" />

## `Guid`

`Guid` can be in any of the [N](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=net-5.0#System_Guid_ToString_System_String_), [D](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=net-5.0#System_Guid_ToString_System_String_), [B](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=net-5.0#System_Guid_ToString_System_String_), [P](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=net-5.0#System_Guid_ToString_System_String_), or [X](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=net-5.0#System_Guid_ToString_System_String_) formats.

<a name="timespan" />

## `TimeSpan`

`TimeSpan` is parsed using [`TimeSpan.TryParse`](https://docs.microsoft.com/en-us/dotnet/api/system.timespan.tryparse?view=net-5.0), which accepts any string in the format `[ws][-]{ d | [d.]hh:mm[:ss[.ff]] }[ws]`.

<a name="index-range" />

## `Index` & `Range`

`Index` and `Range` are new types .NET Standard 2.1 / .NET Core 3.0.

`Index` must be formatted as `[^]\d+`, and `Range` as `[(index)]..[(index)]`.

<a name="uri" />

## `Uri`

`Uri` is parsed by first parsing the value as a string, and then calling [`Uri.TryCreate`](https://docs.microsoft.com/en-us/dotnet/api/system.uri.trycreate?view=net-5.0#System_Uri_TryCreate_System_String_System_UriKind_System_Uri__) with that string and [`UriKind.RelativeOrAbsolute`](https://docs.microsoft.com/en-us/dotnet/api/system.urikind?view=net-5.0).

<a name="nullable" />

## Nullables vs Non-Nullables

If the cell being parsed is empty and the target type is a value type, [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) behavior differs based on whether the target type is nullable.

If nullable, an empty cell parses to `null`.  If non-nullable, an empty cell is an error - and the parser returns false.

<a name="native-ints" />

## Native Integers

The `nint` and `nuint` types should be used with care, as the range of valid values differs based on whether code is executing as 32 or 64-bit.  Accordingly Cesil may be unable to parse values that were formatted by a process with different bittedness despite have identical declarations in both processes.