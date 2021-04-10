# Options & Options Builder

 - [Introduction](#introduction)
 - [Available Options](#available-options)
   - [Value Separator](#value-separator)
   - [Read Row Ending](#read-row-ending)
   - [Write Row Ending](#write-row-ending)
   - [Escaped Value Start And End](#escape-start-end)
   - [Escaped Value Escape Character](#escape-character)
   - [Read Header](#read-header)
   - [Write Header](#write-header)
   - [Type Describer](#type-describer)
   - [Write Trailing Row Ending](#write-trailing)
   - [Memory Pool Provider](#memory-pool-provider)
   - [Write Buffer Size Hint](#write-buffer-hint)
   - [Comment Character](#comment-char)
   - [Read Buffer Size Hint](#read-buffer-hint)
   - [Dynamic Row Disposal](#dynamic-disposal)
   - [Whitespace Treatment](#whitespace)
   - [Extra Column Treatment](#extra-column)
 - [Building Options](#building)
   - [Creating An `OptionsBuilder`](#create-builder)
   - [Setting Options](#setting-options)
   - [Creating Options](#creating-options)
 - [Thread Safety](#thread-safety)

<a name="introduction" />

# Introduction

[`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) is an immutable class, instances of which describe how to read and write a specific [Delimiter-Separated Value](https://en.wikipedia.org/wiki/Delimiter-separated_values) (DSV) format.  As an immutable class, [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) instances are thread safe and equatable.

They are created using the [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) class.  [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) are mutable, and therefore neither thread safe nor equatable.

<a name="available-options" />

# Available Options

The available options are as follows.

<a name="value-separator" />

## Value Separator

The string used to separate different cells in a row.

For comma separated values (CSV) this is `,`, while for tab separated values (TSV) this is `\t`.

This option is required, and must not start with the same character as [`Escaped Value Start And End`](#escape-start-end) or [`Comment Character`](#comment-char)

<a name="read-row-ending" />

## Read Row Ending

What character sequence ends a row, as a [`ReadRowEnding`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadRowEnding.html) - one of:
 - `ReadRowEnding.CarriageReturn` (`\r`)
 - `ReadRowEnding.LineFeed` (`\n`)
 - `ReadRowEnding.CarriageReturnLineFeed` (`\r\n`).
 - `ReadRowEnding.Detect`

Typically this value is `ReadRowEnding.Detect`.

This option is required.

<a name="read-row-ending" />

## Write Row Ending

What character sequence ends a row, as a [`WriteRowEnding`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteRowEnding.html) - one of:
 - `WriteRowEnding.CarriageReturn` (`\r`)
 - `WriteRowEnding.LineFeed` (`\n`)
 - `WriteRowEnding.CarriageReturnLineFeed` (`\r\n`).

Typically this value is `WriteRowEnding.CarriageReturnLineFeed`.

This option is required.

<a name="escape-start-end" />

## Escaped Value Start And End

If a cell has a value that needs escaping (typically because the value contains a special character, like the [row ending](#row-ending) or [value separator](#value-separator)), what character starts and ends an escaped value.

For CSV this is typically `"`, so a value of `Hello, World` would be rendered as `"Hello, World"`.

This option is not required, but if set it must not be the same as [`Value Separator`](#value-separator) or [`Comment Character`](#comment-char).

If not set, attempting to write a value that requires escaping will throw an exception.

<a name="escape-character">

## Escaped Value Escape Character

If a cell is escaped, but contains [Escaped Value Start And End](#escape-start-end), the character that is written before [Escaped Value Start And End](#escape-start-end) to escape it.

For CSV this is typically also `"`, so a value of `Billy "Bob" Bobson` would be rendered as `"Billy ""Bob"" Bobson"`.

This option is not required, but if set then [Escaped Value Start And End](#escape-start-end) must also be set.

If not set, attempting to write a value that contains [Escaped Value Start And End](#escape-start-end) will throw an exception.

<a name="read-header">

## Read Header

When reading, whether or not a header is expected to be present as a [`ReadHeader`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadHeader.html) - one of:
 - `ReadHeader.Never`
 - `ReadHeader.Always`
 - `ReadHeader.Detect`

If `ReadHeader.Never` and a header is present, will raise an exception.

If `ReadHeader.Always` and a header is _not_ present, will raise an exception.

If `ReadHeader.Detect` then Cesil will automatically detect if a header is present.

For `ReadHeader.Always` and `ReaderHeader.Detect` the order of columns in the header will influence the members set when reading, while with `ReadHeader.Never` whatever is returned by the configured [Type Describer](#type-describer) will be used unaltered.

This option is required.

<a name="write-header" />

## Write Header

Whether or not to write headers, as a [`WriteHeader`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteHeader.html) - one of:
 - `WriteHeader.Always` 
 - `WriteHeader.Never`

The order of columns in a header is determined by the configured [Type Describer](#type-describer).

This option is required.

<a name="type-describer" />

## Type Describer

Which [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) to use to control what is read or written for a given type or `dynamic` instance.

[[DefaultTypeDescriber|Default Type Describer]] implements "normal" .NET behavior, and should accommodate most needs.

This option is required.

<a name="write-trailing" />

## Write Trailing Row Ending

Whether or not to end the last written row with a row ending as a [`WriteTrailingRowEnding`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteTrailingRowEnding.html) - one of:
 - `WriteTrailingRowEnding.Always` 
 - `WriteTrailingRowEnding.Never`

This option is required.

<a name="memory-pool-provider" />

## Memory Pool Provider

The [`IMemoryPoolProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.IMemoryPoolProvider.html) Cesil will use during normal operations.

While there are cases where Cesil still has to allocate "normally" (via `new` or similar), considerable effort is taken to avoid allocations.  For cases where temporary scratch space (including the buffers documented below) is needed, it is rented from [`MemoryPool<T>s`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.memorypool-1?view=net-5.0) obtained from the configured [`IMemoryPoolProvider`](https://kevin-montrose.github.io/Cesil/api/Cesil.IMemoryPoolProvider.html).

This option is required.

<a name="write-buffer-hint" />

## Write Buffer Size Hint

Cesil can buffer writes before flushing to the underlying stream, pipe writer, buffer writer, etc.  This can result in increased performance, but requires some amount of memory be allocated per-writer.

Setting the write buffer size hint to `0` will disable write buffering, setting it to `null` will make Cesil use a "reasonable" default value.

This option is not required.

<a name="comment-char" />

## Comment Character

Comments are a non-standard extension to CSV, and are present in some other DSV formats.

Cesil supports whole line comments which are prefixed by a specific character, typically `#`.

This option is not required, but if set it must not be the same as [`Value Separator`](#value-separator) or [Escaped Value Start And End](#escape-start-end).

<a name="read-buffer-hint" />

## Read Buffer Size Hint

Cesil reads from the underlying stream, pipe reader, read only sequence, etc. into read buffers.

This setting is used to influence the size of the read buffers.  If set to `0`, a reasonable default size is used instead.

This option is not required.

<a name="dynamic-disposal" />

## Dynamic Row Disposal

When reading `dynamic` rows, resources may be allocated to back those rows.  This option controls when those resources are released with a [`DynamicRowDisposal`](https://kevin-montrose.github.io/Cesil/api/Cesil.DynamicRowDisposal.html).

For `DynamicRowDisposal.OnReaderDispose` all rows returned by an [`IReader<dynamic>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) or [`IAsyncReader<dynamic>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html) are automatically disposed when the reader is disposed.

For `DynamicRowDisposal.OnExplicitDispose` each row must be explicitly disposed with a call with `Dispose()`.

This option is required.

<a name="whitespace" />

## Whitespace Treatment

How to handle whitespace encountered while reading rows, with a [`WhitespaceTreatments`](https://kevin-montrose.github.io/Cesil/api/Cesil.WhitespaceTreatments.html).  Whitespace is defined as any `char` for which [`Char.IsWhiteSpace(char)`](https://docs.microsoft.com/en-us/dotnet/api/system.char.iswhitespace?view=net-5.0) returns `true`.

This can be divided into two categories:

 - What do with whitespace "outside" of values
 - What do with whitespace "inside" values
   * Note that if a cell isn't escaped (ie. it's not wrapped in quote, for CSV) then there's no distinction between "inside" and "outside"

When there's whitespace "outside" of values, it is possible that the data cannot be parsed without specifying a [`WhitespaceTreatments`](https://kevin-montrose.github.io/Cesil/api/Cesil.WhitespaceTreatments.html).  For example `hello,  "world"` is often considered malformed CSV as `"` should be the first character in an escaped cell.

When there is whitespace inside of values, it is possible that converting from text to a more specific data type can fail.  For example, mapping the second cell in `foo,"   123"` to an `int` would fail under many circumstance because of the leading whitespace.  Specifying a custom [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) can handle this case, but Cesil can also do this automatically.

Set whitespace treatment to some combination of `WhitespaceTreatments.TrimBeforeValues`, `WhitespaceTreatments.TrimAfterValues`, `WhitespaceTreatments.TrimLeadingInValues`, and `WhitespaceTreatments.TrimTrailingInValues` to handle cases like those.

`WhitespaceTreatments.Preserve` is used to indicate that no special treatment of whitespace is desired.

`WhitespaceTreatments.TrimInValues` trims both leading and trailing whitespace in values.  

`WhitespaceTreatments.TrimBetweenValues` trims leading and trailing whitespace outside of values.

`WhitespaceTreatments.Trim` trims leading and trailing whitespace both inside and outside of values.

This option is not required, which results in the equivalent of `WhitespaceTreatments.Preserve`.

<a name="extra-column" />

## Extra Column Treatment

When reading CSVs it is possible for there to be "extra" columns, and Cesil can be configured to respond to this in different ways.

Cesil expects each row to have a number of columns equal to or less than the number of columns in the header row (if present), the number of columns returned from the configured [`ITypeDescriber`'s'](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) [`EnumerateMembersToDeserialize(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html#Cesil_ITypeDescriber_EnumerateMembersToDeserialize_TypeInfo_) method (if no header row is present and reading a static type), or the number of columns in the first row (if no header row is present and reading a dynamic type).  Any additional columns past that are considered "extra".

Cesil can respond to extra columns in three ways, indicated with an [`ExtraColumnTreatment`](https://kevin-montrose.github.io/Cesil/api/Cesil.ExtraColumnTreatment.html):

 - `ExtraColumnTreatment.Ignore`
   * The column will be silently ignored as if it were not present.  It will not be parsed or passed to any user code.
   * Although ignored, the extra columns must still be validly formatted.
 - `ExtraColumnTreatment.IncludeDynamic`
   * If reading into a `dynamic`, the column will be included in the row.  Because the column was unexpected, it will not be accesible by name but can be accessed by index and will be present if the dynamic row is treated as an enumerable.
   * For static types, this is equivalent to `ExtraColumnTreatment.Ignore`
 - `ExtraColumnTreatment.ThrowException`
   * An exception will be thrown if any extra column is encountered.

This option is required.

<a name="building" />

# Building Options

[`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) follows the [builder pattern](https://en.wikipedia.org/wiki/Builder_pattern), and in particular is patterned after .NET's [Immutable Collections](https://docs.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-5.0).

<a name="create-builder" />

## Creating An `OptionsBuilder`

You can obtain an [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) using one of these static methods:

 - [`OptionsBuilder.CreateBuilder()`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html#Cesil_OptionsBuilder_CreateBuilder)
   * Creates an empty [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html), you will need to set all required options
 - [`OptionsBuilder.CreateBuilder(Options)`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html#Cesil_OptionsBuilder_CreateBuilder_Cesil_Options_)
   * Creates an [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) that has copied it's options from the given `Options`
 - [`Options.CreateBuilder()`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_CreateBuilder)
   * A convenience alias for [`OptionsBuilder.CreateBuilder()`](ttps://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html#Cesil_OptionsBuilder_CreateBuilder)
 - [`Options.CreateBuilder(Options)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_CreateBuilder_Cesil_Options_)
   * A convenience alias for [`OptionsBuilder.CreateBuilder(Options)`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html#Cesil_OptionsBuilder_CreateBuilder_Cesil_Options_)

<a name="setting-options" />

## Setting Options

Each public property on [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) and [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) has at least one corresponding `WithXXX(...)` method on [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) which takes the new option value, and returns the now-modified [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html).

For example, to set the expected row ending to `\r` call [`OptionsBuilder.WithRowEnding(RowEnding.CarriageReturn)`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html#Cesil_OptionsBuilder_WithRowEnding_Cesil_RowEnding_).

<a name="creating-options" />

## Creating Options

Call [`OptionsBuilder.ToOptions()`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html#Cesil_OptionsBuilder_ToOptions) to create a new [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) instance with the current values on the [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html).

After creating an [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html), the `OptionsBuilder` can continue to be used - changes on the [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) will not modify any previously created Options.

# Thread Safety

[`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) is immutable, while [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) is mutable.  Accordingly, all members on [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) are always thread safe and no members on [`OptionBuilder`](https://kevin-montrose.github.io/Cesil/api/Cesil.OptionsBuilder.html) can be safely accessed from multiple threads simultaneously.