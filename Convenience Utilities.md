# Convenience Utilities

 - [Introduction](#introduction)
 - [Reading](#reading)
 - [Writing](#writing)

<a name="introduction"/>

# Introduction

Cesil provides the [`CesilUtils`](TODO) class which has a number of methods for quickly reading and writing data to and from streams or files.  These methods are not the most performant or most configurable ways to use Cesil, but they are very quick to use.

<a name="reading"/>

# Reading

[`CesilUtils`](TODO) exposes the following methods for quick reading:

 - [`IEnumerable<TRow> Read<TRow>(TextReader, Options?, object?)`](TODO)
   * Enumerate static rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`IEnumerable<TRow> ReadFromFile<TRow>(string, Options?, object?)`](TODO)
   * Enumerate static rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]] from a file
 - [`IEnumerable<dynamic> ReadDynamic(TextReader, Options?, object?)`](TODO)
   * Enumerate dynamic rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]]
 - [`IEnumerable<dynamic> ReadDynamicFromFile(string, Options?, object?)`](TODO)
   * Enumerate dynamic rows off the reader with an optional [[Options|Options]] and [[context object|Contexts]] from a file
 - [`IAsyncEnumerable<TRow> ReadAsync<TRow>(TextReader, Options?, object?, CancellationToken)`](TODO)
   * Enumerate static rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO)
 - [`IAsyncEnumerable<TRow> ReadFromFileAsync<TRow>(string, Options?, object?, CancellationToken)`](TODO)
   * Enumerate static rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO) from a file
 - [`IAsyncEnumerable<dynamic> ReadDynamicAsync(TextReader, Options?, object?, CancellationToken)`](TODO)
   * Enumerate dynamic rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO)
 - [`IAsyncEnumerable<dynamic> ReadDynamicFromFileAsync(TextReader, Options?, object?, CancellationToken)`](TODO)
   * Enumerate dynamic rows asynchronously off the reader with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](TODO) from a file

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