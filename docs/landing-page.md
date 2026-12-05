{%
  laika.firstHeaderAsTitle = false
  laika.template = "/helium/templates/landing.template.html"
%}

[![Typelevel Organization Project](https://img.shields.io/badge/typelevel-organization%20project-ff6169)](https://typelevel.org)
[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/http4s/http4s-schema-registry/ci.yml?branch=main)](https://github.com/http4s/http4s-schema-registry/actions)
[![Discord](https://img.shields.io/discord/632277896739946517?color=5865f2)](https://discord.gg/md6eEqBfNE)
[![Version](https://img.shields.io/maven-central/v/org.http4s/http4s-schema-registry_3?label=version&color=orange)](https://index.scala-lang.org/http4s/http4s-schema-registry)

Http4s client for [Confluent Schema Registry REST API](https://docs.confluent.io/platform/current/schema-registry/develop/api.html) schema registries.

Project is under active development. Feedback and contributions welcome.

### Getting Started

To get started with [sbt](https://scala-sbt.org), add the following line to your `build.sbt` file.

```scala
libraryDependencies += "@ORGANIZATION@" %% "@CORE_MODULE_NAME@" % "@VERSION@"
```

Published for Scala @SCALA_PUBLISH_VERSIONS@, [Scala.js](https://www.scala-js.org) @SCALA_JS_MAJOR_MINOR_VERSION@ and [Scala Native](https://scala-native.org) @SCALA_NATIVE_MAJOR_MINOR_VERSION@.

For changes between versions, please refer to the [release notes](https://github.com/http4s/http4s-schema-registry/releases).
