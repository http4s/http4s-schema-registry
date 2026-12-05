# Quick Example

Following is an example showing how to create a `SchemaRegistryClient` with `SchemaRegistryClientBuilder` using an http4s `Client`, register a schema for a subject, and retrieve the schema that was registered, using the id returned from the registration.

```scala mdoc:silent
import cats.effect.IO
import cats.effect.IOApp
import org.http4s.ember.client.EmberClientBuilder
import org.http4s.schemaregistry.Auth
import org.http4s.schemaregistry.Schema
import org.http4s.schemaregistry.SchemaRegistryClientBuilder
import org.http4s.schemaregistry.SubjectName
import org.http4s.syntax.all.*

object Main extends IOApp.Simple {
  override def run: IO[Unit] =
    EmberClientBuilder.default[IO].build.use { client =>
      for {
        schemaRegistryClient <- SchemaRegistryClientBuilder
          .default(client, uri"http://localhost:8081")
          .withAuth(Auth.Basic("username", "password"))
          .build
        subject = SubjectName("topic-value")
        schema = Schema("\"string\"")
        id <- schemaRegistryClient.registerSchema(subject, schema)
        schema <- schemaRegistryClient.getSchema(id)
        _ <- IO.println(schema)
      } yield ()
    }
}
```
