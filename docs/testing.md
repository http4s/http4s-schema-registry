# Testing

For testing purposes, `TestSchemaRegistry` provides an in-memory schema registry. Use `client` to get a builder for a client of the registry, and `registered` to get the registered schemas.

```scala mdoc:silent
import cats.effect.IO
import org.http4s.schemaregistry.SchemaRegistryClient
import org.http4s.schemaregistry.TestSchemaRegistry

val testClient: IO[SchemaRegistryClient[IO]] =
  for {
    registry <- TestSchemaRegistry[IO]
    client <- registry.client.build
  } yield client
```

The REST API of the registry is also available as an `HttpApp` using `httpApp`, for example to serve the registry with an http4s server.

## Compatibility

All schemas are compatible by default, but you can use `TestSchemaRegistry.withCompatibility` to decide which schemas are compatible. For example, the following registry only accepts the first schema registered for each subject.

```scala mdoc:silent
import org.http4s.schemaregistry.Compatibility

val firstSchemaOnly: IO[TestSchemaRegistry[IO]] =
  TestSchemaRegistry.withCompatibility[IO] { (_, _, versions) =>
    if (versions.isEmpty) Compatibility.Compatible
    else Compatibility.Incompatible(List("Subject already has a schema"))
  }
```
