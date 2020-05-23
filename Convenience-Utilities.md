# Convenience Utilities

 - [Introduction](#introduction)
 - [Reading](#reading)
 - [Writing](#writing)
 - [Inefficiency](#inefficiency)
   - [`IBoundConfiguration<TRow>` Cannot Be Reused](#config)
   - [Async Fast Paths in `IAsyncReader<TRow>` And `IAsyncWriter<TRow>`](#async)
   - [Control](#control)

<a name="introduction"/>

# Introduction

Cesil provides the [`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) class which has a number of methods for quickly reading and writing data to and from streams or files.  These methods are not the most performant or most configurable ways to use Cesil, but they are very quick to use.

<a name="reading"/>

# Reading

[`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) exposes the following methods for quick reading:

 - [`IEnumerable<TRow> Enumerate<TRow>(TextReader, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_Enumerate__1_TextReader_Cesil_Options_System_Object_)
   * Enumerate static rows with an optional [[Options|Options]] and [[context object|Contexts]] from a TextReader
 - [`IEnumerable<TRow> EnumerateFromFile<TRow>(string, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateFromFile__1_System_String_Cesil_Options_System_Object_)
   * Enumerate static rows with an optional [[Options|Options]] and [[context object|Contexts]] from a file
 - [`IEnumerable<TRow> EnumerateFromString<TRow>(string, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateFromString__1_System_String_Cesil_Options_System_Object_)
   * Enumerate static rows with an optional [[Options|Options]] and [[context object|Contexts]] from a string
 - [`IEnumerable<dynamic> EnumerateDynamic(TextReader, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateDynamic_TextReader_Cesil_Options_System_Object_)
   * Enumerate dynamic rows with an optional [[Options|Options]] and [[context object|Contexts]] from a TextReader
 - [`IEnumerable<dynamic> EnumerateDynamicFromFile(string, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateDynamicFromFile_System_String_Cesil_Options_System_Object_)
   * Enumerate dynamic rows with an optional [[Options|Options]] and [[context object|Contexts]] from a file
 - [`IEnumerable<dynamic> EnumerateDynamicFromString(string, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateDynamicFromString_System_String_Cesil_Options_System_Object_)
   * Enumerate dynamic rows with an optional [[Options|Options]] and [[context object|Contexts]] from a string
 - [`IAsyncEnumerable<TRow> EnumerateAsync<TRow>(TextReader, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateAsync__1_TextReader_Cesil_Options_System_Object_CancellationToken_)
   * Enumerate static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) from a TextReader
 - [`IAsyncEnumerable<TRow> EnumerateFromFileAsync<TRow>(string, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateFromFileAsync__1_System_String_Cesil_Options_System_Object_CancellationToken_)
   * Enumerate static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) from a file
 - [`IAsyncEnumerable<TRow> EnumerateFromStringAsync<TRow>(string, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateFromStringAsync__1_System_String_Cesil_Options_System_Object_CancellationToken_)
   * Enumerate static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) from a string
 - [`IAsyncEnumerable<dynamic> EnumerateDynamicAsync(TextReader, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateDynamicAsync_TextReader_Cesil_Options_System_Object_CancellationToken_)
   * Enumerate dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) from a TextReader
 - [`IAsyncEnumerable<dynamic> EnumerateDynamicFromFileAsync(TextReader, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateDynamicFromFileAsync_System_String_Cesil_Options_System_Object_CancellationToken_)
   * Enumerate dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) from a file
 - [`IAsyncEnumerable<dynamic> EnumerateDynamicFromStringAsync(TextReader, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_EnumerateDynamicFromStringAsync_System_String_Cesil_Options_System_Object_CancellationToken_)
   * Enumerate dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) from a string

All returned enumerations are lazy, that is work will happen as you enumerate them.

When reading from a file, Cesil will attempt to detect encodings automatically using [`StreamReader's`](https://docs.microsoft.com/en-us/dotnet/api/system.io.streamreader?view=netcore-3.0) byte-order mark (BOM) inspection logic.

<a name="writing"/>

# Writing

[`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) exposes the following methods for quick reading:

 - [`void Write<TRow>(IEnumerable<TRow>, TextWriter, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_Write__1_System_Collections_Generic_IEnumerable___0__TextWriter_Cesil_Options_System_Object_)
   * Write static rows with an optional [[Options|Options]] and [[context object|Contexts]] to a TextWriter
 - [`void WriteToFile<TRow>(IEnumerable<TRow>, string, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteToFile__1_System_Collections_Generic_IEnumerable___0__System_String_Cesil_Options_System_Object_)
   * Write static rows with an optional [[Options|Options]] and [[context object|Contexts]] to a file
 - [`void WriteToString<TRow>(IEnumerable<TRow>, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteToString__1_System_Collections_Generic_IEnumerable___0__Cesil_Options_System_Object_)
   * Write static rows with an optional [[Options|Options]] and [[context object|Contexts]] to a string
 - [`void WriteDynamic(IEnumerable<dynamic>, TextWriter, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamic_System_Collections_Generic_IEnumerable_System_Object__TextWriter_Cesil_Options_System_Object_)
   * Write dynamic rows with an optional [[Options|Options]] and [[context object|Contexts]] to a TextWriter
 - [`void WriteDynamicToFile(IEnumerable<dynamic>, string, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicToFile_System_Collections_Generic_IEnumerable_System_Object__System_String_Cesil_Options_System_Object_)
   * Write dynamic rows with an optional [[Options|Options]] and [[context object|Contexts]] to a file
 - [`void WriteDynamicToString(IEnumerable<dynamic>, Options?, object?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicToString_System_Collections_Generic_IEnumerable_System_Object__Cesil_Options_System_Object_)
   * Write dynamic rows with an optional [[Options|Options]] and [[context object|Contexts]] to a string
 - [`ValueTask WriteAsync<TRow>(IEnumerable<TRow>, TextWriter, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteAsync__1_System_Collections_Generic_IEnumerable___0__TextWriter_Cesil_Options_System_Object_CancellationToken_)
   * Write static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a TextWriter
 - [`ValueTask WriteAsync<TRow>(IAsyncEnumerable<TRow>, TextWriter, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteAsync__1_IAsyncEnumerable___0__TextWriter_Cesil_Options_System_Object_CancellationToken_)
   * Write static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a TextWriter
 - [`ValueTask WriteDynamicAsync(IEnumerable<dynamic>, TextWriter, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicAsync_System_Collections_Generic_IEnumerable_System_Object__TextWriter_Cesil_Options_System_Object_CancellationToken_)
   * Write dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a TextWriter
 - [`ValueTask WriteDynamicAsync(IAsyncEnumerable<dynamic>, TextWriter, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicAsync_IAsyncEnumerable_System_Object__TextWriter_Cesil_Options_System_Object_CancellationToken_)
   * Write dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a TextWriter
 - [`ValueTask WriteToFileAsync<TRow>(IEnumerable<TRow>, string, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteToFileAsync__1_System_Collections_Generic_IEnumerable___0__System_String_Cesil_Options_System_Object_CancellationToken_)
   * Write static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a file
 - [`ValueTask WriteToFileAsync<TRow>(IAsyncEnumerable<TRow>, string, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteToFileAsync__1_IAsyncEnumerable___0__System_String_Cesil_Options_System_Object_CancellationToken_)
   * Write static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a file
 - [`ValueTask WriteToStringAsync<TRow>(IEnumerable<TRow>, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteToStringAsync__1_System_Collections_Generic_IEnumerable___0__Cesil_Options_System_Object_CancellationToken_)
   * Write static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a string
 - [`ValueTask WriteToStringAsync<TRow>(IAsyncEnumerable<TRow>, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteToStringAsync__1_IAsyncEnumerable___0__Cesil_Options_System_Object_CancellationToken_)
   * Write static rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a string
 - [`ValueTask WriteDynamicToFileAsync(IEnumerable<dynamic>, string, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicToFileAsync_System_Collections_Generic_IEnumerable_System_Object__System_String_Cesil_Options_System_Object_CancellationToken_)
   * Write dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a file
 - [`ValueTask WriteDynamicToFileAsync(IAsyncEnumerable<dynamic>, string, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicToFileAsync_IAsyncEnumerable_System_Object__System_String_Cesil_Options_System_Object_CancellationToken_)
   * Write dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a file
 - [`ValueTask WriteDynamicToStringAsync(IEnumerable<dynamic>, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicToStringAsync_System_Collections_Generic_IEnumerable_System_Object__Cesil_Options_System_Object_CancellationToken_)
   * Write dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a string
 - [`ValueTask WriteDynamicToStringAsync(IAsyncEnumerable<dynamic>, Options?, object?, CancellationToken)`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html#Cesil_CesilUtils_WriteDynamicToStringAsync_IAsyncEnumerable_System_Object__Cesil_Options_System_Object_CancellationToken_)
   * Write dynamic rows asynchronously with an optional [[Options|Options]], [[context object|Contexts]], and [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.none?view=netcore-3.0) to a string

When writing to a file, Cesil will create the file (overwriting it if it already exists) and use the UTF-8 encoding when writing data.

<a name="inefficiency" />

# Inefficiency

Using [`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) introduces the following inefficiencies:

<a name="config" />

## `IBoundConfiguration<TRow>` Cannot Be Reused

[`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) makes a new [[configuration|Configurations]] object for each invocation.  This involves extensively consulting the [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) of the given (or default) [[Options|Options]], and generating some code for reading or writing members of various types.  Explicitly creating and managing your [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) will let you re-use this work.

This inefficiency is only present if your code repeatedly reads or writes the same types with the same [[Options|Options]], giving you an opportunity to benefit from re-using the work.

<a name="async" />

## Async Fast Paths in `IAsyncReader<TRow>` And `IAsyncWriter<TRow>`

The `async` code behind the interfaces goes through substantial effort to avoid using any `async` machinery _if_ the code can complete synchronously without blocking.  By contrast, the code behind [`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) is relatively simple and naive - only leveraging [`ValueTask`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask?view=netcore-3.0) to avoid unnecessary allocations.

This inefficiency is only likely to matter in very hot code paths where completing synchronously is commonplace.

<a name="control" />

## Control

The various [[reading|Reading]], [[writing|Writing]], and [[configuration|Configurations]] interfaces provide many methods that allow to control exactly what Cesil does in a fine grained manner.  By contrast, [`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) only supports lazily reading and writing batches of rows to streams, files, or strings.

An incomplete list of things you can do with Cesil, but not directly with [`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) is:
 - read/write single rows
 - read directly into collections other than `IEnumerable<T>` and `IAsyncEnumerable<T>`
 - read/write comments
 - precisely control when things are disposed
 - read from a [`PipeReader`](https://docs.microsoft.com/en-us/dotnet/api/system.io.pipelines.pipereader?view=dotnet-plat-ext-3.0) or a [`ReadOnlySequence<char|byte>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.readonlysequence-1?view=netcore-3.0)
 - write to a [`PipeWriter`](https://docs.microsoft.com/en-us/dotnet/api/system.io.pipelines.pipewriter?view=dotnet-plat-ext-3.0) or an [`IBufferWriter<char|byte>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1?view=netcore-3.0)
 - reuse or pre-allocate rows to be populated when reading