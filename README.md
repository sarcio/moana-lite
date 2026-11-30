# moana

Monitor and Alarm

A small, agentless monitor that shows the status of JVMs (Tomcat), web servers and URLs on one dashboard.


## Supported targets

  * Tomcat 7+ (requires jmon, see `jmon.war`)
  * Apache HTTP Server 2.2+ (requires mod_status)
  * Nginx (requires http_stub_status_module)
  * URL


## Requirements

  * Java 6 or later (Java 5 is not supported)
  * HTTP port for the embedded Jetty server
  * Disk space under the moana directory to store several kinds of data

### Tested Java versions

| Java | Status |
|------|--------|
| 8 (JDK) | Tested with v0.3.0: collector, all dashboard pages and login work (Temurin 8) |
| 17 (JDK) | Tested with v0.3.0: collector and all dashboard pages work (OpenJDK 17.0.17) |
| 25 (JDK) | Tested with v0.2.7 (OpenJDK 25.0.2); not run again with v0.3.0 |
| 7 (JRE) | Tested with v0.3.0: collector and all dashboard pages work (OpenJDK 1.7.0_201 JRE, bundled JDT compiler for JSPs) |
| 6 (JDK) | Tested with v0.3.0: collector, all dashboard pages and login work (Zulu 6, 1.6.0_119). HTTPS targets that need TLS 1.1 or later fail, because Java 6 only speaks TLS 1.0 |
| 5 or older | Not supported (`UnsupportedClassVersionError`; Jetty 8, Guava and Jasper need Java 6) |
| JRE without javac (8 or later) | Not tested. JSPs fall back to the bundled JDT compiler, which cannot read Java 8+ class files, so a JDK is required on Java 8 or later |

JSP pages are compiled at runtime. On Java 6 and 7 the bundled JDT compiler is used (the original behavior).
On Java 8 or later the JDK's javac is used, so a **JDK** (not only a JRE) is needed there.


## Usage

    $ java -jar moana.jar -s -i [IP] -p [Port]

e.g.

    $ java -jar moana.jar -s -i 127.0.0.1 -p 8080

| Option | Description |
|--------|-------------|
| `-h`, `--help` | Help |
| `-s`, `--server` | Start the embedded Jetty web server (dashboard) |
| `-i`, `--ip` | Listen IP address (default: all interfaces) |
| `-p`, `--port` | Listen port, 1-65535 (default: `80`) |
| `-d`, `--debug` | Debug output |
| `-dl`, `--debuglevel` | Debug level (0 or more) |

Then open `http://[IP]:[Port]/` (it goes to `/dashboard/overview`).

| Page | Shows |
|------|-------|
| Overview | What is down or slow right now, availability per kind, every target as a tile, response times of the last 10 minutes and the live checks |
| Web / App / URL | The targets of one kind with their last result and response time statistics |
| Events / Problems | The recent checks, or only the down and slow ones |
| Response | Response times of the last 24 hours |
| Topology | The targets grouped by host |

The pages follow the light or dark setting of the browser; the Theme button overrides it.
If the live connection drops, the overview says so and reconnects by itself.

  * Without `-s`, moana only collects and writes event files; there is no dashboard.
  * The default port is 80, which needs root on Linux. Use `-p` with a port above 1024 (e.g. `8080`) to run as a normal user.
  * The dashboard has **no login by default**, and without `-i` it listens on all interfaces.
    Set `auth.user` and `auth.password` (see below), use `-i 127.0.0.1` for local access only, or run it only on a trusted network.
  * Stop it with `Ctrl+C` (or kill the process).

Moana reads `conf/` and writes `data/` and `logs/` under the directory it is started in
(or under `-Dmoana.home=/path`).


## Configuration

  * conf/moana.conf
  * conf/list.conf

### moana.conf

| Key | Description | Default |
|-----|-------------|---------|
| `mon.name` | Monitoring name shown on the console and dashboard | - |
| `console.uri.max.length` | Max URI length shown in the console instance list (longer ones are cut with `...`) | `20` |
| `event.console.max.history` | Max number of events / problems kept in the dashboard lists | `100` |
| `mon.slow.ms` | Response time (ms) above which an up target is reported as slow; `0` turns it off | `0` |
| `auth.user`, `auth.password` | Login for the dashboard; on only when both are set | off |

### Status

| Status | Meaning |
|--------|---------|
| Up | The target answered |
| Slow | The target answered, but slower than its `slow` threshold. It is listed with the problems |
| Down | No answer, an HTTP status of 400 or more, or a response moana could not read |

### Login

Set `auth.user` and `auth.password` in `moana.conf` to enable authentication. Pages, data and the live
connection then all need it. The password can be written as `sha256:<hex>` instead of plain text
(`printf '%s' 'password' | shasum -a 256`). Sessions are kept in memory, so a restart signs everyone out.
The login is sent in clear text unless a TLS proxy is put in front of moana.

### HTTPS targets

Add the `https` option to a target. The certificate is checked against the trust store of the Java that
runs moana; add `insecure` for self-signed or internal certificates. Old Java versions only speak old
TLS versions (Java 6: TLS 1.0, Java 7: TLS 1.2 only when enabled), so use Java 8 or later for HTTPS targets.


## Prepare the monitored servers

  * **Tomcat** : deploy `jmon.war` to the Tomcat (e.g. copy it into `webapps/`). It is then served at `/jmon/`,
    which is the URI in `list.conf` (`was:IP:Port:/jmon/:Name`).
  * **Apache HTTP Server** : enable `mod_status` and allow the moana server to read it.

        <Location /server-status>
            SetHandler server-status
            Require ip <moana server IP>
        </Location>

    (Apache 2.2: `Order deny,allow` / `Deny from all` / `Allow from <moana server IP>` instead of `Require`.)
  * **Nginx** : needs `http_stub_status_module` (check with `nginx -V`).

        location /nginx_status {
            stub_status;
            allow <moana server IP>;
            deny all;
        }

    (Nginx older than 1.7.5: `stub_status on;`)
  * **URL** : nothing to prepare. moana requests the URL and checks the response.


## List format (list.conf)

    type:IP:Port:URI:Name[:Options]

  * `type` : `was`, `httpd`, `nginx` or `url`
  * `URI` : may be left empty for `httpd` (`/server-status`) and `nginx` (`/nginx_status`)
  * `Options` (optional) : comma separated

| Option | Description | Default |
|--------|-------------|---------|
| `interval=<sec>` | Check interval | `60` |
| `readTimeout=<sec>` | Read timeout | `10` |
| `slow=<ms>` | Report the target as slow when the response takes longer | `mon.slow.ms` |
| `https` | Call the target with `https` instead of `http` | off |
| `insecure` | With `https`: accept any certificate (self-signed, internal CA) | off |

e.g.

    was:192.168.1.101:8080:/jmon/:TOMCAT_1
    was:192.168.1.102:8080:/jmon/:TOMCAT_2:interval=30,readTimeout=5
    httpd:192.168.2.101:80:/server-status:HTTPD_1
    httpd:192.168.2.102:80:/server-status:HTTPD_2
    nginx:192.168.2.103:80:/nginx_status:NGINX_1
    url:hr.moana.sarc.io.test:80:/hr/login.do:MOANA_HR_LOGIN
    url:crm.moana.sarc.io.test:80:/crm/login.do:MOANA_CRM_LOGIN
    url:www.moana.sarc.io.test:443:/:MOANA_WWW:https,slow=3000


Sample config files are in [conf/](conf/). Copy them next to `moana.jar` and edit.


## Release notes

See [RELEASE_NOTES.md](RELEASE_NOTES.md).
