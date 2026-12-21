# TODO

Open work items noticed during the dependency update to Java 17 / Kotlin 2.4.21 / JUnit 6.1.3 / Kotest 6.3.0 (2026-12-21).

## Deprecations introduced by the updated dependencies

None of the deprecations below announce a removal version; none use `@Deprecated(forRemoval = true)`.

### 1. Log4j 2.26.1: `LoggerConfig.Builder` `with*` methods

Deprecated **since 2.26.0** (the version we upgraded to). Each method has a direct setter replacement.

- Location: `logrecorder-modules/logrecorder-log4j/src/main/kotlin/io/github/logrecorder/log4j/Log4jLogRecorder.kt:55-60`
- Affected calls and replacements:
  - `withAdditivity(false)` -> `setAdditivity(boolean)`
  - `withLevel(Level.ALL)` -> `setLevel(Level)`
  - `withLoggerName(loggerName)` -> `setLoggerName(String)`
  - `withIncludeLocation("true")` -> `setIncludeLocation(String)`
  - `withRefs(appenderRefs)` -> `setRefs(AppenderRef[])`
  - `withConfig(configuration)` -> `setConfig(Configuration)`
- [ ] Migrate the builder calls to the new setters

### 2. Logback 1.6.10: `Level.ALL` deprecated

Javadoc: `@deprecated with no replacement`. The `ALL` level is deprecated conceptually (SLF4J 2.0 has no equivalent level).

- Location: `logrecorder-modules/logrecorder-logback/src/main/kotlin/io/github/logrecorder/logback/LogbackLogRecorder.kt:36`
- No drop-in replacement exists; needs a design decision (e.g. use `TRACE`, or set the level via the logger context directly).
- [ ] Decide on a replacement approach and migrate

### 3. Logback 1.6.10: `ILoggingEvent.getMarker()` deprecated

Javadoc: "exists solely for backward compatibility reasons", replaced by `getMarkerList()` (returns all markers, not just the first).

- Location: `logrecorder-modules/logrecorder-logback/src/main/kotlin/io/github/logrecorder/logback/LogbackLogRecord.kt:49`
- [ ] Migrate `getMarker()` to `getMarkerList()` (check semantics: old code reads only the first marker)
