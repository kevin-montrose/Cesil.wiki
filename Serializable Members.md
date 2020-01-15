# Serializable Members

 - [Introduction](#introduction)
 - [Conceptual Overview](#concept)
 - [Creating `SerializableMembers`](#creating)

<a name="introduction" />

# Introduction

When writing data, Cesil takes a number of conceptual steps both per-stream and per-row.  The configurable pieces of this process are wrapped in the [`SerializableMember`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html) class.

<a name="concept" />

# Conceptual Overview

When an [`IBoundConfiguration<TRow>`](https://kevin-montrose.github.io/Cesil/api/Cesil.IBoundConfiguration-1.html) is created for a static type, Cesil will using the provided [[Options|Options]] to:

 1. Discover [`DeserializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html) for `TRow` using [`ITypeDescriber.EnumerateMembersToDeserialize(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html#Cesil_ITypeDescriber_EnumerateMembersToDeserialize_TypeInfo_)
 2. Discover [`SerializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html) for `TRow` using [`ITypeDescriber.EnumerateMembersToSerialize(TypeInfo)`](https://kevin-montrose.github.io/Cesil/api/Cesil.ITypeDescriber.html#Cesil_ITypeDescriber_EnumerateMembersToSerialize_TypeInfo_)
 3. Discover the [[InstanceProvider|Instance Providers]] for `TRow` using [`ITypeDescriber.GetInstanceProvider(TypeInfo)`](Cesil_ITypeDescriber_GetInstanceProvider_TypeInfo_)

When Cesil begins writing a data stream, it takes the following steps:

 1. Determine if headers need to be written, and write them if so

Then, for each row it writes, Cesil will:

 1. For each member in on the row, Cesil will
    1. Call the configured [[ShouldSerialize|Should Serializes]], if one is configured, and skip the remaining steps for this cell if it returns `false`
    2. Call the configured [[Getter|Getters]] to get the value of the member
    3. If the configured `EmitDefaultValue` == `EmitDefaultValue.No` and the value is default, Cesil will skip the remaining steps for this cell
       - For value types, the default value is an instance will all 0 fields
       - For reference types, the default value is `null`
       - If the cell type implements [`IEquatable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1?view=netcore-3.0), [`Equals(T)`](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1.equals?view=netcore-3.0#System_IEquatable_1_Equals__0_) is used to determine equality
    4. Call the configured [[Formatter|Formatters]] to write the cell value to the stream

<a name="creating" />

# Creating [`SerializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html)

[`SerializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html) exposes many static methods, most of them for convenience.

These families of methods are:

 - `ForField(...)`
   * Automatically discovers unspecified parameters by looking at the given [`FieldInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=netcore-3.0)
 - `ForProperty(...)`
   * Automatically discovers unspecified parameters by looking at the given [`PropertyInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo?view=netcore-3.0)

For each of these convenience methods, all parameters must be non-null.

The base method that backs all of these convience methods is [`SerializableMember.Create(TypeInfo, string, Getter, Formatter, ShouldSerialize?, EmitDefaultValue)`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html#Cesil_SerializableMember_Create_TypeInfo_System_String_Cesil_Getter_Cesil_Formatter_Cesil_ShouldSerialize_Cesil_EmitDefaultValue_).