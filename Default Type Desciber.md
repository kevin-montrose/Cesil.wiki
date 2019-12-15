# DefaultTypeDescriber

 - [Introduction](#introduction)
 - [Accessing `DefaultTypeDescriber`](#accessing)
 - [Serializing With Static Types](#serializing-static)
   - [Choosing Members](#ss-choosing)
   - [Reading Members](#ss-reading)
   - [Naming Columns](#ss-naming)
   - [Per-Row Conditional Serialization](#ss-should-serialize)
   - [Formatting](#ss-formatting)
   - [Ordering](#ss-ordering)
   - [Emiting Default Values](#ss-emiting)
 - [Deserializing With Static Types](#deserializing-static)
   - [Providing Instances](#ds-instance)
   - [Choosing Members](#ds-choosing)
   - [Setting Members](#ds-setting)
   - [Parsing](#ds-parsing)
   - [Ordering](#ds-ordering)
   - [Required Members](#ds-required)
   - [Per-Row Member Resets](#ds-resets)
 - [Serializing With `dynamic`](#serializing-dynamic)
   - [Kinds Of Dynamic Values](#sd-kinds)
   - [Enumerating Members](#sd-members)
   - [Filtering Members](#sd-filtering)
   - [Formatting](#sd-formatting)
   - [Ordering &amp; Naming](#sd-ordering-naming)
 - [Deserializing With `dynamic`](#deserializing-dynamic)
   - [Converting Rows](#dd-rows)
   - [Converting Cells](#dd-cells)
 - [Extension Guidance](#extension)

<a name="introduction" />

# Introduction

An instance of [`DefaultTypeDescriber`](TODO) is used by Cesil's default [`Options`](TODO) to enumerate members, create type instances, perform dynamic conversions, and otherwise describe types during read and write operations.

The `DefaultTypeDescriber` tries to do "what's expected" for a .NET (de)serializer, and will often fit your needs.  It has numerous extension points for when the default behavior is almost, but not quite, what is needed.  For radically different needs, Cesil also provides the [`ManualTypeDescriber`](TODO) and [`SurrogateTypeDescriber`](TODO) classes, and the option of directly implementating of [`ITypeDescriber`](TODO).

<a name="accessing" />

# Accessing `DefaultTypeDescriber`

While you can create new instances of `DefaultTypeDescriber` using it's [parameter-less constructor](TODO), there is also a pre-allocated shared instance on the [`TypeDescribers`](TODO) static class.  The shared instance is used by [`Options.Default`](TODO) and [`Options.DynamicDefault`](TODO).

<a name="serializing-static" />

# Serializing With Static Types

Controlling static serialization is done with the [`EnumerateMembersToSerialize(TypeInfo)`](TODO) method.  Additional extension points are documented below, but all behavior can also be customized by overriding this method directly.

<a name="ss-choosing" />

## Choosing Members

The `DefaultTypeDescriber` serializes all:

 - public instance properties, or field and properties with the [`DataMemberAttribute`](TODO)
   * without parameters
   * with getters
   * with non-void return type that have a default [`Formatter`](TODO)
   * unless decorated with [`IgnoreDataMember`](TODO)

This behavior can be customized by overriding [`ShouldSerialize(TypeInfo, PropertyInfo)`](TODO) and/or [`ShouldSerialize(TypeInfo, FieldInfo)`](TODO).

<a name="ss-reading" />

## Reading Members

The `DefaultTypeDescriber` reads properties using the [`Getter`](TODO) backed by their get method, and with a [`Getter`](TODO) backed directly by a field for fields.

This behavior can be customized by overriding [`GetGetter(TypeInfo, PropertyInfo)`](TODO) and/or [`GetGetter(TypeInfo, FieldInfo)`](TODO).

<a name="ss-naming" />

## Naming Columns

Each member is given their source name, unless they are decorated with a [`DataMemberAttribute`](TODO) with a non-null [`Name`](TODO).

This behavior can be customized by overriding [`GetSerializationName(TypeInfo, PropertyInfo)`](TODO) and/or [`GetSerializationName(TypeInfo, FieldInfo)`](TODO).

<a name="ss-should-serialize" />

## Per-Row Conditional Serialization

For any properties that are chosen for serialization if a method exists on the row being serialized named `ShouldSerializeXXX` where `XXX` is the name of the property, that method will be invoked for each row that is serialized.  It does not matter if the `ShouldSerializeXXX` method is public, it will be discovered if it has a non-public visibility.

The `ShouldSerializeXXX` method must return a `bool` - if it returns `false` the property is not included in the row being serialized.

If the `ShouldSerializeXXX` method is an instance method, it cannot take any parameters.  If it is a static method, it _may_ take 1 parameter that is of a type assignable from the row type.

By default, fields will never have a `ShouldSerializeXXX` method.

This behavior can be customized by overriding [`GetShouldSerialize(TypeInfo, PropertyInfo)`](TODO) and/or [`GetShouldSerialize(TypeInfo, FieldInfo)`](TODO).

<a name="ss-formatting" />

## Formatting

The default `Formatter`, obtained via calling [`Formatter.GetDefault(TypeInfo)`](TODO) with `FieldInfo.FieldType` or `PropertyInfo.PropertyType` as appropriate, is used for all selected members.

This behavior can be customized by overriding [`GetFormatter(TypeInfo, PropertyInfo)`](TODO) and/or [`GetFormatter(TypeInfo, FieldInfo)`](TODO).

<a name="ss-ordering" />

## Ordering

If a member has an explicit [`[DataMemberAttribute]`](TODO) with a non-null [`Order`](TODO), that is respected.

If these is a mix of explicit orders and null orders, members with explicit orders are moved to the front.

If no orders are specified, members will be ordered such that properties are serialized first and then fields.  Order within those sections is not specified.

This behavior can be customized by overriding [`GetOrder(TypeInfo, PropertyInfo)`](TODO) and/or [`GetOrder(TypeInfo, FieldInfo)`](TODO).

<a name="ss-emiting" />

## Emiting Default Values

By default, any selected member's value will always be written.

If a member has been decorated with [`[DataMemberAttribute]`](TODO) and a has [`EmitDefaultValue`](TODO) set to `false` then the default value of a member will not be written.

The default value for any reference type is `null`, and for value types is either 0 or (for user defined structs) a struct having all it's fields set to their default values.

This behavior can be customized by overriding [`GetEmitDefaultValue(TypeInfo, PropertyInfo)`](TODO) and/or [`GetEmitDefaultValue(TypeInfo, FieldInfo)`](TODO).

<a name="deserializing-static" />

# Deserializing With Static Types

Controlling static deserialization is done with the [`EnumerateMembersToDeserialize(TypeInfo)`](TODO) method.  Additional extension points are documented below, but all behavior can also be customized by overriding this method directly.

<a name="ds-instance" />

## Providing Instances

When deserializing, instances of the row type to populate must be provided.  `DefaultTypeDescriber` will use the parameterless constructor of the row type by default.

This behavior can be customized by overriding [`GetInstanceProvider(TypeInfo)`](TODO).

<a name="ds-choosing" />

## Choosing Members

The `DefaultTypeDescriber` deserializes all:

 - public instance properties, or field and properties with the [`DataMemberAttribute`](TODO)
   * with setters that take a single parameter
   * with property type that have a default [`Parser`](TODO)
   * unless decorated with [`IgnoreDataMember`](TODO)

This behavior can be customized by overriding [`ShouldDeserialize(TypeInfo, PropertyInfo)`](TODO) and/or [`ShouldDeserialize(TypeInfo, FieldInfo)`](TODO).

<a name="ds-setting" />

## Setting Members

For selected members, fields will be set directly and properties will be set via their set method.

This behavior can be customized by overriding [`GetSetter(TypeInfo, PropertyInfo)`](TODO) and/or [`GetSetter(TypeInfo, FieldInfo)`](TODO).

<a name="ds-parsing" />

## Parsing

The default `Parser`, obtained via calling [`Parser.GetDefault(TypeInfo)`](TODO) with `FieldInfo.FieldType` or `PropertyInfo.PropertyType` as appropriate, is used for all selected members.

This behavior can be customized by overriding [`GetParser(TypeInfo, PropertyInfo)`](TODO) and/or [`GetParser(TypeInfo, FieldInfo)`](TODO).

<a name="ds-ordering" />

## Ordering

Ordering is always calculated by the `DefaultTypeDescriber`, but will be discarded if there's an explicit header row during deserialization.

Otherwise, ordering logical is identical to (and shared with) [serializing logic](TODO).

<a name="ds-required" />

## Required Members

If a member is decorated with a [`DataMemberAttribute`](TODO) with `IsRequired` set to true, then a member is required during deserialization.

If a member is required then, if a cell is empty, an exception will be thrown rather than leaving the member set to it's default value.

This behavior can be customized by overriding [`GetIsRequired(TypeInfo, PropertyInfo)`](TODO) and/or [`GetIsRequired(TypeInfo, FieldInfo)`](TODO).

<a name="ds-resets" />

## Per-Row Member Resets

For any properties that are chosen for deserialization if a method exists on the row being deserialized named `ResetXXX` where `XXX` is the name of the property, that method will be invoked deserialized prior to the member being assigned.

The `ResetXXX` method must return void.

If the `ResetXXX` method is an instance method, it cannot take any parameters.  If it is a static method, it _may_ take 1 parameter that is of a type assignable from the row type.

By default, fields will never have a `ResetXXX` method.

This behavior can be customized by overriding [`GetReset(TypeInfo, PropertyInfo)`](TODO) and/or [`GetReset(TypeInfo, FieldInfo)`](TODO).

<a name="serializing-dynamic" />

# Serializing With `dynamic`

Controlling dynamic serialization is done with the [`GetCellsForDynamicRow(in WriteContext, dynamic)`](TODO) method.  Additional extension points are documented below, but all behavior can also be customized by overriding this method directly.

<a name="sd-kinds" />

## Kinds Of Dynamic Values

There are, broadly, two "kinds" of dynamic values: 

 1. Those types participating in the [Dynamic Language Runtime](TODO) (DLR)
 2. "Normal" .NET types, whose type is simply unknown at compile time

The kind of value will influence exact behavior, as documented below.  Generally speaking, using static serialization where possible will yield better performance and clearer code.

<a name="sd-members" />

## Enumerating Members

For DLR types (kind #1 above), [`DynamicMetaObject.GetDynamicMemberNames()`](TODO) will be used to enumerate members unless a type is "well known" in which case a faster, but logically equivalent, alternative will be used.

For all other types (kind #2 above), [`EnumerateMembersToSerialize`](TODO) will be used to discover members.

<a name="sd-filtering" />

## Filtering Members

By default, all members are included _unless_ an error is encountered fetching a value or determining a formatter.

This behavior can be customized by overriding [`ShouldIncludeCell(string, in WriteContext, dynamic)`](TODO).

<a name="sd-formatting" />

## Formatting

The default `Formatter`, obtained via calling [`Formatter.GetDefault(TypeInfo)`](TODO) with the runtime type of the retrieved value.

This behavior can be customized by overriding [`GetFormatter(TypeInfo, string, in WriteContext, dynamic)`](TODO).

<a name="sd-ordering-naming" />

## Ordering & Naming

Ordering and naming are implicit in the `IEnumerable<DynamicCellValue>` returned by [`GetCellsForDynamicRow(in WriteContext, dynamic)`](TODO).

In order to customize that behavior, override the that method directly.

<a name="deserializing-dynamic" />

# Deserializing With `dynamic`

When working with dynamic deserialization, no customization is done at "read time."  Instead, all customization happens at conversion time.

<a name="dd-rows" />

## Converting Rows

The `DefaultTypeDescriber` supports converting `dynamic` rows to:

 - [`ValueTuple`](TODO)
    * Any arity is supported
 - [`Tuple`](TODO)
    * Any arity is supported
 - [`IEnumerable<T>`](TODO)
 	* Assuming all cells can be converted to `T`
 - [`IEnumerable`](TODO)
 - Any custom type with a constructor of the same arity as the row
   * Assuming the cells in the row are in the same order as the constructor parameters, and can be converted to the parameter types
 - Any custom type with a zero-parameter constructor
   * Assumes that all the cells in the row are in named columns
   * Any properties (public, non-public, static, or instance) that shared name with a column will be assigned the matching cell value

This behavior can be customized by overriding [`GetDynamicRowConverter(in ReadContext, IEnumerable<ColumnIdentifier>, TypeInfo)`](TODO).

<a name="dd-cells" />

## Converting Cells

When converting individual cells, `DefaultTypeDescriber` will use a `Parser` backed by:

 - a one parameter constructor for the target type, taking `ReadOnlySpan<char>`
 - a two parameter constructor for the target type, taking `ReadOnlySpan<char>` and `in ReadContext`
 - the parser returned by `Parser.GetDefaultParser(TypeInfo)`

This behavior can be customized by overriding [`GetDynamicCellParserFor(in ReadContext, IEnumerable<ColumnIdentifier>, TypeInfo)`](TODO).

<a name="extension" />

# Extension Guidance

When extending `DefaultTypeDescriber` remember that it can be accessed from many different threads simultaneously, including threads that are far removed from the act of deserialization in cases involving `dynamic`.

Generally, assume that:

 - all members must be thread safe
 - all returned values must be immutable
 - all returned values may live past the lifetime of any single `IBoundConfiguration<T>`, `IReader<T>`, `IAsyncReader<T>`, `IWriter<T>`, or `IAsyncWriter<T>`