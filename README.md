# Eppo Server-Side SDK for Java

[![Test and lint SDK](https://github.com/Eppo-exp/java-server-sdk/actions/workflows/lint-test-sdk.yml/badge.svg)](https://github.com/Eppo-exp/java-server-sdk/actions/workflows/lint-test-sdk.yml)  
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/cloud.eppo/eppo-server-sdk/badge.svg)](https://maven-badges.herokuapp.com/maven-central/cloud.eppo/eppo-server-sdk)

## Usage

### build.gradle:

```groovy
dependencies {
  implementation 'cloud.eppo:eppo-server-sdk:6.0.0'
}
```

Refer to our [SDK documentation](https://docs.geteppo.com/sdks/server-sdks/java/) for how to install and use the SDK.

## Upgrading from 5.x to 6.0.0

6.0.0 moves the `cloud.eppo:sdk-common-jvm` API dependency from 3.13.2 to 4.0.3.
Common 4.0.3 adds `cloud.eppo:eppo-sdk-framework` 0.1.3 as an API dependency.
Recompile code that you built against 5.x.

If your code uses common SDK types directly:

- DTOs moved from `cloud.eppo.ufc.dto` to `cloud.eppo.api.dto`. Except for the
  enums, they are now interfaces. Replace constructors such as
  `new FlagConfig(...)` with `new FlagConfig.Default(...)`. `BanditAttributeCoefficients` has no `Default`
  implementation; supply an implementation if you construct it directly.
- `cloud.eppo.ufc.dto.adapters.EppoModule` and `EppoValueDeserializer` did not
  move. The other adapters are no longer public.
- `cloud.eppo.model.ShardRange` is now `cloud.eppo.api.dto.ShardRange`.
- `Configuration.builder(byte[])` and `builder(byte[], boolean)` were removed. Use
  `Configuration.builder(new JacksonConfigurationParser().parseFlagConfig(bytes))`,
  or `new Configuration.Builder(flagConfigResponse, isConfigObfuscated)` to set the
  obfuscation flag yourself.
- `Configuration.serializeFlagConfigToBytes()`,
  `Configuration.serializeBanditParamsToBytes()` and
  `Attributes.serializeNonNullAttributesToJSONString()` were removed.
  `cloud.eppo.exception.InvalidApiKeyException` was also removed.
- `cloud.eppo.EppoHttpClient` was removed. To supply your own HTTP client,
  implement `cloud.eppo.http.EppoConfigurationClient` and pass it to
  `EppoClient.builder(sdkKey).configurationClient(...)`. The default is
  `OkHttpEppoClient`; pass `new OkHttpEppoClient(okHttpClient)` to reuse your own
  OkHttp settings. To point tests at a stub server, use `apiBaseUrl(...)`.

Behaviour changes:

- With `isGracefulMode(false)`, `getJSONAssignment()`, `getJSONStringAssignment()`
  and their `*Details()` variants throw when the assigned variation is not valid
  JSON. 5.x returned the default (for `getJSONAssignment()`, only a non-null
  default). Graceful mode still returns the default.
- Once the client saves a configuration that came with an ETag, polls send
  `If-None-Match`. When the server answers 304 Not Modified, the client keeps its
  configuration and `onConfigurationChange` does not fire. In 5.x it fired after
  every successful poll.

New: `get*AssignmentDetails()` and `getBanditActionDetails()` return evaluation
details with the value.

The SDK no longer brings Ehcache and its supporting libraries transitively.
If your application uses Ehcache directly, declare its dependency explicitly.

Common 4.0.2 changes how the client handles bandit failures:

- A failed bandit fetch no longer blocks flag updates. The client applies the new
  flags, keeps its loaded bandit models, and retries the bandits on the next poll.
- When bandit evaluation fails, for example because the models are not loaded yet,
  graceful mode (the default) makes `getBanditAction` return the default value with
  a null action, and `getBanditActionDetails` reports evaluation code `BANDIT_ERROR`.
  Common 3.13.2 returned the bandit variation. The assignment logger has already
  recorded the flag's bandit variation for that call, so the logged variation can
  differ from the value your code receives. With graceful mode disabled, both
  methods throw, as in 5.x.

## Changes in 6.0.1

6.0.1 moves `cloud.eppo:sdk-common-jvm` from 4.0.3 to 4.0.6. Since common 4.0.5,
`onConfigurationChange` callbacks run asynchronously:

- A callback runs on a separate daemon thread. It can start before or after
  `buildAndInit()` or `loadConfiguration()` returns. Use the configuration that the
  callback receives: `getConfiguration()` can already return a newer one.
- A client runs its callbacks one at a time, in queued order. A slow callback delays
  the later callbacks of that client, but it does not block configuration updates.
  When 256 notifications are waiting, the client logs and drops new ones.
- An exception in a callback does not fail the configuration update.

## Contributing

You can compile the SDK with JDK 8 or with a newer JDK that the Gradle wrapper supports (Gradle 8.14
runs on JDK 8 to 24). On JDK 10 or later, the build compiles with `--release 8`, so the classes use only
the Java 8 API. CI tests on Java 8, 11, 17, and 21.

### Apple M-Series

To test on Java 8, download an `arm64` compatible build: https://www.azul.com/downloads/?version=java-8-lts&architecture=arm-64-bit&package=jdk#zulu

## Releasing a new version

1. Bump the project version in `build.gradle`.
2. Publish a GitHub release. The [Publish SDK](.github/workflows/publish-sdk.yml) workflow then runs
   the tests on JDK 8. Then, on JDK 17, it stages the artifacts and deploys them to Maven Central with JReleaser.

JReleaser's tika-core dependency (3.x) needs Java 11 or later, so run the JReleaser tasks on JDK 11 or later.

## Using Snapshots

If you would like to live on the bleeding edge, you can try running against a snapshot build. Keep in mind that snapshots
represent the most recent changes on main and may contain bugs.
Snapshots are published automatically after each push to the `main` branch while `build.gradle` has a
`-SNAPSHOT` version.

### build.gradle:

```groovy
repositories {
  maven { url "https://central.sonatype.com/repository/maven-snapshots/" }
}

dependencies {
  implementation 'cloud.eppo:eppo-server-sdk:X.Y.Z-SNAPSHOT'
}
```
