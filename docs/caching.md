# Caching

By default, the client caches schemas indefinitely where possible. Schemas are cached by id and GUID, versions of subjects, and from the results of registering and looking up schemas. Errors are not cached.

Use `SchemaRegistryClientBuilder#withCaching(false)` to disable caching entirely.

```scala mdoc:silent
import cats.effect.IO
import org.http4s.client.Client
import org.http4s.schemaregistry.SchemaRegistryClient
import org.http4s.schemaregistry.SchemaRegistryClientBuilder
import org.http4s.syntax.literals.*

def uncachedClient(client: Client[IO]): IO[SchemaRegistryClient[IO]] =
  SchemaRegistryClientBuilder
    .default(client, uri"http://localhost:8081")
    .withCaching(false)
    .build
```

## Latest Versions

The cache for the latest version of subjects is invalidated when registering a new schema for the subject using the client. The cache expiry for latest versions can also be changed using `withLatestCacheExpiry`.

```scala mdoc:silent
import scala.concurrent.duration.*

def expiringClient(client: Client[IO]): IO[SchemaRegistryClient[IO]] =
  SchemaRegistryClientBuilder
    .default(client, uri"http://localhost:8081")
    .withLatestCacheExpiry(5.minutes)
    .build
```

Latest versions are not cached for durations which are zero, negative, or undefined.
