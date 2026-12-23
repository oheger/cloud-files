# AGENTS.md (cloud-files)

## What this is
- Scala/sbt multi-module library (no app entrypoint). Aggregated by root `build.sbt`.
- Modules: `core` (base `FileSystem` abstraction + HTTP/actor helpers), protocol impls `webDav`, `oneDrive`, `googleDrive`, `localfs`, and extensions `crypt` + `crypt-algs/aes`.
- Docs are module-local: root `README.adoc` links to per-module `README.adoc` files; prefer those + source over guessing.

## Build / test commands (from `build.sbt`, `.github/workflows/scala.yml`)
- CI uses JDK 21 (`setup-java temurin 21`) and sbt. SBT version is pinned in `project/build.properties` (`1.13.2`).
- Run unit tests (cross-built where configured): `sbt +test`
- Run integration tests (all modules that define them): `sbt integrationTest:test` (CI does this as a separate job; not cross-built).
- Module-scoped examples: `sbt core/test`, `sbt webDav/test`, `sbt "crypt/testOnly *CryptServiceSpec"`.
- Integration tests live under `src/it/scala` and are selected by `*ITSpec` (`integrationTest` config in `core/webDav/oneDrive/googleDrive` only; `localfs/crypt/cryptAlgAES` have no IT config).

## Code/architecture facts that matter
- Core API is `com.github.cloudfiles.core.FileSystem[ID, FILE, FOLDER, FOLDER_CONTENT]` returning `FileSystem.Operation` monads (`run(httpSender) => Future[...]`). Compose ops via for-comprehensions; side effects happen only on `run`.
- HTTP is Apache Pekko HTTP via `core.http.HttpRequestSender` actor + extension actors (`MultiHostExtension`, auth/retry, factory). `localfs` operations ignore the sender (can pass `null`).
- Extension/delegate pattern: extensible FSes implement `delegate.ExtensibleFileSystem`; decorators typically extend `delegate.DelegateFileSystem` (see `crypt/fs/*`).
- Cross Scala versions are set per-module (`2.13.18`, `3.3.9`); root project does not publish/compile (`crossScalaVersions := Nil`).
- OSGi metadata is configured via sbt-osgi; keep package/export conventions intact when adding/renaming public packages.

## Repo conventions / gotchas
- License headers are present in Scala/sbt sources; follow existing file header/style when adding files.
- No repo lint/format task is configured (no scalafmt/scalafix config found). Match surrounding style and imports.
- Generated/build dirs (`target/`, `.idea/`, `.bsp/`) exist in the workspace; do not treat them as source.
