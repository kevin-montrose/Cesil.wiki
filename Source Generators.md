# Using Source Generators

 - [Introduction](#introduction)
 - [Serializers](#serializers)
   - [`SerializerMemberAttribute`](#serializermemberattribute)
 - [Deserializers](#deserializers)
   - [`DeserializerMemberAttribute`](#deserializermemberatribute)

<a name="introduction" />

# Introduction

Cesil supports generating serializers and deserializers at compile time using Source Generators.  This requires adding the [Cesil.SourceGenerator](https://www.nuget.org/packages/Cesil.SourceGenerator/) package, and adding annotations to (de)serialized types.  While using Source Generators does allow for runtime code generation to be avoided, reflection is still necessary to find the generated code.

To use a compile time generated (de)serializer, use the [`AheadOfTimeTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.AheadOfTimeTypeDescriber.html) on the [`Options`](https://kevin-montrose.github.io/Cesil/api/Cesil.Options.html) provided to [`Configuration`](https://kevin-montrose.github.io/Cesil/api/Cesil.Configuration.html).  A pre-allocated instance of [`AheadOfTimeTypeDescriber`](https://kevin-montrose.github.io/Cesil/api/Cesil.AheadOfTimeTypeDescriber.html) can be found on [`TypeDescribers`](https://kevin-montrose.github.io/Cesil/api/Cesil.TypeDescribers.html#Cesil_TypeDescribers_AheadOfTime).

<a name="serializers" />

# Serializers

To generate a serializer for a type, you must attach a [`GenerateSerializerAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.GenerateSerializerAttribute.html) to it.  The default behavior matches [`DefaultTypeDescriber`](https://github.com/kevin-montrose/Cesil/wiki/Default-Type-Describer) - that is that by default public properties with [default formatters](https://github.com/kevin-montrose/Cesil/wiki/Default-Formatters), and getters will be serialized.  You can suppress this behavior by placing [`IgnoreDataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.ignoredatamemberattribute?view=netcore-3.1) on these properties.

To include fields, methods, or non-public properties you must use place [`DataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=netcore-3.1) or [`SerializerMemberAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializerMemberAttribute.html) on the target member.

<a name="serializermemberattribute" />

## `SerializerMemberAttribute`

[`SerializerMemberAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializerMemberAttribute.html) allows for setting explicit names, orders, formatters, and should serializers.  Each of these options corresponds to an equivalent behavior of [`SerializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html), which control runtime behavior.

Unlike with direct use of [`SerializableMember`](https://kevin-montrose.github.io/Cesil/api/Cesil.SerializableMember.html), you cannot provide a delegate for any option.  You also cannot provide any members that are not accessible from within the current assembly - in practice this means only public members, internal members in the current assembly, and internal members in assembly with an appropriate [`InternalsVisibleToAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.internalsvisibletoattribute?view=netcore-3.1) can be used.

When specify a related member (such as as a formatter), you must specify both a type and member name.  For example, to specify a custom formatter you would write `[SerializerMemberAttribute(FormatterType = typeof(MyType), FormatterMethodName = nameof(MyType.MyFormatter))]`.

Any accesible member of a type that could be used for a [`Formatter`](https://kevin-montrose.github.io/Cesil/api/Cesil.Formatter.html) or [`ShouldSerialize`](https://kevin-montrose.github.io/Cesil/api/Cesil.ShouldSerialize.html) at runtime may be used at compile time, the same parameter lists and return types are permitted.

<a name="deserializers" />

# Deserializers

To generate a deserializer for a type, you must attach a [`GenerateDeserializerAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.GenerateDeserializerAttribute.html) to it.  The default behavior matches [`DefaultTypeDescriber`](https://github.com/kevin-montrose/Cesil/wiki/Default-Type-Describer) - that is that by default public properties with [default parsers](https://github.com/kevin-montrose/Cesil/wiki/Default-Parsers), and setters will be serialized.  You can suppress this behavior by placing [`IgnoreDataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.ignoredatamemberattribute?view=netcore-3.1) on these properties.

To include fields, methods, or non-public properties you must use place [`DataMemberAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.datamemberattribute?view=netcore-3.1) or [`DeserializerMemberAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializerMemberAttribute.html) on the target member.

Obtaining instances of a deserialized type my be customized by specifying a method on [`GenerateDeserializerAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.GenerateDeserializerAttribute.html) with the `InstanceProviderType` and `InstanceProviderMethodName` properties set.  The method must conform to same style expected by [`InstanceProviders`](https://kevin-montrose.github.io/Cesil/api/Cesil.InstanceProvider.html) in terms of parameter and return types, and must be accessible from the current assembly.  To use a constructor (besides the parameterless constructor) to obtain types, you can attach the [`DeserializerInstanceProviderAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializerInstanceProviderAttribute.html) to it.  If you use a constructor with parameters as an instance provider, every parameter to it must be annotated with a [`DeserializerMemberAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializerMemberAttribute.html).

<a name="deserializermemberatribute" />

## `DeserializerMemberAttribute`

[`DeserializerMemberAttribute`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializerMemberAttribute.html) allows for setting explicit names, orders, parsers, and resets.  Each of these options corresponds to an equivalent behavior of [`DeserializableMembers`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html), which control runtime behavior.

Unlike with direct use of [`DeserializableMember`](https://kevin-montrose.github.io/Cesil/api/Cesil.DeserializableMember.html), you cannot provide a delegate for any option.  You also cannot provide any members that are not accessible from within the current assembly - in practice this means only public members, internal members in the current assembly, and internal members in assembly with an appropriate [`InternalsVisibleToAttribute`](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.internalsvisibletoattribute?view=netcore-3.1) can be used.

When specify a related member (such as as a parser), you must specify both a type and member name.  For example, to specify a custom parser you would write `[DeserializerMemberAttribute(ParserType = typeof(MyType), ParserMethodName = nameof(MyType.MyFormatter))]`.

Any accesible member of a type that could be used for a [`Parser`](https://kevin-montrose.github.io/Cesil/api/Cesil.Parser.html) or [`Reset`](https://kevin-montrose.github.io/Cesil/api/Cesil.Reset.html) at runtime may be used at compile time, the same parameter lists and return types are permitted.