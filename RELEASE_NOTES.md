# Release notes

## v0.2.4 (2026-11-30)

The source of v0.2.3 was lost, so this version was rebuilt by decompiling the 2016 jar and
fixing the problems found while testing it. Features, screens and the `list.conf` format are unchanged.

### Fixed
  * An empty URI in `list.conf` now falls back to `/server-status` (httpd) or `/nginx_status` (nginx).
    Before, the default was never applied, nginx returned a normal page and the collector thread died with a NullPointerException.
  * The collector thread no longer dies when the monitored server is down or returns an unexpected response; it is shown as an error (`X (...)`).
  * A WAS that does not return JSON is shown as `X (InvalidResponse (not JSON))` instead of `O (OK)`.
  * Fixed a NullPointerException at the first start (when `data/response/time.dat` does not exist yet).
  * Fixed a crash when a monitored WAS is down (the collector thread ended).
  * Java 6 compatibility: replaced `getContentLengthLong()` (Java 7+) with `getContentLength()`.
  * JSPs are compiled with the JDK's javac when it is available (the bundled JDT cannot read Java 8 class files).
  * Java 9 or later: the JSP pages work now. The JSP compiler level is chosen from the running Java (the old fixed
    `-source/-target 1.5` is rejected by JDK 17+), the compile classpath is given explicitly, and the JSTL tag libraries
    are referenced by TLD path (`/WEB-INF/tld/*.tld`) instead of being found by a classpath scan.
  * Static files and JSPs are loaded from the classpath, so the jar no longer needs the Eclipse jar-in-jar loader.

### Changed
  * All libraries are included in a single `moana.jar` (it is no longer a jar-in-jar runnable jar).
  * README: list.conf options, requirements and tested Java versions.

### Known issues
  * Java 6 and 7 are not tested yet.
  * Java 8 or later needs a JDK (a JRE without javac is not supported for the JSP pages).

## v0.2.3 (2016-09-24)

Original release (binary only).
