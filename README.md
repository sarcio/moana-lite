# moana

Monitor and Alarm

A small, agentless monitor that shows the status of JVMs (Tomcat), web servers and URLs on one dashboard.


## Support

  * Tomcat 7+ (requires jmon, see `release/jmon.war`)
  * Apache HTTP Server 2.2+ (requires mod_status)
  * Nginx (requires http_stub_status_module)
  * URL


## Require

  * Java 6 or later (Java 5 is not supported)
  * HTTP port for the embedded Jetty server
  * Disk space under the moana directory to store several kinds of data

### Tested Java versions

| Java | Status |
|------|--------|
| 8 (JDK) | Tested: collector and all dashboard pages work (Temurin 8) |
| 17, 25 (JDK) | Tested: collector and all dashboard pages work (tested with OpenJDK 17.0.17 and 25.0.2) |
| 7 (JRE) | Tested: collector and all dashboard pages work (OpenJDK 1.7.0_201 JRE, bundled JDT compiler for JSPs) |
| 6 | Built as Java 6 bytecode, **not tested yet** |
| 5 or older | Not supported (`UnsupportedClassVersionError`; Jetty 8, Guava and Jasper need Java 6) |
| JRE without javac (8 or later) | Not tested. JSPs fall back to the bundled JDT compiler, which cannot read Java 8+ class files, so a JDK is required on Java 8 or later |

JSP pages are compiled at runtime. On Java 6 and 7 the bundled JDT compiler is used (the original behavior).
On Java 8 or later the JDK's javac is used, so a **JDK** (not only a JRE) is needed there.


## Usage

    $ java -jar moana.jar -s -i [IP] -p [Port]

  * `-s` : Start the embedded Jetty web server
  * `-i` : Listen IP address for the embedded Jetty web server (default: all interfaces)
  * `-p` : Listen port for the embedded Jetty web server

Then open `http://[IP]:[Port]/dashboard/overview`.

Moana reads `conf/` and writes `data/` and `logs/` under the directory it is started in
(or under `-Dmoana.home=/path`).


## Configure

  * conf/moana.conf
  * conf/list.conf


## List format (list.conf)

    type:IP:Port:URI:Name[:Options]

  * `type` : `was`, `httpd`, `nginx` or `url`
  * `URI` : may be left empty for `httpd` (`/server-status`) and `nginx` (`/nginx_status`)
  * `Options` (optional) : comma separated, `interval=<sec>` and `readTimeout=<sec>`

e.g.

    was:192.168.1.101:8080:/jmon/:TOMCAT_1
    was:192.168.1.102:8080:/jmon/:TOMCAT_2:interval=30,readTimeout=5
    httpd:192.168.2.101:80:/server-status:HTTPD_1
    httpd:192.168.2.102:80:/server-status:HTTPD_2
    nginx:192.168.2.103:80:/nginx_status:NGINX_1
    url:hr.moana.sarc.io.test:80:/hr/login.do:MOANA_HR_LOGIN
    url:crm.moana.sarc.io.test:80:/crm/login.do:MOANA_CRM_LOGIN


Sample config files are in [conf/](conf/). Copy them next to `moana.jar` and edit.


## Release notes

See [RELEASE_NOTES.md](RELEASE_NOTES.md).
