# Default Type Describer

 - [Introduction](#introduction)
 - [Accessing `DefaultTypeDescriber`](#accessing)
 - [Serializing With Static Types](#serializing-static)
   - [Choosing Members](#ss-choosing)
   - [Reading Members](#ss-reading)
   - [Naming Columns](#ss-naming)
   - [Per-Row Conditional Serialization](#ss-should-serialize)
   - [Formatting](#ss-formatting)
   - [Ordering](#ss-ordering)
   - [Emitting Default Values](#ss-emitting)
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
 - [Special Handling Of Single Column Rows](#single-column)
 - [Caches](#caches)
 - [Extension Guidance](#extension)

<a name="introduction" />

# Introduction

An instance of [`DefaultTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html) is used by Cesil's default [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) to enumerate members, create type instances, perform dynamic conversions, and otherwise describe types during read and write operations.

The `DefaultTypeDescriber` tries to do "what's expected" for a .NET (de)serializer, and will often fit your needs.  It has numerous extension points for when the default behavior is almost, but not quite, what is needed.  For radically different needs, Cesil also provides the [`ManualTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ManualTypeDescriber.html) and [`SurrogateTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.SurrogateTypeDescriber.html) classes, and the option of directly implementating [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html).

<a name="accessing" />

# Accessing `DefaultTypeDescriber`

While you can create new instances of `DefaultTypeDescriber` using it's [parameter-less constructor](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber__ctor), there is also a pre-allocated shared instance on the [`TypeDescribers`](https://kevin-montrose.github.io/Cesil/api/Cesil.TypeDescribers.html#Cesil_TypeDescribers_Default) static class.  The shared instance is used by [`Options.Default`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_Default) and [`Options.DynamicDefault`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html#Cesil_Options_DynamicDefault).

<a name="serializing-static" />

# Serializing With Static Types

Controlling static serialization is done with the [`EnumerateMembersToSerialize(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_EnumerateMembersToSerialize_TypeInfo_) method.  Additional extension points are documented below, but all behavior can also be customized by overriding this method directly.

<a name="ss-choosing" />

## Choosing Members

The `DefaultTypeDescriber` serializes all:

 - public instance properties, or field and properties with the [`DataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=net-5.0)
   * without parameters
   * with getters
   * with non-void return type that have a default [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html)
   * unless decorated with [`IgnoreDataMember`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.ignoredatamemberattribute?view=net-5.0)

This behavior can be customized by overriding [`ShouldSerialize(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_ShouldSerialize_TypeInfo_PropertyInfo_) and/or [`ShouldSerialize(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_ShouldSerialize_TypeInfo_FieldInfo_).

<a name="ss-reading" />

## Reading Members

The `DefaultTypeDescriber` reads properties using the [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) backed by their get method, and with a [`Getter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Getter.html) backed directly by a field for fields.

This behavior can be customized by overriding [`GetGetter(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetGetter_TypeInfo_PropertyInfo_) and/or [`GetGetter(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetGetter_TypeInfo_FieldInfo_).

<a name="ss-naming" />

## Naming Columns

Each member is given their source name, unless they are decorated with a [`DataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=net-5.0) with a non-null [`Name`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute.name?view=net-5.0).

This behavior can be customized by overriding [`GetSerializationName(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetSerializationName_TypeInfo_PropertyInfo_) and/or [`GetSerializationName(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetSerializationName_TypeInfo_FieldInfo_).

<a name="ss-should-serialize" />

## Per-Row Conditional Serialization

For any properties that are chosen for serialization if a method exists on the row being serialized named `ShouldSerializeXXX` where `XXX` is the name of the property, that method will be invoked for each row that is serialized.  It does not matter if the `ShouldSerializeXXX` method is public, it will be discovered if it has a non-public visibility.

The `ShouldSerializeXXX` method must return a `bool` - if it returns `false` the property is not included in the row being serialized.

If the `ShouldSerializeXXX` method is an instance method, it cannot take any parameters.  If it is a static method, it _may_ take 1 parameter that is of a type assignable from the row type.

By default, fields will never have a `ShouldSerializeXXX` method.

This behavior can be customized by overriding [`GetShouldSerialize(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetShouldSerialize_TypeInfo_PropertyInfo_) and/or [`GetShouldSerialize(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetShouldSerialize_TypeInfo_FieldInfo_).

<a name="ss-formatting" />

## Formatting

The default `Formatter`, obtained via calling [`Formatter.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_GetDefault_TypeInfo_) with `FieldInfo.FieldType` or `PropertyInfo.PropertyType` as appropriate, is used for all selected members.

This behavior can be customized by overriding [`GetFormatter(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetFormatter_TypeInfo_PropertyInfo_) and/or [`GetFormatter(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetFormatter_TypeInfo_System_String_Cesil_WriteContext__System_Object_).

<a name="ss-ordering" />

## Ordering

If a member has an explicit [`[DataMemberAttribute]`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=net-5.0) with an [`Order`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute.order?view=net-5.0), != -1 that is respected.

If these is a mix of explicit orders and null orders, members with explicit orders are moved to the front.

If no orders are specified, members will be ordered such that properties are serialized first and then fields.  Order within those sections is not specified.

This behavior can be customized by overriding [`GetOrder(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetOrder_TypeInfo_PropertyInfo_) and/or [`GetOrder(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetOrder_TypeInfo_FieldInfo_).

<a name="ss-emitting" />

## Emitting Default Values

By default, any selected member's value will always be written.

If a member has been decorated with [`[DataMemberAttribute]`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=net-5.0) and a has [`EmitDefaultValue`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute.emitdefaultvalue?view=net-5.0) set to `false` then the default value of a member will not be written.

The default value for any reference type is `null`, and for value types is either 0 or (for user defined structs) a struct having all it's fields set to their default values.

This behavior can be customized by overriding [`GetEmitDefaultValue(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetEmitDefaultValue_TypeInfo_PropertyInfo_) and/or [`GetEmitDefaultValue(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetEmitDefaultValue_TypeInfo_FieldInfo_).

<a name="deserializing-static" />

# Deserializing With Static Types

Controlling static deserialization is done with the [`EnumerateMembersToDeserialize(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_EnumerateMembersToDeserialize_TypeInfo_) method.  Additional extension points are documented below, but all behavior can also be customized by overriding this method directly.

<a name="ds-instance" />

## Providing Instances

When deserializing, instances of the row type to populate must be provided.  `DefaultTypeDescriber` will use the parameter-less constructor of the row type by default.

This behavior can be customized by overriding [`GetInstanceProvider(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetInstanceProvider_TypeInfo_).

<a name="ds-choosing" />

## Choosing Members

The `DefaultTypeDescriber` deserializes all:

 - public instance properties, or field and properties with the [`DataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=net-5.0)
   * with setters that take a single parameter
   * with property type that have a default [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html)
   * unless decorated with [`IgnoreDataMember`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.ignoredatamemberattribute?view=net-5.0)

This behavior can be customized by overriding [`ShouldDeserialize(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_ShouldDeserialize_TypeInfo_PropertyInfo_) and/or [`ShouldDeserialize(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_ShouldDeserialize_TypeInfo_FieldInfo_).

<a name="ds-setting" />

## Setting Members

For selected members, fields will be set directly and properties will be set via their set method.

This behavior can be customized by overriding [`GetSetter(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetSetter_TypeInfo_PropertyInfo_), [`GetSetter(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetSetter_TypeInfo_FieldInfo_), or [`GetSetter(TypeInfo)`]()

<a name="ds-parsing" />

## Parsing

The default `Parser`, obtained via calling [`Parser.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_GetDefault_TypeInfo_) with `FieldInfo.FieldType` or `PropertyInfo.PropertyType` as appropriate, is used for all selected members.

This behavior can be customized by overriding [`GetParser(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetParser_TypeInfo_PropertyInfo_), [`GetParser(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetParser_TypeInfo_FieldInfo_), or [`GetParser(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetParser_TypeInfo_).

<a name="ds-ordering" />

## Ordering

Ordering is always calculated by the `DefaultTypeDescriber`, but will be discarded if there's an explicit header row during deserialization.

Otherwise, ordering logical is identical to (and shared with) [serializing logic](#ss-ordering).

<a name="ds-required" />

## Required Members

If a member is decorated with a [`DataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=net-5.0) with `IsRequired` set to true, then a member is required during deserialization.

If a member is required then, if a cell is empty, an exception will be thrown rather than leaving the member set to it's default value.

This behavior can be customized by overriding [`GetIsRequired(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetIsRequired_TypeInfo_PropertyInfo_) and/or [`GetIsRequired(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetIsRequired_TypeInfo_FieldInfo_).

<a name="ds-resets" />

## Per-Row Member Resets

For any properties that are chosen for deserialization if a method exists on the row being deserialized named `ResetXXX` where `XXX` is the name of the property, that method will be invoked deserialized prior to the member being assigned.

The `ResetXXX` method must return void.

If the `ResetXXX` method is an instance method, it cannot take any parameters.  If it is a static method, it _may_ take 1 parameter that is of a type assignable from the row type.

By default, fields will never have a `ResetXXX` method.

This behavior can be customized by overriding [`GetReset(TypeInfo, PropertyInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetReset_TypeInfo_PropertyInfo_) and/or [`GetReset(TypeInfo, FieldInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetReset_TypeInfo_FieldInfo_).

<a name="serializing-dynamic" />

# Serializing With `dynamic`

Controlling dynamic serialization is done with the [`GetCellsForDynamicRow(in WriteContext, dynamic)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetCellsForDynamicRow_Cesil_WriteContext__System_Object_) method.  Additional extension points are documented below, but all behavior can also be customized by overriding this method directly.

<a name="sd-kinds" />

## Kinds Of Dynamic Values

There are, broadly, two "kinds" of dynamic values: 

 1. Those types participating in the [Dynamic Language Runtime](https://docs.microsoft.com/en-us/dotnet/framework/reflection-and-codedom/dynamic-language-runtime-overview) (DLR)
 2. "Normal" .NET types, whose type is simply unknown at compile time

The kind of value will influence exact behavior, as documented below.  Generally speaking, using static serialization where possible will yield better performance and clearer code.

<a name="sd-members" />

## Enumerating Members

For DLR types (kind #1 above), [`DynamicMetaObject.GetDynamicMemberNames()`](https://docs.microsoft.com/en-us/dotnet/api/system.dynamic.dynamicmetaobject.getdynamicmembernames?view=net-5.0) will be used to enumerate members unless a type is "well known" in which case a faster, but logically equivalent, alternative will be used.

For all other types (kind #2 above), [`EnumerateMembersToSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_EnumerateMembersToSerialize_TypeInfo_) will be used to discover members.

<a name="sd-filtering" />

## Filtering Members

By default, all members are included _unless_ an error is encountered fetching a value or determining a formatter.

This behavior can be customized by overriding [`ShouldIncludeCell(string, in WriteContext, dynamic)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_ShouldIncludeCell_System_String_Cesil_WriteContext__System_Object_).

<a name="sd-formatting" />

## Formatting

The default `Formatter`, obtained via calling [`Formatter.GetDefault(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html#Cesil_Formatter_GetDefault_TypeInfo_) with the runtime type of the retrieved value.

This behavior can be customized by overriding [`GetFormatter(TypeInfo, string, in WriteContext, dynamic)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetFormatter_TypeInfo_System_String_Cesil_WriteContext__System_Object_).

<a name="sd-ordering-naming" />

## Ordering & Naming

Ordering and naming are implicit in the `IEnumerable<DynamicCellValue>` returned by [`GetCellsForDynamicRow(in WriteContext, dynamic)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetCellsForDynamicRow_Cesil_WriteContext__System_Object_).

In order to customize that behavior, override the that method directly.

<a name="deserializing-dynamic" />

# Deserializing With `dynamic`

When working with dynamic deserialization, no customization is done at "read time."  Instead, all customization happens at conversion time.

<a name="dd-rows" />

## Converting Rows

The `DefaultTypeDescriber` supports converting `dynamic` rows to:

 - [`ValueTuple`](https://docs.microsoft.com/en-us/dotnet/api/system.valuetuple?view=net-5.0)
   * Any arity is supported
 - [`Tuple`](https://docs.microsoft.com/en-us/dotnet/api/system.tuple?view=net-5.0)
   * Any arity is supported
 - [`IEnumerable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-5.0)
   * Assuming all cells can be converted to `T`
 - [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=net-5.0)
 - Any custom type with a constructor of the same arity as the row
   * Assumes the cells in the row are in the same order as the constructor parameters, and can be converted to the parameter types
 - Any custom type with a zero-parameter constructor
   * Assumes that all the cells in the row are in named columns
   * Any properties (public, non-public, static, or instance) that share a name with a column will be assigned the matching cell value
 - `record` types, assuming the row's cells can be converted to invoke it's default constructor
   * Other public properties on a `record` will also be set if possible, but are treated as optional

This behavior can be customized by overriding [`GetCellsForDynamicRow(WriteContext, dynamic, Span<DynamicCellValue>)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetCellsForDynamicRow_Cesil_WriteContext__System_Object_Span_Cesil_DynamicCellValue__).

<a name="dd-cells" />

## Converting Cells

When converting individual cells, `DefaultTypeDescriber` will use a [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) backed by:

 - a one parameter constructor for the target type, taking [`ReadOnlySpan<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.readonlyspan-1?view=net-5.0)
 - a two parameter constructor for the target type, taking [`ReadOnlySpan<char>`](https://docs.microsoft.com/en-us/dotnet/api/system.readonlyspan-1?view=net-5.0) and [`in ReadContext`](https://kevin-montrose.github.io/Cesil/api/Cesil.ReadContext.html)
 - the parser returned by [`Parser.GetDefaultParser(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html#Cesil_Parser_GetDefault_TypeInfo_)

This behavior can be customized by overriding [`GetDynamicCellParserFor(in ReadContext, IEnumerable<ColumnIdentifier>, TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_GetDynamicCellParserFor_Cesil_ReadContext__TypeInfo_).

<a name="single-column" />

# Special Handling Of Single Column Rows

For convenience, the `DefaultTypeDescriber` special cases reading and writing _rows_ of certain well known types to elide the need for a wrapper row type.

For example, if you have a CSV where each row has a single `int` column rather than doing something like:

```csharp
class IntWrapper
{
   public int Column { get; set; }
}

// ...

CesilUtils.Enumerate<IntWrapper>(/* some reader */);  // CesilUtils defaults to the DefaultTypeDescriber
```

you can instead do the following:

```csharp
CesilUtils.Enumerate<int>(/* some reader */);  // CesilUtils defaults to the DefaultTypeDescriber
```

Without a wrapper type column names become implicit - the `DefaultTypeDescriber` will assign a name based on the row type.  The name chosen will be is either the value of [`TypeInfo.Name`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.typeinfo?view=net-5.0), or that value prefixed with `"Nullable"` if the type is a [`Nullable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1?view=net-5.0).  For example, `string` becomes `"String"` and `int?` becomes `"NullableInt32"`.

A type is considered well known if it has a [[Default Parser|Default Parsers]] or [[Default Formatter|Default Formatters]].

This behavior is a property of the `DefaultTypeDescriber`, _not_ Cesil in general.  If you use a custom [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) you will have to implementing this behavior yourself.

<a name="caches" />

# Caches

Each [`DefaultTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html) instance maintains a numer of internal caches - these caches are used to speed up member enumeration and dynamic operations.

Under certain rare use cases, these caches may grow without bound.  For these cases, the [`ClearCache()`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html#Cesil_DefaultTypeDescriber_ClearCache) method is provided.

When more precise control of caching behavior is desired, it is recommended that clients switch to their own [`ITypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html) implementation.  A middle ground is also available - when subclassed the [`DefaultTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html) will disable most caching behavior, allowing a client to provide their own in its place.

<a name="extension" />

# Extension Guidance

When extending [`DefaultTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.DefaultTypeDescriber.html) remember that it can be accessed from many different threads simultaneously, including threads that are far removed from the act of deserialization in cases involving `dynamic`.

Generally, assume that:

 - all members must be thread safe
 - all returned values must be immutable
 - all returned values may live past the lifetime of any single [`IBoundConfiguration<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html), [`IReader<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html), [`IAsyncReader<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html), [`IWriter<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IWriter-1.html), or [`IAsyncWriter<T>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncWriter-1.html)