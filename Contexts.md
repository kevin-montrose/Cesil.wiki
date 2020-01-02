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

[`ReadContext`](TODO) is a `readonly struct` which exposes the following members:

 - [`Options`](TODO) - the current [[Options|Options]].
 - [`Mode`](TODO) - a [`ReadContextMode`](TODO), one of:
   * `ReadContextMode.ReadingColumn` - when a particular column is being read.
   * `ReadContextMode.ReadingRow` - when a row is being read, but a particular column hasn't been decided on yet.
   * `ReadContextMode.ConvertingColumn` - when a particular column is being converted to a concrete type during dynamic deserialization.
   * `ReadContextMode.ConvertingRow` - when a particular row is being converted to a concrete type during dynamic deserialization.
 - [`RowNumber`](TODO) - the 0-based index of the current row being read.
 - [`HasColumn`](TODO) - `true` if `Column` is set, `false` if `Column` will throw
   * This is a convenience property for checking if `Mode` is one of `ReadContextMode.ReadingColumn` or `ReadContextMode.ConvertingColumn`
 - [`Column`](TODO) - returns the `ColumnIdentifier` for the current column, if available.  Throws if not available.
   * `Column` will only be available if `Mode` is one of `ReadContextMode.ReadingColumn` or `ReadContextMode.ConvertingColumn`
 - [`Context`](TODO) - an `object?` provided when the [`IReader<TRow>`](TODO) or [`IAsyncReader<TRow>`](TODO) was created

[`ReadContexts`](TODO) are made available to all:

 - [[Dynamic Row Converters|Dynamic Row Converters]]
 - [[Instance Providers|Instance Providers]]
 - [[Parsers|Parsers]]
 - [[Setters|Setters]]
 - [`ITypeDescribers`](TODO)

<a name="write" />

# `WriteContext`

[`WriteContext`](TODO) is a `readonly struct` which exposes the following members:

 - `Options` - the current [[Options|Options]].
 - [`Mode`](TODO) - a [`WriteContextMode`](TODO), one of: 
   * `WriteContextMode.DiscoveringColumns` - when a dynamic writer is determining the columns in row.
   * `WriteContextMode.DiscoveringCells` - when a dynamic writer discovering cells in a row.
   * `WriteContextMode.WritingColumn` - when a writer of any kind is writing a single column.
 - [`HasRowNumber`](TODO) - `true` if `RowNumber` is set, `false` if `RowNumber` will throw.
   * This is a convenience property for checking if `Mode` is one of `WriteContextMode.WritingColumn` or `WriteContextMode.DiscoveringCells`.
 - [`RowNumber`](TODO) - returns the 0-based index of the row being written, if available.  Throws if not available.
   * `RowNumber` will only be available if `Mode` is one of `WriteContextMode.WritingColumn` or `WriteContextMode.DiscoveringCells`.
 - [`Context`](TODO) - an `object?` provided when the [`IWriter<TRow>`](TODO) or [`IAsyncWriter<TRow>`](TODO) was created.

[`WriteContexts`](TODO) are made available to all:

 - [[Formatters|Formatters]]
 - [[Getters|Getters]]
 - [[ShouldSerializes|Should Serializes]]
 - [`ITypeDescribers`](TODO)

<a name="custom" />

# Custom Contexts

As a convenience, Cesil allows an arbitrary `object` to be attached to all [`ReadContexts`](#read) and [`WriteContexts`](#write).  To do so, use the `context` parameter on any `CreateXXX(...)` method on [`IBoundConfiguration<TRow>`](TODO).

Cesil treats any custom context as an opaque value, no attempt is made to synchronize access or manage lifetimes.  If your context object requires special care when used, you will need to ensure proper care manually - this may require a custom [`ITypeDescriber`](TODO) or a wrapper around the context object.