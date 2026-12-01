---
title: LionWeb Version and Builtins
sidebar_position: 41.5
---

# LionWeb Version and Builtins

Two concepts show up in almost every part of the LionWeb JVM API: the **LionWeb version** and the **LionCore builtins**. This page explains what they are, where you pass them, and what happens when you mix versions.

## The LionWeb version

The LionWeb specification is released in versions. LionWeb JVM supports two of them, represented by the enum `io.lionweb.LionWebVersion`:

| Enum value | Version string | Notes |
|------------|----------------|-------|
| `LionWebVersion.v2023_1` | `"2023.1"` | First release of the specification |
| `LionWebVersion.v2024_1` | `"2024.1"` | Adds structured data types (`StructuredDataType`, `Field`) and removes the `JSON` builtin |

`LionWebVersion.currentVersion` is `v2024_1`. It is the version used by every API that does not take a version explicitly.

The version identifies the specification, and also the matching versions of the two core languages: LionCore M3 (the meta-metamodel) and LionCore builtins. They are always kept aligned: a 2023.1 language uses the 2023.1 M3 and the 2023.1 builtins.

The version string is what appears in the `serializationFormatVersion` field of a serialization chunk. You can convert between the two:

```java
import io.lionweb.LionWebVersion;

LionWebVersion version = LionWebVersion.fromValue("2023.1"); // LionWebVersion.v2023_1
String versionString = LionWebVersion.v2024_1.getVersionString(); // "2024.1"
// fromValue throws IllegalArgumentException for unsupported strings, e.g. "2025.1"
```

### Where the version is passed (or defaulted)

Most APIs come in two flavours: one taking a `LionWebVersion`, and one without it that uses `LionWebVersion.currentVersion`. If you work only with 2024.1 you can usually rely on the defaults. If you work with 2023.1 you must pass the version everywhere.

**Languages and their elements.** Every language element (`Language`, `Concept`, `Interface`, `Annotation`, `Property`, `Containment`, `Reference`, `PrimitiveType`, `Enumeration`, ...) is bound to a version, which you can read with `getLionWebVersion()`. The version is fixed when the element is created:

```java
import io.lionweb.LionWebVersion;
import io.lionweb.language.*;

LionWebVersion v = LionWebVersion.v2023_1;

// Explicit version
Language language = new Language(v, "Library").setID("library").setKey("library").setVersion("1");
Concept book = new Concept(v, "Book").setID("book").setKey("book");
language.addElement(book);
Property title = Property.createRequired(v, "title", LionCoreBuiltins.getString(v))
    .setID("book-title").setKey("book-title");
book.addFeature(title);

// Inherited version: these constructors take the version from the language or classifier passed in
Concept author = new Concept(language, "Author", "author", "author"); // 2023.1, like `language`
Property name = new Property("name", author, "author-name");         // 2023.1, like `author`
```

Constructors without a version and without a container, such as `new Language()`, `new Language("Library")`, `new Concept("Book")`, or `Property.createOptional("title", type)`, use `LionWebVersion.currentVersion`.

**LionCore M3 and builtins.** `LionCore.getInstance(version)` (package `io.lionweb.lioncore`) and `LionCoreBuiltins.getInstance(version)` return the singleton language for that version. Their accessors have the same pattern, for example `LionCore.getConcept(version)` or `LionCoreBuiltins.getString(version)`. The overloads without arguments return the elements for the current version. Some accessors exist only for one version: `LionCore.getStructuredDataType(LionWebVersion.v2023_1)` and `LionCore.getField(LionWebVersion.v2023_1)` throw an `IllegalArgumentException`, as structured data types were introduced in 2024.1.

**Serialization.** Each serialization instance works with a single version:

```java
import io.lionweb.serialization.*;

JsonSerialization json = SerializationProvider.getStandardJsonSerialization(LionWebVersion.v2023_1);
ProtoBufSerialization proto = SerializationProvider.getStandardProtoBufSerialization(LionWebVersion.v2023_1);
```

The same applies to `getEfficientJsonSerialization(version)`, `getEfficientProtoBufSerialization(version)`, `getBasicJsonSerialization(version)` and `getBasicProtoBufSerialization(version)`. The overloads without a version use the current version. See [Serialization](/Guides-JVM/Guides-Java/serialization) for details.

**Clients and repositories.** The bulk client is configured with a version, which defaults to the current one. The client uses it to create its `JsonSerialization`:

```java
import io.lionweb.client.LionWebBulkClient;

LionWebBulkClient client = new LionWebBulkClient.Builder()
    .withVersion(LionWebVersion.v2023_1)
    .withHostname("localhost")
    .withPort(3005)
    .withRepository("myRepo")
    .build();
```

