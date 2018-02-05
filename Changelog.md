### *NOTE: This page is no longer maintained and will be removed in the near future. Refer to [Releases](https://github.com/tony19/logback-android/releases) instead.*

### 1.1.1-6
_14-AUG-2016_
 * **[NEW]** Add support for `maxHistory` to `SQLiteAppender` ([Issue #123](https://github.com/tony19/logback-android/issues/123))

### 1.1.1-5
_08-APR-2016_
 * **[FIX]** Fix deadlock in `LogcatAppender` ([Issue #104](https://github.com/tony19/logback-android/issues/104))
 * **[NEW]** Allow specifying locale in date conversion pattern ([Issue #87](https://github.com/tony19/logback-android/issues/87))
 * Remove deprecated color converters
 * Add Gradle build support

### 1.1.1-4
_21-JUN-2015_
 * **[FIX]** Fix `ConcurrentModificationException` when using multidex ([Issue #94](https://github.com/tony19/logback-android/issues/94))
 * **[NEW]** Improve initial load performance when using absolute paths in `FileAppender` ([Issue #80](https://github.com/tony19/logback-android/issues/80))

### 1.1.1-3
_10-JUL-2014_
 * **[FIX]** Fix error when child config has enclosing tag  ([Issue #66](https://github.com/tony19/logback-android/issues/66))
 * **[FIX]** Fix ProGuard warnings about javax.xml.stream ([LBANDROID-19](https://tony19.atlassian.net/browse/LBANDROID-19))


### 1.1.1-2
_28-FEB-2014_
 * **[FIX]** Fix incompatibility with Android 2.1 ([Issue #61](https://github.com/tony19/logback-android/issues/61))

### 1.1.1-1
_05-FEB-2014_
 * **[FIX]** Fix error when using `FileAppender` with lazy initialization flag ([LBANDROID-17](https://tony19.atlassian.net/browse/LBANDROID-17))
 * **[FIX]** Prevent exception stack trace from showing in tag ([Issue #34](https://github.com/tony19/logback-android/issues/34))
 * **[NEW]** Add new Android-specific variables for logback.xml ([LBANDROID-16](https://tony19.atlassian.net/browse/LBANDROID-16))
  * `PACKAGE_NAME`
  * `VERSION_CODE`
  * `VERSION_NAME`
 * **[NEW]** Add `SQLiteAppender`. Remove `DBAppender` ([Issue #50](https://github.com/tony19/logback-android/issues/50))
 * Deprecate `ConsoleAppender` (and associated classes) in favor of `LogcatAppender`
 * Deprecate `java.util.logging` helpers
 * Deprecate `BasicConfigurator` in favor of `BasicLogcatConfigurator`
 * Remove several unused or non-Android-supported classes
 * Sync with Logback 1.1.1
 * Sync with Logback 1.1.0
 * Sync with Logback 1.0.13
 * Sync with Logback 1.0.12
 * Sync with Logback 1.0.11

### 1.0.10-2
_10-MAY-2013_
 * **[FIX]** Close `assets/logback.xml` after configuration complete ([Issue #46](https://github.com/tony19/logback-android/issues/46))
 * Remove `"SYSOUT"` (alias for `OnConsoleStatusListener`) from `logback.statusListener` system property, since it could already be accessed in other [simpler] [ways](https://github.com/tony19/logback-android/wiki/FAQ#how-do-i-troubleshoot-my-configuration-xml).

### 1.0.10-1
_26-APR-2013_
 * Sync with Logback 1.0.10 (performance improvements)

### 1.0.8-1
_06-APR-2013_
 * Sync with Logback 1.0.8
 * **[NEW]** Disable logging when no config found ([LBANDROID-15](https://tony19.atlassian.net/browse/LBANDROID-15))
 * Remove classpath multiplicity warnings to improve initialization times
 * **[NEW]** Search only `assets/logback.xml` at initialization ([LBANDROID-12](https://tony19.atlassian.net/browse/LBANDROID-12)). See [initialization search path](https://github.com/tony19/logback-android/wiki#initialization-search-path).
 * **[NEW]** Add lazy initialization for `FileAppender`, `SocketAppender`, and `SyslogAppender`. Set the `<lazy>` element in the appender's configuration when you want to open/create the resource on the first write instead of on appender's creation.
 * **[FIX]** Prevent confusing log output caused from multiple instances of `OnConsoleStatusListener` ([LBANDROID-14](https://tony19.atlassian.net/browse/LBANDROID-14))
 * **[FIX]** Don't append stack traces to logcat tag ([Issue #33](https://github.com/tony19/logback-android/issues/33))
 * **[FIX]** Remove a test dependency (`dom4j`) from release build ([Issue #26](https://github.com/tony19/logback-android/issues/26))
 * **[FIX]** Suppress unnecessary config log output ([Issue #27](https://github.com/tony19/logback-android/issues/27))

### 1.0.7-1
_23-AUG-2012_
 * Sync with Logback 1.0.7

### 1.0.6-2
_31-JUL-2012_
 * Switch to Maven build (reduces JAR size a bit)

### 1.0.6-1
_07-JUN-2012_
 * Sync with Logback 1.0.6

### 1.0.5-1
_06-JUN-2012_
 * Sync with Logback 1.0.5

### 1.0.4-1
_31-MAY-2012_
 * Sync with Logback 1.0.4

### 1.0.3-2
_16-MAY-2012_
 * Sync with Logback 1.0.3 (take 2)

### 1.0.3-1
_06-MAY-2012_
 * Sync with Logback 1.0.3

### 1.0.2-1
_26-APR-2012_
 * Sync with Logback 1.0.2

### 1.0.1-1
_21-MAR-2012_
 * Sync with Logback 1.0.1
 * **[NEW]** Enable support for `SMTPAppender`

### 1.0.0-4
_31-DEC-2011_
 * Move android package (including `LogcatAppender`) from core to classic
 * **[NEW]** Add auto-config support from SD card or assets dir
 * **[NEW]** Add `LogcatAppender.checkLoggable` flag (Issue #5)
 * **[FIX]** Remove dead code

### 1.0.0-3
_29-DEC-2011_
 * **[NEW]** Add auto-config support from `AndroidManifest.xml`
 * **[FIX]** Remove unnecessary local hostname lookup in context init. Fixes NetworkOnMainThreadException (Issue #3)

### 1.0.0-2
_25-NOV-2011_
 * Default to `LogcatAppender` instead of `ConsoleAppender`
 * **[FIX]** Check Android log level before writing to logcat

### 1.0.0-1
_09-NOV-2011_
 * Sync with Logback 1.0.0
 * **[NEW]** Add `LogcatAppender` to core package