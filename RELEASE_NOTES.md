# Release notes

## v0.3.0 (2026-11-30)

### Added
  * HTTPS targets: the `https` option in `list.conf`, and `insecure` to accept self-signed or internal certificates.
  * Slow status: a target that answers slower than its threshold (`slow=<ms>` in `list.conf`, or `mon.slow.ms`
    in `moana.conf` for all) is shown as Slow and listed with the problems. Off by default.
  * Optional login: set `auth.user` and `auth.password` in `moana.conf`. Pages, data, static files and the
    WebSocket then need the session cookie from `/login`.
  * `/dashboard/state` returns the current status of every target as JSON (`?k=event`, `?k=problem` for the recent lines).
  * `/` goes to the overview.

### Changed
  * The dashboard was rewritten. One layout for desktop and phone (the separate mobile page is gone), light and
    dark theme, and no JavaScript libraries (jQuery, Chart.js and the others were removed).
  * Overview: what is down or slow now is listed at the top with how long, each target is a tile, and the page
    shows the current state as soon as it opens instead of waiting for the next checks.
  * The live connection reconnects by itself and the page shows when it is disconnected (before: an alert box
    and a page that silently stopped).
  * The WebSocket address is taken from the page address, so the live updates also work through a proxy or
    when moana listens on all interfaces.
  * Instance pages: one page for all products, native date inputs, min / avg / max next to each chart.
  * Unknown HTTP status codes are shown as `HTTP <code>` instead of an empty text. A failed URL check shows
    the error name instead of `DOWN`.

### Fixed
  * Security: the start and end date of the instance page were written into the page unescaped (script
    injection through a link). The page no longer writes request values into its HTML.
  * Security: `/dashboard/data` used the product, id and dates of the request in a file path without checking
    them. Only known instances and `yyyyMMdd` dates are accepted now.
  * The "Destory" button that removed the response chart is gone.

### Tested
  * Java 6 (Zulu 1.6.0_119), 7 (OpenJDK 1.7.0_201 JRE), 8 (Temurin) and 17 (OpenJDK 17.0.17): the collector, every
    dashboard page and the data requests work. Login was checked on Java 6 and 8.
  * HTTPS targets work on Java 7, 8 and 17. On Java 6 they fail when the server needs TLS 1.1 or later.

### Not tested
  * Java 25 with this version (v0.2.7 was tested on it).
  * The reconnect of the live connection was not exercised in a browser.

## v0.2.7 (2026-11-30)

### Security
  * The `-i` option now sets the bind address. Before, the server listened on all interfaces even with `-i 127.0.0.1`.
    Without `-i` it still listens on all interfaces.
  * The WebSocket server no longer relays messages from clients to every connected dashboard. Before, any client
    could push HTML or script into other users' overview pages. The overview pages now show WebSocket data as text
    (`textContent`) instead of HTML.

### Fixed
  * A WebSocket send failure on one connection no longer stops updates to the other connections. The failed
    connection is dropped.
  * Options without a value (`-p`, `-i`, `-dl`) no longer crash with ArrayIndexOutOfBoundsException. Missing,
    non-numeric or out-of-range values (port 1-65535) print an error and the usage, and exit with code 1.
  * The help text lists the options that are actually supported (`-d`, `-dl` added; `-f`, `-mr` removed).

## v0.2.6 (2026-11-30)

### Fixed
  * Comment lines in `list.conf` that contain colons (for example `# type:IP:Port:URI:Name`) no longer stop loading
    the whole list with a NumberFormatException. Lines starting with `#` and empty lines are skipped.
  * The List links of the mobile overview (`/dashboard/list?product=...`) returned HTTP 500. The list page now
    accepts both `p` and `product`, and shows the WEB list when neither is given.

### Tested
  * Java 7 (OpenJDK 1.7.0_201 JRE): collector and dashboard pages work.
  * Java 5: not supported (the jar is Java 6 bytecode).

## v0.2.5 (2026-11-30)

### Fixed
  * Starting without `-s` no longer waits forever for the HTTP server. The wait only happens when the server is enabled,
    and a Jetty start failure now stops the process with an error instead of being reported as started.
    With the server off, console sending is skipped but event files are still written.
  * Fixed a heap leak in the httpd/nginx monitor (every response was appended to an unused buffer).
  * The all-events list and the problem list no longer share one queue (problems no longer showed up twice,
    normal events no longer showed up in the problem list). Lists are returned as snapshots.
  * Response-time history: hour/minute parsing no longer strips every zero (10 became 1, 00 threw an exception),
    and the previous-day view uses the 10-minute slot (`minute / 10`) instead of the raw minute.
  * URL monitor: a read failure after HTTP 200 is now shown as an error instead of OK.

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
