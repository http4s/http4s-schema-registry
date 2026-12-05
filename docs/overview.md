# Overview

Http4s Schema Registry is a client for schema registries implementing the [Confluent Schema Registry REST API](https://docs.confluent.io/platform/current/schema-registry/develop/api.html), like [Confluent Schema Registry](https://github.com/confluentinc/schema-registry) and [Karapace](https://github.com/Aiven-Open/karapace). It's built on [http4s](https://http4s.org) and works on the JVM, Scala.js, and Scala Native. In particular, the following features are supported.

- Registering and looking up schemas for subjects, and getting schemas by id or GUID.
- Getting exact or latest versions of subjects, and checking compatibility of schemas.
- [Caching](caching.md) schemas and subject versions, with configurable expiry for latest versions.
- Basic and bearer token authentication for requests to the schema registry.
- An in-memory schema registry for [testing](testing.md) purposes.

Documentation is kept up-to-date, currently documenting v@VERSION@ on Scala @SCALA_DOCS_VERSION@.

## Getting Started

To get started with [sbt](https://scala-sbt.org), add the following line to your `build.sbt` file.

```scala
libraryDependencies += "@ORGANIZATION@" %% "@CORE_MODULE_NAME@" % "@VERSION@"
```

Published for Scala @SCALA_PUBLISH_VERSIONS@, [Scala.js](https://www.scala-js.org) @SCALA_JS_MAJOR_MINOR_VERSION@ and [Scala Native](https://scala-native.org) @SCALA_NATIVE_MAJOR_MINOR_VERSION@.

For changes between versions, please refer to the [release notes](https://github.com/http4s/http4s-schema-registry/releases).

If you are using Scala.js or Scala Native, make sure to replace `%%` with `%%%` above.

### Signatures

Stable release artifacts are signed with the [`EB05 09F5 F3DD 9ACF`](https://keys.openpgp.org/search?q=3B8F61CCB8C68B92CBC1A208EB0509F5F3DD9ACF) key.

### Compatibility

Backwards binary-compatibility for the library is guaranteed between minor and patch versions.

Version `@MAJOR_VERSION@.a.b` is backwards binary-compatible with `@MAJOR_VERSION@.c.d` for any `a.b > c.d`.

Note binary-compatibility is not guaranteed between milestone releases.

### Snapshot Releases

To use the latest snapshot release, add the following lines to your `build.sbt` file.

```scala
resolvers += Resolver.sonatypeCentralSnapshots

libraryDependencies += "@ORGANIZATION@" %% "@CORE_MODULE_NAME@" % "@SNAPSHOT_VERSION@"
```

## Dependencies

Refer to the table below for dependencies and version support across modules.

| Module               | Dependencies                                                                                                                                                                                        | Scala                             |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `@CORE_MODULE_NAME@` | [cats-effect @CATS_EFFECT_VERSION@](https://github.com/typelevel/cats-effect), [circe @CIRCE_VERSION@](https://github.com/circe/circe), [http4s @HTTP4S_VERSION@](https://github.com/http4s/http4s) | Scala @CORE_CROSS_SCALA_VERSIONS@ |

## Participation

Everyone is expected to follow the [Typelevel Code of Conduct](https://typelevel.org/code-of-conduct/) as described [here](https://github.com/http4s/.github/blob/main/CODE_OF_CONDUCT.md).

## License

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0.html). Refer to the [license file](https://github.com/http4s/http4s-schema-registry/blob/main/license.txt).