Repositories are created with a `RepositoryConfiguration`, which also states the version the repository conforms to, e.g. `new RepositoryConfiguration("myRepo", LionWebVersion.v2024_1, HistorySupport.DISABLED)`. See [Working with the LionWeb Server](/Guides-JVM/Guides-Java/working-with-repository).

**Gradle plugin.** The [code generation plugin](/Guides-JVM/Guides-Java/code-generation) has no version setting. It reads the `serializationFormatVersion` of each language file, groups the files by version, and processes each group separately, with a serialization for that version. Generated language classes are created with the version of the language they were generated from. You can therefore keep 2023.1 and 2024.1 languages in the same project, but a language can only depend on languages of its own version.

### Mixing versions

Elements of different versions are not meant to be combined. The library does not stop you from building such a model, but it detects the problem in these places:

- **Language validation.** `LanguageValidator` reports an `Inconsistent LionWeb Versions used` error when the elements of a language (concepts, features, ...) do not all have the same version.
- **Builtins of the wrong version.** Using, for example, `LionCoreBuiltins.getString()` (2024.1) as the type of a property in a 2023.1 language makes the language depend on the 2024.1 builtins, which are not among the implicit dependencies of a 2023.1 language. The validator reports `Language LionCore-builtins version 2024.1 is not listed among dependencies`. Always pass the version of your language to the builtins accessors.
- **Deserialization.** A serialization only accepts chunks of its own version. Reading a 2023.1 chunk with a 2024.1 serialization fails with `IllegalArgumentException: Only serializationFormatVersion supported by this instance of Serialization is '2024.1' but we found '2023.1'`.

```java
import io.lionweb.validation.LanguageValidator;
import io.lionweb.validation.ValidationResult;

Language lang = new Language(LionWebVersion.v2023_1, "Lang").setID("lang").setKey("lang").setVersion("1");
Concept c = new Concept(lang, "C", "c", "c");
// Wrong: getString() returns the 2024.1 String
c.addFeature(Property.createRequired(LionWebVersion.v2023_1, "name", LionCoreBuiltins.getString())
    .setID("c-name").setKey("c-name"));

ValidationResult result = new LanguageValidator().validate(lang);
// result.isSuccessful() is false:
// "Language LionCore-builtins version 2024.1 is not listed among dependencies"
```

If you need to read data and you do not know its version in advance, read the chunk with the low level API first and choose the serialization from its `serializationFormatVersion`:

```java
import io.lionweb.serialization.data.SerializationChunk;

SerializationChunk chunk = new LowLevelJsonSerialization().deserializeSerializationBlock(jsonString);
LionWebVersion version = LionWebVersion.fromValue(chunk.getSerializationFormatVersion());
JsonSerialization serialization = SerializationProvider.getStandardJsonSerialization(version);
List<Node> nodes = serialization.deserializeToNodes(jsonString);
```

## LionCore builtins

LionCore builtins is a small language, defined by the specification, with the data types and classifiers every language may need. In LionWeb JVM it is the class `io.lionweb.language.LionCoreBuiltins`, which extends `Language` and has one singleton instance per version.

It contains:

| Element | Kind | 2023.1 | 2024.1 | Accessor |
|---------|------|:------:|:------:|----------|
| `String` | `PrimitiveType` | yes | yes | `LionCoreBuiltins.getString(version)` |
| `Boolean` | `PrimitiveType` | yes | yes | `LionCoreBuiltins.getBoolean(version)` |
| `Integer` | `PrimitiveType` | yes | yes | `LionCoreBuiltins.getInteger(version)` |
| `JSON` | `PrimitiveType` | yes | no | `LionCoreBuiltins.getJSON(version)` |
| `Node` | abstract `Concept` | yes | yes | `LionCoreBuiltins.getNode(version)` |
| `INamed` | `Interface`, with a required `name` property of type `String` | yes | yes | `LionCoreBuiltins.getINamed(version)` |

Each accessor also has an overload without arguments that returns the element for the current version, except `getJSON`, which needs a version: `getJSON(LionWebVersion.v2024_1)` throws an `IllegalArgumentException`, as `JSON` exists only in 2023.1.

The keys are the same in both versions (for example `LionCore-builtins-String`), while the IDs differ: 2023.1 elements have IDs such as `LionCore-builtins-String`, 2024.1 elements have a version suffix, such as `LionCore-builtins-String-2024-1`. The language itself has the key `LionCore-builtins`, ID `LionCore-builtins` (2023.1) or `LionCore-builtins-2024-1` (2024.1), and the version string as its version.

