### 1.0.8-1
 * Released on 04/07/2013
 * Sync with Logback 1.0.8
 * **[NEW]** Disable logging when no config found ([LBANDROID-15](https://tony19.atlassian.net/browse/LBANDROID-15))
 * **[NEW]** Search only `assets/logback.xml` at initialization ([LBANDROID-12](https://tony19.atlassian.net/browse/LBANDROID-12)). This file could include other configurations (including `AndroidManifest.xml`) by using the newly-added `<includes>` tag in the configuration XML.
 * **[NEW]** Add lazy initialization for `FileAppender`, `SocketAppender`, and `SyslogAppender`. Set the `<lazy>` element in the appender's configuration when you want to open/create the resource on the first write instead of on appender's creation.
 * **[FIX]** Prevent multiple adds of `OnConsoleStatusListener` ([LBANDROID-14](https://tony19.atlassian.net/browse/LBANDROID-14))
 * **[FIX]** Don't append stack traces to log tag in `LogcatAppender` ([Issue #33](https://github.com/tony19/logback-android/issues/33))
 * **[FIX]** Remove a test dependency (`dom4j`) from release build ([Issue #26](https://github.com/tony19/logback-android/issues/26))
 * **[FIX]** Suppress unnecessary config log output ([Issue #27](https://github.com/tony19/logback-android/issues/27))

### 1.0.7-1
 * Released on 08/23/2012
 * Sync with Logback 1.0.7

### 1.0.6-2
 * Released on 07/31/2012
 * Switch to Maven build (reduces JAR size a bit)

### 1.0.6-1
 * Released on 06/07/2012
 * Sync with Logback 1.0.6

### 1.0.5-1
 * Released on 06/06/2012
 * Sync with Logback 1.0.5

### 1.0.4-1
 * Released on 05/31/2012
 * Sync with Logback 1.0.4

### 1.0.3-2
 * Released on 05/16/2012
 * Sync with Logback 1.0.3 (take 2)

### 1.0.3-1
 * Released on 05/06/2012
 * Sync with Logback 1.0.3

### 1.0.2-1
 * Released on 04/26/2012
 * Sync with Logback 1.0.2

### 1.0.1-1
 * Released on 03/21/2012
 * Sync with Logback 1.0.1
 * **[NEW]** Enable support for `SMTPAppender`

### 1.0.0-4
 * Released on 12/31/2011
 * Move android package (including `LogcatAppender`) from core to classic
 * **[NEW]** Add auto-config support from SD card or assets dir
 * **[NEW]** Add `LogcatAppender.checkLoggable` flag (Issue #5)
 * **[FIX]** Remove dead code

### 1.0.0-3
 * Released on 12/29/2011
 * **[NEW]** Add auto-config support from `AndroidManifest.xml`
 * **[FIX]** Remove unnecessary local hostname lookup in context init. Fixes NetworkOnMainThreadException (Issue #3)

### 1.0.0-2
 * Released on 11/25/2011
 * Default to `LogcatAppender` instead of `ConsoleAppender`
 * **[FIX]** Check Android log level before writing to logcat

### 1.0.0-1
 * Released on 11/09/2011
 * Sync with Logback 1.0.0
 * **[NEW]** Add `LogcatAppender` to core package
