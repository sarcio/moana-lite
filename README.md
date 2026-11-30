# moana

Monitor and Alarm

A small, agentless monitor that shows the status of JVMs (Tomcat), web servers and URLs on one dashboard.


## Support

  * Tomcat 7+ (requires jmon, see `jmon.war`)
  * Apache HTTP Server 2.2+ (requires mod_status)
  * Nginx (requires http_stub_status_module)
  * URL


## Require

  * JRE (Java Runtime Environment) 1.6+
  * A JDK is needed on Java 8 or later (JSPs are compiled at runtime)
  * HTTP port for the embedded Jetty server
  * Disk space under the moana directory to store several kinds of data


## Usage

    $ java -jar moana.jar -s -i [IP] -p [Port]

  * `-s` : Start the embedded Jetty web server
  * `-i` : Listen IP address for the embedded Jetty web server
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
