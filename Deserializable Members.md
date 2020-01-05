# Deserializable Members

 - [Introduction](#introduction)
 - [Conceptual Overview](#concept)
 - [Creating `DeserializableMembers`](#creating)

<a name="introduction" />

# Introduction

When reading data, Cesil takes a number of conceptual steps both per-stream and per-row.  The configurable pieces of this process are wrapped in the [`DeserializableMember`](TODO) class.

<a name="concept" />

# Conceptual Overview

When an [`IBoundConfiguration<TRow>`](TODO) is created for a static type, Cesil will using the provided [[Options|Options]] to:

 1. Discover [`DeserializableMembers`](TODO) for `TRow` using [`ITypeDescriber.EnumerateMembersToDeserialize(TypeInfo)`](TODO)
 2. Discover [`SerializableMembers`](TODO) for `TRow` using [`ITypeDescriber.EnumerateMembersToSerialize(TypeInfo)`](TODO)
 3. Discover the [[InstanceProvider|Instance Providers]] for `TRow` using [`ITypeDescriber.GetInstanceProvider(TypeInfo)`](TODO)

When Cesil begins reading a data stream, it takes the following steps:

 1. Determine the row ending for the data, if not specified
 	- This may read some data
 2. Determine if a header row is present, if not specified
    - This may read some data
    - If headers are present, columns discovered earlier may be re-ordered to match what's in the stream

Then, for each row it reads, Cesil will:

 1. Acquire an instance of `TRow`
    - If using one of the `XXXWithReuseXXX(...)` methods on [`IReader<TRow>`](TODO) or [`IAsyncReader<TRow>`](TODO) this instance may be provided via the `ref` parameter, otherwise the discovered [[InstanceProvider|Instance Providers]] will be used
 2. Then, for each cell Cesil will
    1. Find the appropriate member to set, based on order
    2. Call the configured [[Parser|Parsers]] with the character data in the cell
    3. Call the configured [[Reset|Resets]], if present
    4. Call the configured [[Setter|Setters]]
 3. Yield the row as appropriate for the called method on [`IReader<TRow>`](TODO) or [`IAsyncReader<TRow>`](TODO)

<a name="creating" />

# Creating [`DeserializableMembers`](TODO)

[`DeserializableMembers`](TODO) exposes many static methods, most of them for convenience.

These families of methods are:

 - `ForField(...)`
   * Automatically discovers unspecified parameters by looking at the given [`FieldInfo`](TODO)
 - `ForProperty(...)`
   * Automatically discovers unspecified parameters by looking at the given [`PropertyInfo`](TODO)

For each of these convenience methods, all parameters must be non-null.

The base method that backs all of these convience methods is [`DeserializableMember.Create(TypeInfo, string, Setter, Parser, MemberRequired, Reset?)`](TODO).