A typical use is giving a property a builtin type and letting a concept implement `INamed`:

```java
LionWebVersion v = LionWebVersion.v2024_1;

Language language = new Language(v, "Library").setID("library").setKey("library").setVersion("1");
Concept book = new Concept(language, "Book", "book", "book");
book.addImplementedInterface(LionCoreBuiltins.getINamed(v)); // Book gets a "name" property
book.addFeature(Property.createOptional(v, "pages", LionCoreBuiltins.getInteger(v))
    .setID("book-pages").setKey("book-pages"));
book.addFeature(Property.createOptional(v, "available", LionCoreBuiltins.getBoolean(v))
    .setID("book-available").setKey("book-available"));
```

### Implicit dependencies

Every language implicitly depends on LionCore M3 and LionCore builtins of its version. You do not need to add them with `addDependency`, and you do not need to provide them together with the languages that use them, as they are always available. `io.lionweb.lioncore.ImplicitDependencies` lists them:

```java
import io.lionweb.lioncore.ImplicitDependencies;

Set<Language> implicit = ImplicitDependencies.implicitDependencies(LionWebVersion.v2024_1);
// { LionCore.getInstance(v2024_1), LionCoreBuiltins.getInstance(v2024_1) }

ImplicitDependencies.isImplicitDependency(LionWebVersion.v2024_1, LionCoreBuiltins.getInstance(LionWebVersion.v2024_1)); // true
ImplicitDependencies.isImplicitDependency(LionWebVersion.v2023_1, "LionCore-builtins"); // true, by ID
```

This is what `LanguageValidator` uses when it checks that every language used is listed among the dependencies, and what the Gradle plugin uses when it sorts languages by their dependencies.

### Serialization of builtin values

Property values are serialized as strings. The standard serializations (`SerializationProvider.getStandardJsonSerialization(version)` and the other `getStandard...`/`getEfficient...` methods) register LionCore M3 and builtins for their version, including the serializers and deserializers for the builtin primitive types. This is done by `DataTypesValuesSerialization.registerLionBuiltinsPrimitiveSerializersAndDeserializers(version)`:

| Type | Java value | Serialized as |
|------|------------|---------------|
| `String` | `String` | the string itself |
| `Boolean` | `Boolean` | `"true"` or `"false"`; any other string is rejected when deserializing |
| `Integer` | `Integer` | decimal string, e.g. `"42"` or `"-7"`; values outside the 32-bit range are rejected when deserializing |
| `JSON` (2023.1 only) | Gson `JsonElement` | the JSON text |

An unset value (`null`) is serialized as `null`, and deserialized back as `null`.

The `basic` serializations (`getBasicJsonSerialization`, `getBasicProtoBufSerialization`) register nothing. If you use them, register the builtins yourself, e.g. with `SerializationProvider.standardInitialization(serialization)`.

LionWeb JVM represents `Integer` as a Java `int`, while the specification allows arbitrary length. See [SPEC_DEVIATIONS.md](https://github.com/LionWeb-io/lionweb-jvm/blob/main/SPEC_DEVIATIONS.md) for this and the other deviations from the specification.

Primitive types defined in your own languages are not covered by this. You register their serializers and deserializers on the serialization, by primitive type or by its ID:

```java
PrimitiveType date = myLanguage.requirePrimitiveTypeByName("Date");
serialization.getPrimitiveValuesSerialization()
    .registerSerializer(date, (DataTypesValuesSerialization.DataTypeSerializer<LocalDate>) LocalDate::toString)
    .registerDeserializer(date, s -> s == null ? null : LocalDate.parse(s));
```

In 2024.1 serializations, references to elements of LionCore M3 and builtins (for example the `type` of a property pointing to `String`) are written without the target ID, keeping only the `resolveInfo` (when one is present), as recommended by the specification. In 2023.1 the target ID is kept, unless you call `makeBuiltinsReferenceDangling()` on the serialization.

## Further reading

- [Authoring Languages](/Guides-JVM/Guides-Java/authoring-languages)
- [Serialization](/Guides-JVM/Guides-Java/serialization)
- [Validation](/Guides-JVM/Guides-Java/validating)
- Specification: [Meta-metamodel and builtins](https://lionweb.io/specification/metametamodel/metametamodel.html), [primitive types (2024.1)](https://lionweb.io/specification/2024.1/metametamodel/metametamodel.html#_primitive_types), [Serialization format](https://lionweb.io/specification/serialization/serialization.html)
