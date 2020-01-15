# Contexts

 - [Introduction](#introduction)
 - [`ReadContext`](#read)
 - [`WriteContext`](#write)
 - [Custom Contexts](#custom)

<a name="introduction" />

# Introduction

In addition to [[Options|Options]] and [[IBoundConfiguration|Configurations]] for controlling "high level" behavior during reading and writing, Cesil provides read and write specific contextual information at certain points during operation.  Cesil also allows an arbitrary `object` to be attached at these points.

<a name="read" />

# `ReadContext`

[`ReadContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html) is a `readonly struct` which exposes the following members:

 - [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html#Cesil_ReadContext_Options) - the current [[Options|Options]].
 - [`Mode`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html#Cesil_ReadContext_Mode) - a [`ReadContextMode`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContextMode.html), one of:
   * `ReadContextMode.ReadingColumn` - when a particular column is being read.
   * `ReadContextMode.ReadingRow` - when a row is being read, but a particular column hasn't been decided on yet.
   * `ReadContextMode.ConvertingColumn` - when a particular column is being converted to a concrete type during dynamic deserialization.
   * `ReadContextMode.ConvertingRow` - when a particular row is being converted to a concrete type during dynamic deserialization.
 - [`RowNumber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html#Cesil_ReadContext_RowNumber) - the 0-based index of the current row being read.
 - [`HasColumn`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html#Cesil_ReadContext_HasColumn) - `true` if `Column` is set, `false` if `Column` will throw
   * This is a convenience property for checking if `Mode` is one of `ReadContextMode.ReadingColumn` or `ReadContextMode.ConvertingColumn`
 - [`Column`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html#Cesil_ReadContext_Column) - returns the `ColumnIdentifier` for the current column, if available.  Throws if not available.
   * `Column` will only be available if `Mode` is one of `ReadContextMode.ReadingColumn` or `ReadContextMode.ConvertingColumn`
 - [`Context`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html#Cesil_ReadContext_Context) - an `object?` provided when the [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) or [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html) was created

[`ReadContexts`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html) are made available to all:

 - [[Dynamic Row Converters|Dynamic Row Converters]]
 - [[Instance Providers|Instance Providers]]
 - [[Parsers|Parsers]]
 - [[Setters|Setters]]
 - [`ITypeDescribers`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html)

<a name="write" />

# `WriteContext`

[`WriteContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html) is a `readonly struct` which exposes the following members:

 - `Options` - the current [[Options|Options]].
 - [`Mode`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html#Cesil_WriteContext_Mode) - a [`WriteContextMode`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContextMode.html), one of: 
   * `WriteContextMode.DiscoveringColumns` - when a dynamic writer is determining the columns in row.
   * `WriteContextMode.DiscoveringCells` - when a dynamic writer discovering cells in a row.
   * `WriteContextMode.WritingColumn` - when a writer of any kind is writing a single column.
 - [`HasRowNumber`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html#Cesil_WriteContext_HasRowNumber) - `true` if `RowNumber` is set, `false` if `RowNumber` will throw.
   * This is a convenience property for checking if `Mode` is one of `WriteContextMode.WritingColumn` or `WriteContextMode.DiscoveringCells`.
 - [`RowNumber`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html#Cesil_WriteContext_RowNumber) - returns the 0-based index of the row being written, if available.  Throws if not available.
   * `RowNumber` will only be available if `Mode` is one of `WriteContextMode.WritingColumn` or `WriteContextMode.DiscoveringCells`.
 - [`Context`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html#Cesil_WriteContext_Context) - an `object?` provided when the [`IWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IWriter-1.html) or [`IAsyncWriter<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncWriter-1.html) was created.

[`WriteContexts`](https://kevin-montrose.github.io/Cesil/api/Cesil.WriteContext.html) are made available to all:

 - [[Formatters|Formatters]]
 - [[Getters|Getters]]
 - [[ShouldSerializes|Should Serializes]]
 - [`ITypeDescribers`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html)

<a name="custom" />

# Custom Contexts

As a convenience, Cesil allows an arbitrary `object` to be attached to all [`ReadContexts`](#read) and [`WriteContexts`](#write).  To do so, use the `context` parameter on any `CreateXXX(...)` method on [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html).

Cesil treats any custom context as an opaque value, no attempt is made to synchronize access or manage lifetimes.  If your context object requires special care when used, you will need to ensure proper care manually - this may require a custom [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) or a wrapper around the context object.