# Cesil

 - [Introduction](#introduction)
 - [Quick Start](#quick-start)
   - [Example: Reading Synchronously](#reading-sync)
   - [Example: Reading Asynchronously](#reading-async)
   - [Example: Writing Synchronously](#writing-sync)
   - [Example: Writing Asynchronously](#writing-async)
 - [Supported Data Streams](#streams)
 - [Customization](#customization)
 - [Type Describers](#type-describers)
 - [Source Generators](#sourcegenerators)
 - [Performance](#performance)
 - [Contributing](#contributing)

<a name="introduction" />

# Introduction

[Cesil](https://github.com/kevin-montrose/Cesil) is a modern .NET library for reading and writing [Delimiter-Separated Values](https://en.wikipedia.org/wiki/Delimiter-separated_values) (DSVs), the most common of which is [Comma-Separated Values](https://en.wikipedia.org/wiki/Comma-separated_values) (CSVs).

Cesil supports reading and writing, in synchronous and asychronous ways, static and dynamic data types.  Cesil requires .NET Core 3.0+.

<a name="quick-start" />

# Quick Start

 1. Install the latest Cesil off of [Nuget](https://www.nuget.org/packages/Cesil/).
 2. Add `using Cesil;` to your C# file
 3. Use one of the `EnumerateXXX(...)` or `WriteXXX(...)` methods on [`CesilUtils`](https://kevin-montrose.github.io/Cesil/api/Cesil.CesilUtils.html) to read or write

Continue reading for the more configurable ways to use Cesil.

<a name="reading-sync" />

## Example: Reading Synchronously

Using a [[convient method|Convenience Utilities#reading]]:

```csharp
using Cesil;

// ...

using(TextReader reader = /* some TextReader */)
{
  IEnumerable<MyType> rows = CesilUtils.Enumerate<MyType>(reader);
}
```

In a more explicit, and configurable, way using [[explicit configuration|Configurations]] and [[options|Options]].

```csharp
using Cesil;

// ...

Options myOptions = /* ... */
IBoundConfiguration<MyType> myConfig = Configuration.For<MyType>(myOptions);

using(TextReader reader = /* ... */)
using(IReader<MyType> csv = myConfig.CreateReader(reader))
{
  IEnumerable<MyType> rows = csv.EnumerateAll();
}
```

For more detail, see [[Reading|Reading]].

<a name="reading-async" />

## Example: Reading Asynchronously

Using a [[convient method|Convenience Utilities#reading]]:

```csharp
using Cesil;

// ...

using(TextReader reader = /* some TextReader */)
{
  IAsyncEnumerable<MyType> rows = CesilUtils.EnumerateAsync<MyType>(reader);
}
```

In a more explicit, and configurable, way using [[explicit configuration|Configurations]] and [[options|Options]].

```csharp
using Cesil;

// ...

Options myOptions = /* ... */
IBoundConfiguration<MyType> myConfig = Configuration.For<MyType>(myOptions);

using(TextReader reader = /* ... */)
await using(IAsyncReader<MyType> csv = myConfig.CreateAsyncReader(reader))
{
  IAsyncReader<MyType> rows = csv.EnumerateAllAsync();
}
```

For more detail, see [[Reading|Reading]].

<a name="writing-sync" />

## Example: Writing Synchronously

Using a [[convient method|Convenience Utilities#writing]]:

```csharp
using Cesil;

// ...

IEnumerable<MyType> myRows = /* ... */

using(TextWriter writer = /* .. */)
{
  CesilUtilities.Write(myRows, writer);
}
```

In a more explicit, and configurable, way using [[explicit configuration|Configurations]] and [[options|Options]].

```csharp
using Cesil;

// ...

IEnumerable<MyType> myRows = /* ... */

Options myOptions = /* ... */
IBoundConfiguration<MyType> myConfig = Configuration.For<MyType>(myOptions);

using(TextWriter writer = /* ... */)
using(IWriter<MyType> csv = myConfig.CreateWriter(writer))
{
  csv.WriteAll(myRows);
}
```

For more detail, see [[Writing|Writing]].

<a name="writing-async" />

## Example: Writing Asynchronously

Using a [[convient method|Convenience Utilities#writing]]:

```csharp
using Cesil;

// ...

// IAsyncEnumerable<MyType> will also work
IEnumerable<MyType> myRows = /* ... */

using(TextWriter writer = /* .. */)
{
  await CesilUtilities.WriteAsync(myRows, writer);
}
```

In a more explicit, and configurable, way using [[explicit configuration|Configurations]] and [[options|Options]].

```csharp
using Cesil;

// ...

// IAsyncEnumerable<MyType> will also work
IEnumerable<MyType> myRows = /* ... */

Options myOptions = /* ... */
IBoundConfiguration<MyType> myConfig = Configuration.For<MyType>(myOptions);

using(TextWriter writer = /* ... */)
await using(IWriter<MyType> csv = myConfig.CreateAsyncWriter(writer))
{
  await csv.WriteAllAsync(myRows);
}
```

For more detail, see [[Writing|Writing]].

<a name="streams" />

# Supported Data Streams

Cesil can read and write to a number of different "stream" types, classes or interfaces that conceptually model streams of data.

For [[synchronously reading|Reading#synchronous]] with the [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) interface, Cesil supports:

 - [`ReadOnlySequence<byte>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.readonlysequence-1?view=netcore-3.0) with an accompanying [`Encoding`](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding?view=netcore-3.0)
 - [`ReadOnlySequence<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.readonlysequence-1?view=netcore-3.0)
 - [`TextReader`](https://docs.microsoft.com/en-us/dotnet/api/system.io.textreader?view=netcore-3.0)

For [[asynchronously reading|Reading#asynchronous]] with the [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html) interface, Cesil supports:

 - [`PipeReader`](https://docs.microsoft.com/en-us/dotnet/api/system.io.pipelines.pipereader?view=dotnet-plat-ext-3.0) with an accompanying [`Encoding`](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding?view=netcore-3.0)
 - [`TextReader`](https://docs.microsoft.com/en-us/dotnet/api/system.io.textreader?view=netcore-3.0)

For [[synchronously writing|Writing#synchronous]] with the [`IWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IWriter-1.html) interface, Cesil supports:

 - [`IBufferWriter<byte>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1?view=netcore-3.0) with an accompanying [`Encoding`](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding?view=netcore-3.0)
 - [`IBufferWriter<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.ibufferwriter-1?view=netcore-3.0)
 - [`TextWriter`](https://docs.microsoft.com/en-us/dotnet/api/system.io.textwriter?view=netcore-3.0)

For [[asynchronously writing|Writing#asynchronous]] with the [`IAsyncWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncWriter-1.html) interface, Cesil supports:

 - [`PipeWriter`](https://docs.microsoft.com/en-us/dotnet/api/system.io.pipelines.pipewriter?view=dotnet-plat-ext-3.0) with an accompanying [`Encoding`](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding?view=netcore-3.0)
 - [`TextWriter`](https://docs.microsoft.com/en-us/dotnet/api/system.io.textwriter?view=netcore-3.0)

<a name="customization" />

# Customization

By default when dealing with concrete types, Cesil will use [`Options.Default`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_Default) which assumes:

 - You're working with CSVs
   * The value delimiter is a `,`
 - Rows end in `\r\n`
 - Cells can be escaped with `"`
 - Within a cell, `"` can be escaped with another `"`
 - Headers are optional, and thus automatically detected, when reading
 - Headers are always written
 - Types are (de)serialized in keeping with "normal" .NET conventions
   * This is covered in more detail in [[the Default Type Describer|Default Type Describer]]
 - The final row will NOT be terminated with a new line when writing
 - Allocations come out of [`MemoryPool<char>.Shared`](https://docs.microsoft.com/en-us/dotnet/api/system.buffers.memorypool-1.shared?view=netcore-3.0)
 - Comments are not supported
 - Write buffering is enabled, but no size hint is given
 - Read buffering (which is always enabled) is not given a size hint
 - Dynamically read rows are disposed when the [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) or [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html) that last returned them is disposed
 - Whitespace is preserved

When dealing with `dynamic` (ie. using configurations obtained via [`Configuration.ForDynamic`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html#Cesil_Configuration_ForDynamic)), Cesil will us `Options.DynamicDefault` which is identical to `Options.Default` _except_ that headers are not optional when reading, and are assumed to be present.

Every method on `Configuration` accepts an optional [[Options|Options]], which will be used instead of the defaults documented above if set.  Custom [[Options|Options]] can be built with an [[OptionsBuilder|Options#building]]. [[Options|Options]] are immutable, thread-safe, and can be safely used by many readers or writers at the same time.

<a name="type-describers" />

# Type Describers

Cesil's default Options will use `TypeDescribers.Default`, as noted above.  This `ITypeDesciber` is a shared instance of [[DefaultTypeDescriber|Default Type Describer]] which implements "normal" .NET conventions around (de)serializing.

You can read more about what Cesil considers [["normal" here|Default Type Describer]], but in brief:

 - Requires any constructed types have a parameter-less constructor
 - Public properties are (de)serialized, provided they have public setters (for reading) and getters (for writing), and their type has a [[default formatter|Default Formatters]] and a [[default parser|Default Parsers]].
 - Any properties or fields with [`DataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=netcore-3.0) are (de)serialized, subject to the same setter/getter and type rules as above
 - Name, Order, and IsRequired on [`DataMemberAtribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=netcore-3.0) are respected
 - Any properties or fields with [`IgnoreDataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.ignoredatamemberattribute?view=netcore-3.0) are ignored
 - `ShouldSerializeXXX()` and `ResetXXX()` methods are discovered and used for (de)serialized properties

The above behavior applies to concrete types, when (de)serializing in a dynamic context Cesil falls back to that behavior for types that don't participate in the Dynamic Language Runtime.

`DefaultTypeDescriber` is extensible, with a [[number of virtual methods documented here|Default Type Describer]].  Cesil actually works in terms of the [`ITypeDescriber` interface](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html), which allows for behaviors that are completely unrelated to the "normal" .NET way.

<a name="sourcegenerators" />

# Source Generators

Cesil can be used without runtime code generation using Source Generators, which were added in C# 9.

To use them, you must add the [Cesil.SourceGenerator](https://www.nuget.org/packages/Cesil.SourceGenerator/) nuget package, and attach various attributes to the types you want to read and write.  Most of the customization options provided by Cesil can be achieved with Cesil.SourceGenerator, although there are some additional restrictions (primarily not being able to use delegates, and not being able to ignore member accessibility) due to the nature of source generators.

A simple example for reading a type:

```csharp
using System;
using Cesil;

namespace Foo 
{   
    [GenerateDeserializer]
    public class ReadMe
    {
        [DeserializerMember(ParserType=typeof(ReadMe), ParserMethodName=nameof(ForInt))]
        public int Bar { get; set; }
        [DeserializerMember(ParserType=typeof(ReadMe), ParserMethodName=nameof(ForString))]
        public string Fizz = """";
        
        private DateTime _Hello;
        [DeserializerMember(Name=""Hello"", ParserType=typeof(ReadMe), ParserMethodName=nameof(ForDateTime))]
        public void SomeMtd(DateTime dt) 
        { 
            _Hello = dt;
        }

        public DateTime GetHello()
        => _Hello;

        public ReadMe() { }

        public static bool ForInt(ReadOnlySpan<char> data, in ReadContext ctx, out int val)
        => int.TryParse(data, out val);

        public static bool ForString(ReadOnlySpan<char> data, in ReadContext ctx, out string val)
        {
            val = new string(data);
            return true;
        }

        public static bool ForDateTime(ReadOnlySpan<char> data, in ReadContext ctx, out DateTime val)
        => DateTime.TryParse(data, out val);
    }
}
```

And one for writing a type:

```csharp
using System;
using System.Buffers;
using Cesil;

namespace Foo 
{   
    [GenerateSerializer]
    public class WriteMe
    {
        [SerializerMember(FormatterType=typeof(WriteMe), FormatterMethodName=nameof(ForInt))]
        public int Bar { get; set; }
        [SerializerMember(FormatterType=typeof(WriteMe), FormatterMethodName=nameof(ForString))]
        public string Fizz = """";
        [SerializerMember(Name=""Hello"", FormatterType=typeof(WriteMe), FormatterMethodName=nameof(ForDateTime))]
        public DateTime SomeMtd() => new DateTime(2020, 11, 15, 0, 0, 0);

        public WriteMe() { }

        public static bool ForInt(int val, in WriteContext ctx, IBufferWriter<char> buffer)
        {
            var span = buffer.GetSpan(100);
            if(!val.TryFormat(span, out var written))
            {
                return false;
            }

            buffer.Advance(written);
            return true;
        }

        public static bool ForString(string val, in WriteContext ctx, IBufferWriter<char> buffer)
        {
            var span = buffer.GetSpan(val.Length);
            val.AsSpan().CopyTo(span);

            buffer.Advance(val.Length);
            return true;
        }

        public static bool ForDateTime(DateTime val, in WriteContext ctx, IBufferWriter<char> buffer)
        {
            var span = buffer.GetSpan(4);
            if(!val.Year.TryFormat(span, out var written))
            {
                return false;
            }

            buffer.Advance(written);
            return true;
        }
    }
}
```

Both examples include custom parsers or formatters, but this is just for demonstration's sake.  If you do not specify parsers or formatters, a [[default parser|Default Parsers]] or ][default formatter|Default Formatters]] will be used if on exists.

More details can be read in [[Source Generators]].

<a name="performance" />

# Performance

Cesil's focuses on ease of use and flexibility, but performance is important - especially as .NET is increasingly adopted for more performance critical code.  A set of benchmarks can be found Cesil's repo that cover the following cases:

 - [Synchronously writing rows a with single column of a built in type (`int`, `string`, `Uri`, etc.)](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Write/NarrowRowWriteSyncBenchmark.cs)
 - [Synchronously writing rows that columns for each built-in type](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Write/WideRowWriteSyncBenchmark.cs)
 - [Synchronously reading rows with a single column of a built in type](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Read/NarrowRowReadSyncBenchmark.cs)
 - [Synchronously reading rows with columns for each built-in type](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Read/WideRowReadSyncBenchmark.cs)
 - [Dynamic](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Write/NarrowRowDynamicWriteSyncBenchmark.cs) [versions](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Write/WideRowDynamicWriteSyncBenchmark.cs) [of](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Read/NarrowRowDynamicReadSyncBenchmark.cs) [the](https://github.com/kevin-montrose/Cesil/blob/master/Cesil.Benchmark/Benchmarks/Read/WideRowDynamicReadSyncBenchmark.cs) read and write benchmarks above

The benchmarks for static operations use [CsvHelper](https://joshclose.github.io/CsvHelper/) as a baseline comparison and the dynamic benchmarks compare to Cesil's static equivalent.  Each benchmark has an `InitializeAndTest()` method that assures, in DEBUG builds, that the output of the compared variants is identical.

A [sample run](https://github.com/kevin-montrose/Cesil/tree/master/BenchmarkResults/results) of all benchmarks (including some ones for internal implementation details) can be found in the repo.  A select subset of those results for static operations is shown below.

[![Benchmarking reading and writing for different row types and row counts](https://user-images.githubusercontent.com/1219467/83262812-8e691980-a18b-11ea-9915-7088b178a35e.png)](https://user-images.githubusercontent.com/1219467/83262812-8e691980-a18b-11ea-9915-7088b178a35e.png)

Dynamic operations aim to be no more than 3x slower than their static equivalent, but this naturally varies based on exactly is done with the returned `dynamic` rows.

<a name="contributing" />

# Contributing

Cesil is open source, under the [MIT](https://github.com/kevin-montrose/Cesil/blob/master/LICENSE) license.

Cesil intentionally exploits new functionality found in C# 8 and .NET Core 3.0+.  Early frameworks are not supported, by design.

Further reading:

 - [[Style guide|Style Guide]]
 - [[Testing and coverage|Testing And Coverage]]
 - [[Opinionated things|Opinions]]
 - [[Open Questions|Open Questions]]