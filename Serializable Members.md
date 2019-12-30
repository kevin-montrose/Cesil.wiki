# Serializable Members

 - [Introduction](#introduction)
 - [Conceptual Overview](#concept)
 - [Creating `DeserializableMembers`](#creating)

<a name="introduction" />

# Introduction

When writing data, Cesil takes a number of conceptual steps both per-stream and per-row.  The configurable pieces of this process are wrapped in the [`SerializableMember`](TODO) class.

<a name="concept" />

# Conceptual Overview

When an [`IBoundConfiguration<TRow>`](TODO) is created for a static type, Cesil will using the provided [[Options|Options]] to:

 1. Discover [`DeserializableMembers`](TODO) for `TRow` using [`ITypeDescriber.EnumerateMembersToDeserialize(TypeInfo)`](TODO)
 2. Discover [`SerializableMembers`](TODO) for `TRow` using [`ITypeDescriber.EnumerateMembersToSerialize(TypeInfo)`](TODO)
 3. Discover the [[InstanceProvider|Instance Providers]] for `TRow` using [`ITypeDescriber.GetInstanceProvider(TypeInfo)`](TODO)

When Cesil begins writing a data stream, it takes the following steps:

 1. Determine if headers need to be written, and write them if so

Then, for each row it writes, Cesil will:

 1. For each member in on the row, Cesil will
    a. Call the configured [[ShouldSerialize|Should Serializes], if one is configured, and skip the remaining steps for this cell if it returns `false`
    b. Call the configured [[Getter|Getters]] to get the value of the member
    c. If the configured `EmitDefaultValue` == `EmitDefaultValue.No` and the value is default, Cesil will skip the remaining steps for this cell
       - For value types, the default value is an instance will all 0 fields
       - For reference types, the default value is `null`
       - If the cell type implements [`IEquatable<T>`](TODO), [`Equals(T)`](TODO) is used to determine equality
    d. Call the configured [[Formatter|Formatters]] to write the cell value to the stream

<a name="creating" />

# Creating [`SerializableMembers`](TODO)

[`SerializableMembers`](TODO) exposes many static methods, most of them for convenience.

These families of methods are:

 - `ForField(...)`
   * Automatically discovers unspecified parameters by looking at the given [`FieldInfo`](TODO)
 - `ForProperty(...)`
   * Automatically discovers unspecified parameters by looking at the given [`PropertyInfo`](TODO)

For each of these convenience methods, all parameters must be non-null.

The base method that backs all of these convience methods is [`SerializableMember.Create(TypeInfo, string, Getter, Formatter, ShouldSerialize?, EmitDefaultValue)`](TODO).