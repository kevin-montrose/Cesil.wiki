# Deserializable Members

 - [Introduction](#introduction)
 - [Conceptual Overview](#concept)
 - [Creating `DeserializableMembers`](#creating)

<a name="introduction" />

# Introduction

When reading data, Cesil takes a number of conceptual steps both per-stream and per-row.  The configurable pieces of this process are wrapped in the [`DeserializableMember`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html) class.

<a name="concept" />

# Conceptual Overview

When an [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) is created for a static type, Cesil will using the provided [[Options|Options]] to:

 1. Discover [`DeserializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html) for `TRow` using [`ITypeDescriber.EnumerateMembersToDeserialize(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html#Cesil_ITypeDescriber_EnumerateMembersToDeserialize_TypeInfo_)
 2. Discover [`SerializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html) for `TRow` using [`ITypeDescriber.EnumerateMembersToSerialize(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html#Cesil_ITypeDescriber_EnumerateMembersToSerialize_TypeInfo_)
 3. Discover the [[InstanceProvider|Instance Providers]] for `TRow` using [`ITypeDescriber.GetInstanceProvider(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html#Cesil_ITypeDescriber_GetInstanceProvider_TypeInfo_)

When Cesil begins reading a data stream, it takes the following steps:

 1. Determine the row ending for the data, if not specified
 	- This may read some data
 2. Determine if a header row is present, if not specified
    - This may read some data
    - If headers are present, columns discovered earlier may be re-ordered to match what's in the stream

Then, for each row it reads, Cesil will:

 1. Acquire an instance of `TRow`
    - If using one of the `XXXWithReuseXXX(...)` methods on [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) or [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html) this instance may be provided via the `ref` parameter, otherwise the discovered [[InstanceProvider|Instance Providers]] will be used
 2. Then, for each cell Cesil will
    1. Find the appropriate member to set, based on order
    2. Call the configured [[Parser|Parsers]] with the character data in the cell
    3. Call the configured [[Reset|Resets]], if present
    4. Call the configured [[Setter|Setters]]
 3. Yield the row as appropriate for the called method on [`IReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IReader-1.html) or [`IAsyncReader<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IAsyncReader-1.html)

<a name="creating" />

# Creating [`DeserializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html)

[`DeserializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html) exposes many static methods, most of them for convenience.

These families of methods are:

 - `ForField(...)`
   * Automatically discovers unspecified parameters by looking at the given [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0)
 - `ForProperty(...)`
   * Automatically discovers unspecified parameters by looking at the given [`PropertyInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo?view=netcore-3.0)

For each of these convenience methods, all parameters must be non-null.

The base method that backs all of these convience methods is [`DeserializableMember.Create(TypeInfo, string, Setter, Parser, MemberRequired, Reset?)`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html#Cesil_DeserializableMember_Create_TypeInfo_System_String_Cesil_Setter_Cesil_Parser_Cesil_MemberRequired_Cesil_Reset_).