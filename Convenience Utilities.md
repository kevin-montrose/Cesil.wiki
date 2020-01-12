# Convenience Utilities

 - [Introduction](#introduction)
 - [Reading](#reading)
 - [Writing](#writing)
 - [Inefficiency](#inefficiency)
   - [IBoundConfiguration&lt;TRow&gt; Cannot Be Reused](#config)
   - [Async Fast Paths in IAsyncReader&lt;TRow&gt; And IAsyncWriter&lt;TRow&gt;](#async)
   - [Control](#control)

<a name="introduction"/>

# Introduction

Cesil provides the [`CesilUtils`](TODO) class which has a number of methods for quickly reading and writing data to and from streams or files.  These methods are not the most performant or most configurable ways to use Cesil, but they are very quick to use.

<a name="reading"/>

# Reading

[`CesilUtils`](TODO) exposes the following methods for quick reading:

 - [`IEnumerable<TRow> Enumerate<TRow>(TextReader, Options?, object?)`](TODO)
   * Enumerate static rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`IEnumerable<TRow> EnumerateFromFile<TRow>(string, Options?, object?)`](TODO)
   * Enumerate static rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]] from a file
 - [`IEnumerable<dynamic> EnumerateDynamic(TextReader, Options?, object?)`](TODO)
   * Enumerate dynamic rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`IEnumerable<dynamic> EnumerateDynamicFromFile(string, Options?, object?)`](TODO)
   * Enumerate dynamic rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]] from a file
 - [`IAsyncEnumerable<TRow> EnumerateAsync<TRow>(TextReader, Options?, object?, CancellationToken)`](TODO)
   * Enumerate static rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO)
 - [`IAsyncEnumerable<TRow> EnumerateFromFileAsync<TRow>(string, Options?, object?, CancellationToken)`](TODO)
   * Enumerate static rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO) from a file
 - [`IAsyncEnumerable<dynamic> EnumerateDynamicAsync(TextReader, Options?, object?, CancellationToken)`](TODO)
   * Enumerate dynamic rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO)
 - [`IAsyncEnumerable<dynamic> EnumerateDynamicFromFileAsync(TextReader, Options?, object?, CancellationToken)`](TODO)
   * Enumerate dynamic rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO) from a file

All returned enumerations are lazy, that is work will happen as you enumerate them.

When reading from a file, Cesil will attempt to detect encodings automatically using the [`StreamReader`](TODO) byte-order mark (BOM) inspection logic.

<a name="writing"/>

# Writing

[`CesilUtils`](TODO) exposes the following methods for quick reading:

 - [`void Write<TRow>(IEnumerable<TRow>, TextWriter, Options?, object?)`](TODO)
   * Write static rows to the writer with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`void WriteToFile<TRow>(IEnumerable<TRow>, string, Options?, object?)`](TODO)
   * Write static rows to the writer with an optional [[Options|Options]] and [[context object|Contexts]] to a file
 - [`void WriteDynamic(IEnumerable<dynamic>, TextWriter, Options?, object?)`](TODO)
   * Write dynamic rows to the writer with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`void WriteDynamicToFile(IEnumerable<dynamic>, TextWriter, Options?, object?)`](TODO)
   * Write dynamic rows to the writer with an optional [[Options|Options]] and [[context object|Contexts]] to a file
 - [`ValueTask WriteAsync<TRow>(IEnumerable<TRow>, TextWriter, Options?, object?, CancellationToken)`](TODO)
   * Write static rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`ValueTask WriteAsync<TRow>(IAsyncEnumerable<TRow>, TextWriter, Options?, object?, CancellationToken)`](TODO)
   * Write static rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`ValueTask WriteDynamicAsync(IEnumerable<dynamic>, TextWriter, Options?, object?, CancellationToken)`](TODO)
   * Write dynamic rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]]
- [`ValueTask WriteDynamicAsync(IAsyncEnumerable<dynamic>, TextWriter, Options?, object?, CancellationToken)`](TODO)
   * Write dynamic rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`ValueTask WriteToFileAsync<TRow>(IEnumerable<TRow>, string, Options?, object?, CancellationToken)`](TODO)
   * Write static rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]] to a file
 - [`ValueTask WriteToFileAsync<TRow>(IAsyncEnumerable<TRow>, string, Options?, object?, CancellationToken)`](TODO)
   * Write static rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]] to a file
 - [`ValueTask WriteDynamicToFileAsync(IEnumerable<dynamic>, string, Options?, object?, CancellationToken)`](TODO)
   * Write dynamic rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]] to a file
 - [`ValueTask WriteDynamicToFileAsync(IAsyncEnumerable<dynamic>, string, Options?, object?, CancellationToken)`](TODO)
   * Write dynamic rows to the writer asynchronously with an optional [[Options|Options]] and [[context object|Contexts]] to a file

When writing to a file, Cesil will create the file (overwriting it if it already exists) and use the UTF-8 encoding when writing data.

<a name="inefficiency" />

# Inefficiency

Using [`CesilUtils`](TODO) introduces the following inefficiencies:

<a name="config" />

## IBoundConfiguration<TRow> Cannot Be Reused

[`CesilUtils`](TODO) has to make a new [[configuration|Configurations]] object for each invocation.  This involves extensively consulting the [`ITypeDescriber`](TODO) of the given (or default) [[Options|Options]], and generating some code for reading or writing members of various types.  Explicitly creating and managing your [`IBoundConfiguration<TRow>`](TODO) will let you re-use this work.

This inefficiency is only present if your code repeatedly reads or writes the same types with the same [[Options|Options]], giving you an opportunity to benefit from re-using the work.

<a name="async" />

## Async Fast Paths in IAsyncReader<TRow> And IAsyncWriter<TRow>

The `async` code behind the interfaces goes through substantial effort to avoid using any `async` machinery _if_ the code can complete synchronously without blocking.  By constrast, the code behind [`CesilUtils`](TODO) is relatively simple and naive - only leveraging [`ValueTask`](TODO) to avoid unnecessary allocations.

This inefficiency is only likely to matter in very hot code paths where completing synchronously is commonplace.

<a name="control" />

## Control

The various [[reading|Reading]], [[writing|Writing]], and [[configuration|Configurations]] interfaces provide many methods that allow to control exactly what Cesil does in a fine grained manner.  By contrast, [`CesilUtils`](TODO) only supports lazily reading and writing batches of rows to streams or files.

An incomplete list of things you can do with Cesil, but not directly with [`CesilUtils`](TODO) is:
 - read/write single rows
 - read directly into collections other than `IEnumerable<T>` and `IAsyncEnumerable<T>`
 - read/write comments
 - precisely control when things are disposed
 - read from a [`PipeReader`](TODO) or a [`ReadOnlySequence<char|byte>`](TODO)
 - write to a [`PipeWriter`](TODO) or an [`IBufferWriter<char|byte>`](TODO)
 - reuse or pre-allocate rows to be populated when reading