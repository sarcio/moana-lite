# moana-lite

Monitor and Alarm (v0.5.8)

Tomcat, Apache HTTP Server, Nginx, URL의 상태와 응답시간을 수집해 대시보드로 보여주는 모니터링 도구입니다. Apache HTTP Server와 Nginx는 상태 페이지를 읽고, Tomcat은 `jmon.war`를 배포해 수집합니다.

> 이전 이름은 moana입니다. 파일과 설정 이름(`moana.jar`, `moana.conf`, `-Dmoana.home` 등)은 아직 moana입니다. WebLogic, JEUS, WebSphere 같은 상용 WAS 감시와 알람, 장애 분석이 필요하면 [moana](https://github.com/sarcio/moana)를 쓰십시오.

이 저장소는 배포 파일(`moana.jar`, `jmon.war`와 예시 설정)과 사용 문서를 제공합니다.

## 목차

- [주요 기능](#주요-기능)
- [요구사항](#요구사항)
- [사용법](#사용법)
- [실행 옵션](#실행-옵션)
- [결과](#결과)
- [제한 사항](#제한-사항)
- [변경 이력](#변경-이력)
- [관련 문서](#관련-문서)

## 주요 기능

- Tomcat, Apache HTTP Server, Nginx, URL의 상태와 응답시간을 수집합니다.
- 대시보드에서 대상별 상태, 응답시간, 점검 기록을 조회합니다.
- HTTPS 대상, 느림 기준, 점검 주기, 대시보드 로그인을 설정할 수 있습니다.
- Tomcat은 CPU, GC, 세션, 커넥션 풀, Apache는 초당 요청 수, 작업자 사용률, CPU, 연결 상태를 차트로 보여 주고, 서버 재시작 시각을 알려 줍니다.
- URL은 응답 내용, 기대 상태 코드, 인증서 만료일을 확인할 수 있습니다.
- 별도 DB 없이 `data/`에 데이터를 저장하고 `logs/`에 점검 결과를 기록합니다.

## 요구사항

- Java 6 이상 (Java 5는 지원하지 않음)
- 내장 Jetty 서버가 쓸 HTTP 포트
- moana-lite 폴더 아래 데이터를 저장할 디스크 공간

JSP 화면은 실행 중에 컴파일합니다. Java 6, 7에서는 함께 들어 있는 JDT 컴파일러를, Java 8 이상에서는 JDK의 javac를 씁니다. 그래서 Java 8 이상에서는 JRE가 아니라 **JDK**가 필요합니다.

### 테스트한 Java 버전

v0.3.5는 Java 6, 7, 8, 17에서 확인했습니다(수집, 모든 대시보드 화면, 로그인, 로그인 차단). Java 21, 25는 수집과 설정 안내만 확인했습니다. Java 6, 7은 Docker(amd64 에뮬레이션)에서만 실행했고 실제 장비에서는 확인하지 않았습니다. 아래 표에서 버전을 적지 않은 결과는 이전 버전 기준입니다.

| Java | 결과 |
|---|---|
| 8 (JDK) | v0.3.5: 수집, 모든 대시보드 화면, 로그인, 로그인 차단, Overview 화면 정상 (Temurin 8) |
| 17 (JDK) | v0.3.5: 수집, 모든 대시보드 화면, 로그인, 로그인 차단 정상 (OpenJDK 17.0.17) |
| 21, 25 (JDK) | v0.3.5: 수집과 설정 안내만 확인 (OpenJDK 21.0.13, 25.0.2). 모든 대시보드 화면과 로그인은 v0.2.7(25)까지만 확인 |
| 7 (JRE, JDK) | v0.3.5: 수집, 모든 대시보드 화면, 로그인, 로그인 차단 정상 (OpenJDK 7u211 JRE는 JSP를 내장 JDT 컴파일러로 컴파일, Zulu 7 JDK, 둘 다 Docker) |
| 6 (JDK) | v0.3.5: 수집, 모든 대시보드 화면, 로그인, 로그인 차단 정상 (Zulu 6, 1.6.0_119, Docker). Java 6은 TLS 1.0만 지원하므로 TLS 1.1 이상이 필요한 HTTPS 대상은 실패 |
| 5 이하 | 지원하지 않음 (`UnsupportedClassVersionError`. Jetty 8, Guava, Jasper가 Java 6 필요) |
| javac 없는 JRE (8 이상) | 확인하지 않음. 내장 JDT 컴파일러는 Java 8 이상의 클래스 파일을 읽지 못하므로 Java 8 이상에서는 JDK가 필요 |

### 지원 대상

- Tomcat 7 이상 (`jmon.war` 배포 필요). 같은 `jmon.war`가 Tomcat 7, 9, 10.1, 11에서 동작합니다.
- Apache HTTP Server 2.2 이상 (mod_status 필요)
- Nginx (http_stub_status_module 필요)
- URL

## 사용법

```sh
java -jar moana.jar -s -i 127.0.0.1 -p 8080

```

브라우저에서 `http://127.0.0.1:8080/`을 열면 대시보드(`/dashboard/overview`)가 열립니다.

- `-s` 없이 실행하면 수집과 이벤트 파일 기록만 하고 대시보드는 없습니다.
- 기본 포트 80은 Linux에서 root 권한이 필요합니다. 일반 사용자로 띄우려면 `-p`로 1024보다 큰 포트(예: `8080`)를 지정합니다.
- 대시보드 로그인은 기본으로 꺼져 있고, `-i`를 주지 않으면 모든 인터페이스에서 접속을 받습니다. 아래 `auth.user`, `auth.password`를 설정하거나, `-i 127.0.0.1`로 이 서버에서만 접속하게 하거나, 신뢰할 수 있는 네트워크에서만 사용하세요. 로그인이 없는데 모든 인터페이스(또는 이 서버가 아닌 주소)에서 접속을 받는 상태로 시작하면 시작할 때 경고를 출력합니다.
- 종료는 `Ctrl+C`(또는 프로세스 종료)로 합니다.

moana-lite는 실행한 폴더(또는 `-Dmoana.home=/path`)에서 `conf/`를 읽고 `data/`, `logs/`에 기록합니다. 다만 `conf/list.conf`와 `logs/`는 항상 실행한 폴더 기준이고, `-Dmoana.home`는 `conf/moana.conf`와 `data/`에만 적용됩니다. 시작할 때 `[ Files ]`에 `moana.conf`, `data`, `list.conf`, `logs`의 절대 경로를 출력하고, `-Dmoana.home`이 실행한 폴더와 다르면 NOTE를 함께 출력하니 서비스로 등록한 뒤에는 이 출력으로 실제 위치를 확인하세요.

시작하면 첫 점검을 최대 5개 대상까지 동시에 하고, 하나가 끝나면 다음 대상을 시작합니다(Web, App, URL 순). 응답이 정상이면 대상이 100개여도 1~2초 안에 모든 대상의 첫 점검이 끝납니다. 이후 점검 시각은 한꺼번에 몰리지 않도록 각 대상의 첫 대기에 점검 주기의 0에서 20퍼센트를 무작위로 더해 분산합니다.

### 설정 파일

설정 파일은 `conf/moana.conf`와 `conf/list.conf`입니다. 예시는 [conf/](conf/)에 있으니 `moana.jar` 옆에 복사해 고쳐 씁니다.

#### moana.conf

| 키 | 설명 | 기본값 |
|---|---|---|
| `mon.name` | 콘솔과 대시보드에 표시할 모니터링 이름 | `moana-lite` |
| `interval.sec` | `list.conf`에서 `interval=`을 주지 않은 대상의 점검 주기(초). 3보다 작게 주면 3으로 올림 | `60` |
| `console.uri.max.length` | 점검 결과 줄(이벤트)에 표시할 URI 최대 길이(넘으면 `...`로 자름). 0 이상 | `20` |
| `event.console.max.history` | 대시보드 목록에 남길 이벤트, 장애 최대 개수. 0부터 1000000까지이며 `0`이면 목록에 남기지 않음(파일에는 기록) | `100` |
| `mon.slow.ms` | 정상 응답이라도 이 시간(ms)을 넘으면 느림으로 표시. `0`이면 끔 | `0` |
| `mon.stale.sec` | 이 시간(초) 동안 새 점검 결과가 없으면 Topology와 목록에 오래된 결과로 표시. 상태는 바꾸지 않음. 점검 주기와 읽기 제한 시간을 더한 값보다 길게 줌. `0`이면 끔 | `0` |
| `auth.user`, `auth.password` | 대시보드 로그인. 둘 다 설정했을 때만 켜짐 | 끔 |

모르는 키(예: `mon.slow.mss`)는 시작할 때와 `--check-config`, System 화면에서 알려 줍니다. 같은 키를 여러 번 쓰면 마지막 값이 쓰이며, 횟수와 줄 번호를 같은 곳에서 알려 줍니다. `event.console.max.history`와 `console.uri.max.length`가 허용 범위를 벗어나면 이유를 출력하고 시작하지 않습니다.

#### 상태

| 상태 | 뜻 |
|---|---|
| Up | 대상이 응답함. 응답은 했지만 값을 읽지 못하면 Up으로 두고 `OK, figures not read: ...`로 이유를 보여 줍니다(예: 주소가 상태 페이지가 아님). 이때 그 점검의 값은 저장하지 않고 응답시간만 저장합니다 |
| Slow | 응답했지만 `slow` 기준보다 느림. 장애 목록에 함께 나옴 |
| Down | 응답 없음, HTTP 상태 400 이상, 또는 Tomcat 대상의 응답이 HTTP 200의 JSON이 아님(204와 따라가지 않은 3xx 포함) |

#### 로그인

`moana.conf`에 `auth.user`와 `auth.password`를 설정하면 화면, 데이터, 실시간 연결 모두 로그인이 필요합니다. 비밀번호는 평문 대신 `sha256:<hex>` 형식으로 쓸 수 있습니다(`printf '%s' 'password' | shasum -a 256`). 세션은 메모리에만 있으므로 재시작하면 모두 로그아웃됩니다. 앞에 TLS 프록시를 두지 않으면 로그인 정보가 평문으로 전송됩니다. 같은 주소에서 5분 안에 5번 로그인에 실패하면 그 주소를 5분 동안 막습니다(HTTP 429). 막힌 동안에는 비밀번호가 맞아도 들어갈 수 없고, 로그인에 성공하면 실패 횟수가 지워집니다. 프록시 뒤에서는 모든 사용자가 프록시 주소로 보이므로 한 사람의 반복 실패가 모두를 막을 수 있습니다.

#### HTTPS 대상

대상에 `https` 옵션을 붙입니다. 인증서는 moana-lite를 실행하는 Java의 신뢰 저장소로 확인하며, 자체 서명이나 사내 인증서는 `insecure`를 함께 붙입니다. 오래된 Java는 오래된 TLS만 지원하므로(Java 6은 TLS 1.0, Java 7은 설정해야 TLS 1.2) HTTPS 대상에는 Java 8 이상을 권장합니다.

### 대상 서버 준비

- Tomcat: `jmon.war`를 Tomcat에 배포합니다(예: `webapps/`에 복사). `/jmon/`으로 서비스되며, 이 주소를 `list.conf`에 씁니다(`was:IP:Port:/jmon/:이름`).
  - v0.4.0부터 `jmon.war`는 3.00입니다. 이전 `jmon.war`(2.01)를 그대로 두어도 수집은 되지만 CPU, GC, 세션, 커넥션 풀, OS 정보는 나오지 않고 Tomcat 10 이상에서는 동작하지 않습니다. 새 값을 보려면 `jmon.war`를 바꿔 배포합니다. v0.5.1부터 `jmon.war`는 3.01이며, 최대값을 모르는 풀이 있을 때의 DB 사용률 수정과 풀의 웹앱 구분이 들어 있습니다. v0.5.3부터는 3.02이며, 웹앱별 세션 수와 일부 웹앱을 읽지 못했을 때의 세션 합계 수정이 들어 있습니다. v0.5.5부터는 3.03이며, 풀을 가상 호스트별로 구분합니다. v0.5.6부터는 3.05이며, 커넥터별 스레드와 GC 종류별 값, 최대값을 모르는 커넥터가 있을 때의 스레드 사용률 수정과 GC 값을 모를 때의 수정이 들어 있습니다. v0.5.8부터는 3.06이며, 메모리 풀별 값이 들어 있습니다.
  - `jmon`은 누구나 읽을 수 있는 주소입니다. `/jmon/?d=info`는 시스템 속성을, `/jmon/?d=full&s=y`는 스레드 스택을 보여 주므로 moana-lite 서버에서만 접근하게 막으십시오(예: `RemoteAddrValve`).
  - 주소: `/jmon/`(수집용 JSON), `/jmon/?d=i`(OS, Java, Tomcat 정보 JSON), `/jmon/?d=simple`, `/jmon/?d=full`, `/jmon/?d=full&s=y`, `/jmon/?d=info`(사람이 보는 화면).
- Apache HTTP Server: `mod_status`를 켜고 moana-lite 서버에서 읽을 수 있게 허용합니다.
  ```
  <Location /server-status>
      SetHandler server-status
      Require ip <moana-lite 서버 IP>
  </Location>
  ```
  Apache 2.2는 `Require` 대신 `Order deny,allow`, `Deny from all`, `Allow from <moana-lite 서버 IP>`를 씁니다. 누적 Total Access와 Total Traffic은 `ExtendedStatus On`일 때만 나옵니다.

- Nginx: `http_stub_status_module`이 필요합니다(`nginx -V`로 확인).
  ```
  location /nginx_status {
      stub_status;
      allow <moana-lite 서버 IP>;
      deny all;
  }
  ```
  Nginx 1.7.5 미만은 `stub_status on;`으로 씁니다.

- URL: 준비할 것이 없습니다. moana-lite가 URL을 요청해 응답을 확인합니다.

### 대상 목록 형식 (list.conf)

```text
종류:IP:Port:URI:이름[:옵션]

```

- 종류: `was`, `httpd`, `nginx`, `url`
- Port: 1부터 65535까지. 기본 포트(80, 443)도 적습니다.
- URI: `httpd`(`/server-status`)와 `nginx`(`/nginx_status`)는 비워 둘 수 있습니다.
- 옵션(선택): 쉼표로 구분

| 옵션 | 설명 | 기본값 |
|---|---|---|
| `interval=<초>` | 점검 주기. 주면 `moana.conf`의 `interval.sec`보다 우선. 3보다 작게 주면 3으로 올림 | `interval.sec` (60) |
| `readTimeout=<초>` | 읽기 제한 시간. 0(제한 없음)부터 2147483까지이며, 벗어나면 그 줄을 무시 | `10` |
| `slow=<ms>` | 응답이 이보다 오래 걸리면 느림으로 표시 | `mon.slow.ms` |
| `stale=<초>` | 이 시간 동안 새 결과가 없으면 오래된 결과로 표시. `0`이면 끔 | `mon.stale.sec` |
| `busy=<퍼센트>` | `was`, `httpd`: 처리 중인 스레드나 작업자의 비율이 이 값 이상이면 느림처럼 표시(`Busy 90% (9/10 workers) >= 80%`). 최대 스레드 수를 알려 주지 않는 커넥터(예: 공유 Executor 사용)가 있는 Tomcat에서는 판정하지 않음(`jmon.war` 3.05) | 끔 |
| `dropped=<건수>` | `nginx`: 직전 점검 뒤 처리하지 못한 연결(`accepts - handled`)이 이 수 이상 늘면 느림처럼 표시 | 끔 |
| `expect=<문자열>` | `url`: 응답 내용에 이 문자열이 없으면 Down(`Expected text not found`). 문자열에 쉼표는 쓸 수 없음. 응답의 처음 1MB만 확인 | 없음 |
| `charset=<이름>` | `url`, `expect=`와 함께: 응답을 이 문자셋으로 읽음(예: `charset=EUC-KR`). 응답 헤더의 문자셋보다 우선 | 헤더의 문자셋, 없으면 UTF-8 |
| `status=<코드>` | `url`: 정상으로 볼 HTTP 상태를 `/`로 구분(예: `status=200/302`). 여기에 300번대를 쓰면 리다이렉트를 따라가지 않고 그 응답을 확인 | 400 미만 |
| `certDays=<일>` | `url`, `https`와 함께: 인증서 만료까지 이 일수 이하로 남으면 느림처럼 표시. 만료일은 옵션 없이도 인스턴스 화면의 Info 탭에 나옴 | 끔 |
| `https` | `http` 대신 `https`로 요청 | 끔 |
| `insecure` | `https`와 함께: 모든 인증서 허용(자체 서명, 사내 CA) | 끔 |

읽을 수 없는 줄(예: 포트가 1부터 65535까지의 숫자가 아님, 필드가 5개 미만, 알 수 없는 종류인 `NGNIX`)은 건너뛰고, 시작할 때 `conf/list.conf:<줄 번호> is ignored (...)`로 알려 줍니다. 나머지 줄은 그대로 읽습니다. `interval=`을 3보다 작게 준 줄은 3으로 올리고 `conf/list.conf:<줄 번호> interval=0 is below the minimum, using 3 seconds`로 알립니다. 모르는 옵션(예: `slwo=5`)은 `conf/list.conf:<줄 번호> unknown option is ignored (...)`로 알리고 그 줄의 나머지는 읽습니다. 대상 종류에 쓰이지 않는 옵션(예: `nginx`의 `expect=`)도 줄 번호와 함께 알립니다. 한 대상에 같은 옵션을 여러 번 쓰면 마지막 값이 쓰이며, 횟수와 줄 번호를 알립니다. 시작할 때 읽은 대상 수와 건너뛴 줄 수를 `N target(s) loaded (...), M line(s) ignored.`로 출력하고, 대상이 하나도 없으면 안내합니다.

예:

```text
was:192.168.1.101:8080:/jmon/:TOMCAT_1
was:192.168.1.102:8080:/jmon/:TOMCAT_2:interval=30,readTimeout=5
httpd:192.168.2.101:80:/server-status:HTTPD_1
httpd:192.168.2.102:80:/server-status:HTTPD_2
nginx:192.168.2.103:80:/nginx_status:NGINX_1
url:hr.moana.sarc.io.test:80:/hr/login.do:MOANA_HR_LOGIN
url:crm.moana.sarc.io.test:80:/crm/login.do:MOANA_CRM_LOGIN
url:www.moana.sarc.io.test:443:/:MOANA_WWW:https,slow=3000

```

## 실행 옵션

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-s`, `--server` | 내장 Jetty 웹 서버(대시보드) 시작 |
| `-i`, `--ip` | 수신 IP 주소 (기본: 모든 인터페이스) |
| `-p`, `--port` | 수신 포트, 1~65535 (기본 `80`) |
| `--check-config` | 감시를 시작하지 않고 `conf/moana.conf`와 `conf/list.conf`만 읽어 유효한 대상 수, 무시되는 줄, 모르는 키, 여러 번 쓴 키와 옵션, `moana.conf`의 적용값을 알려 주고 종료. 모든 줄이 유효하면 종료 코드 0, `list.conf`를 읽지 못하거나, 무시되는 줄이 있거나, `moana.conf` 값이 허용 범위를 벗어나면 1. 대상에 접속하거나 포트를 열거나 `data/`, `logs/`를 만들지 않음 |
| `-d`, `--debug` | 디버그 출력 |
| `-dl`, `--debuglevel` | 디버그 레벨 (0 이상). `-d`와 함께 줄 때만 쓰이고, `-d`만 주면 1 |

디버그 출력은 줄마다 `<Debug> <레벨>`이 붙습니다. 레벨 1은 `interval.sec` 값, 점검 주기, 시작 단계, 웹 화면 준비 단계를, 레벨 2는 여기에 Java 시스템 속성 전체와 대상 시작 정보를, 레벨 3은 점검마다의 내부 값과 웹소켓 전송 내용을 더 보여줍니다. 점검 결과는 `-d` 없이도 `logs/mon.log`에 한 줄씩 기록됩니다. 레벨 3에서는 집계 디버그 줄이 `logs/counter.log`에, 웹소켓 전송 디버그 줄이 `logs/interface.log`에 기록됩니다.

## 결과

### 대시보드

| 화면 | 내용 |
|---|---|
| Overview | 지금 Down이거나 Slow인 대상(지속 시간 포함), Web, App, URL 가동률 게이지, 실시간 차트, 대상별 타일, 응답시간 산점도, 실시간 점검 결과 |
| Web / App / URL | 종류별 대상 목록. Status 탭(마지막 결과, 현재 상태가 이어진 시간(`For`), 마지막 점검 일시(`Checked`), 응답시간 통계, 점검 주기, Read timeout, Slow 기준, 인증서 남은 일수, 상태를 정하는 옵션(`Rules`))과 OS Info 탭(OS, 프로세서 수, Java, 서버 버전. `jmon.war` 3.00이 필요). 정렬, 필터(Up, Slow, Down, Waiting으로도 찾음), 25/50/75/전체 페이지 나누기 |
| Events / Problems | 최근 점검 결과, 또는 Down과 Slow만. 필터(Up, Slow, Down으로도 찾음), 50/100/200/전체 페이지 나누기. `Day`에서 날짜를 고르면 그날의 기록을 파일에서 최신순 200건씩 읽고, 필터와 Time, Elapsed 정렬은 그날 전체에 적용. 넘겨 보는 동안 쌓인 새 기록은 `Reload`를 누르면 나옴. `CSV`를 누르면 필터에 맞는 그날 전체를 상태, 사유와 함께 현재 정렬 순서로 저장. 행을 누르면 그 날짜로 인스턴스 화면이 열림 |
| Response | 최근 24시간 응답시간 산점도 (PNG, JPEG 저장). From, To로 구간을 정해 점검 시각, 종류, 응답시간, 대상 이름과 식별자를 CSV로 저장(범례에서 숨긴 종류는 제외). `Target`으로 대상 하나만 볼 수 있고, 끌어서 선택하거나 `Select`에 구간과 응답시간 범위를 입력하면 대상 이름과 인스턴스 화면 링크가 나옴 |
| Topology | 호스트별로 묶은 대상. `Only hosts with Down or Slow targets`를 켜면 Down이나 Slow 대상이 있는 호스트만 보여 줌. `stale=`을 정한 대상은 새 결과가 그 시간 동안 없으면 점선 테두리와 `Old 3m 1s`로 표시. 상태를 불러오지 못하면 마지막으로 응답받은 시각을 알려 줌 |
| System | moana-lite의 버전, 시작 시각, 실행 시간, Java, 대상 수와 상태별 개수, `list.conf`에서 무시된 줄과 모르거나 쓰이지 않는 옵션, 이전 `jmon.war`를 쓰는 Tomcat 대상 안내. 문제가 있으면 모든 화면 머리글에 `list.conf: N problems`가 나옴. `moana.conf`의 모르는 키와 여러 번 쓴 키도 알려 줌. 성능, 응답시간, 이벤트, 장애 기록을 파일에 쓰지 못하면 마지막 저장 시각과 연속 실패 횟수를 보여 줌 |
| 인스턴스 | 대상 이름을 누르면 열리는 화면. 맨 위에 최신 값 타일(스레드, 힙, CPU, 세션, 커넥션 풀, 초당 요청 수 등)과 상태를 정하는 옵션 안내, 그 아래에 차트와 점검 기록. From, To 날짜로 기간을 바꿈(최대 366일). 여러 날을 조회하면 기록이 없는 날짜를 알려 줌. 점검 기록 표는 기간 전체를 100/250/500행씩 보여 줌. Tomcat은 DB 풀을 골라 풀별 사용 수와 사용률을 볼 수 있고(`jmon.war` 3.01), Sessions 차트에서 웹앱을 골라 볼 수 있음(`jmon.war` 3.02). 이름이 같은 풀은 가상 호스트로 구분함(`jmon.war` 3.03). 커넥터별 스레드와 GC 종류별 횟수, 시간도 골라 볼 수 있음(`jmon.war` 3.05). 메모리 풀을 고르면 사용량과 확보량, 최대값이 있으면 사용률이 나옴(`jmon.war` 3.06). URL의 점검 기록에는 당시 판정과 사유가 나옴. 대상이 알려 주는 값만 차트로 나옴. Info 탭은 서버 버전, Apache MPM과 재시작 시각, Tomcat의 OS와 Java, HTTPS 인증서 만료일을 보여 줌. Tomcat은 정보를 읽은 시각이나 실패 원인이 함께 나오고 `Read server information again`으로 다시 읽을 수 있음(최소 10초 간격). 서버가 재시작하면(누적 값이 줄어듦) 화면 아래에 그 시각을 알려 줌 |

화면은 브라우저의 밝은 화면, 어두운 화면 설정을 따르고 Theme 버튼으로 바꿀 수 있습니다. 실시간 연결이 끊기면 Overview에 표시하고, 실시간 차트의 선을 끊어 마지막으로 값을 받은 시각을 보여 주며, 스스로 다시 연결해 새 값이 오면 선을 다시 이어 그립니다.

#### Overview 세부

- 가동률 게이지: `(점검한 대상 - Down) / 점검한 대상`을 퍼센트로 보여줍니다(Slow는 Up으로 셈). 아직 점검하지 않은 대상은 계산에서 빼고 "checked n, m waiting"으로 보여 주며, 첫 점검 전에는 대기 상태입니다. 70 미만 빨강, 70 이상 95 미만 노랑, 95 이상 초록입니다.
- 실시간 차트(최근 2분): Web은 처리 중 요청, App은 활성 스레드, URL은 평균 응답시간(ms)입니다. 점선은 이 화면을 연 뒤의 최대치입니다. 아래의 작은 추이 차트는 종류별 Down 수(빨강)와 전체 수(회색)입니다.
- 응답시간 산점도: 점 하나가 점검 한 번이고 최근 10분을 보여줍니다. Y축은 0에서 10,000ms로 고정이며 `Y axis` 버튼으로 최소, 최대를 바꿉니다(새로 고치면 원래대로). 범위를 넘는 점은 위쪽 가장자리에 삼각형으로 그리고, 느릴수록 진하게 그립니다.
- 범례(Web server, App server, URL): 눌러서 계열을 켜고 끄며 계열마다 점 개수를 보여줍니다. 끌어서 그리는 순서를 바꿉니다(Alt와 좌우 방향키도 됨).
- 마우스로 끌어서 점을 선택하면 개수와 목록(시간, 종류, 이름, 응답시간)을 보여주고 브라우저 콘솔에도 기록합니다. 클릭하면 선택이 풀립니다. `Select` 버튼으로 시각과 응답시간 범위를 입력해 선택할 수도 있습니다.
- `PNG`, `JPEG` 버튼은 차트를 이미지 파일로 저장합니다.
- 실시간 점검 결과 표의 행을 누르면 그 대상의 인스턴스 화면이 새 창으로 열립니다. `Problems only`는 Down과 Slow만 보여줍니다. `Pause table`을 누르면 표만 멈추고 그 뒤에 받은 점검 건수를 보여 주며, `Show latest`를 누르면 최신 결과로 돌아갑니다.

인스턴스 화면의 차트는 다음과 같습니다. 누적 값은 점검 사이의 차이를 시간으로 나눠 초당 값으로 보여 주므로, 점검 주기가 다른 대상끼리 비교할 수 있습니다.

| 종류 | 차트 |
|---|---|
| Tomcat | 활성 스레드와 사용률, 커넥터별 스레드 수와 사용률, 힙 사용량과 사용률, 응답시간, 프로세스 CPU, 시스템 CPU, 시스템 부하, 분당 GC 횟수와 초당 GC 시간(합계 또는 종류별), 세션 수, JVM 스레드 수, Non-heap, DB 커넥션 사용 수와 사용률, 로드한 클래스 수 |
| Apache HTTP Server | 처리 중 요청, 작업자 사용률, 작업자 상태별 개수, 응답시간, 초당 요청 수, 초당 트래픽, 요청당 평균 처리 시간, CPU, 서버 부하, 연결 수와 쓰는 중, keep-alive, 닫는 중인 연결 수(event MPM), 누적 Total Access와 Total Traffic |
| Nginx | 활성 연결, 응답시간, 초당 요청 수, 초당 연결 수, 점검 사이에 끊긴 연결 수(`accepts - handled`), Reading, Writing, Waiting |
| URL | 응답시간 |

Apache의 누적 값, CPU, 부하는 `ExtendedStatus On`일 때 나오고, 연결 수는 event MPM에서만 나옵니다.

#### 이벤트 화면의 `k`

`/dashboard/event`는 `k`가 없거나 `all`이면 전체 이벤트, 그 밖의 값(예: `k=problem`)이면 장애 목록입니다.

## 제한 사항

- 대시보드 로그인은 기본으로 꺼져 있고, `-i`를 주지 않으면 모든 인터페이스에서 접속을 받습니다.
- Java 8 이상에서는 JSP 컴파일에 JDK가 필요합니다.
- 메일이나 메신저 알림, 트랜잭션 추적은 지원하지 않습니다.
- 수집하려면 대상의 상태 페이지에 접근할 수 있어야 합니다. Tomcat에는 `jmon.war` 배포가 필요합니다.

## 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v0.5.8 | 2026-12-24 | Tomcat 메모리 풀 이력(`jmon.war` 3.06), 날짜별 Events와 Problems의 CSV 저장, `url` 대상의 `charset=` 옵션, 여러 번 쓴 키와 옵션 안내. gzip 응답에서 `expect=` 문자열을 찾지 못하던 문제, Tomcat이 알려 주지 않은 시스템 부하가 0이나 직전 값으로 기록되던 문제, 허용 범위를 벗어난 포트를 받던 문제, 세로줄이 있는 이름과 URI를 날짜별로 찾지 못하던 문제 수정 |
| v0.5.7 | 2026-12-24 | Overview의 실시간 점검 결과 표를 멈추는 `Pause table` 버튼. 이력을 읽는 동안 끝난 점검이 빠지거나 산점도에 두 번 그려지던 문제, 늦게 온 상태 응답이 새 결과를 되돌리던 문제 수정 |
| v0.5.6 | 2026-12-24 | Tomcat 커넥터별 스레드와 GC 종류별 이력(`jmon.war` 3.05), Info 탭의 다시 읽기, Apache 작업자 상태별 추이, `dropped=`와 `stale=` 옵션, `moana.conf`의 모르는 키 안내, 기록이 없는 날짜와 모든 기록의 저장 실패 표시. Tomcat의 204와 3xx 응답을 정상으로 보던 문제, 읽지 못한 값이 0이나 직전 값으로 기록되던 문제, 진행 중인 점검이 통계에 섞이던 문제, 긴 이벤트 행이 서로 섞이던 문제, 일광절약시간 전환 때 조회에서 점검이 빠지던 문제 등 수정 |
| v0.5.5 | 2026-12-23 | Response의 대상 이름 기록과 대상별 조회, 날짜별 Events와 Problems의 하루 전체 정렬, 목록의 `Checked` 열, URL 점검 기록의 판정과 사유, 쓰이지 않는 옵션 안내, 가상 호스트별 DB 풀 구분(`jmon.war` 3.03). 이벤트를 넘겨 보는 동안 행이 반복되던 문제, 상태명으로 검색되지 않던 문제, 자정 무렵 Response의 날짜 오류, 지난달 응답시간이 오늘 기록에 섞이던 문제, 만료된 인증서 경고가 풀리던 문제 등 수정 |
| v0.5.4 | 2026-12-22 | Tomcat 점검이 실패하면 직전 힙, 스레드, CPU 값이 다시 저장되던 문제, 차트가 실패한 구간을 선으로 잇던 문제, 실패한 대상의 직전 활성 수가 Overview 합계에 더해지던 문제 수정 |
| v0.5.3 | 2026-12-22 | Tomcat 웹앱별 세션 이력(`jmon.war` 3.02). 일부 웹앱을 읽지 못하면 세션 합계가 실제보다 적게 나오던 문제, 목록과 System, 인스턴스 화면이 갱신에 실패해도 마지막 상태를 현재처럼 보여 주던 문제 수정 |
| v0.5.2 | 2026-12-22 | Topology에서 문제가 있는 호스트만 보기, 날짜별 이벤트에서 그 날짜로 인스턴스 화면 열기, 이전 점검 값의 시각 표시. Topology가 갱신에 실패해도 마지막 상태를 현재처럼 보여 주던 문제, 날짜를 빠르게 바꾸면 이전 날짜의 이벤트가 나오던 문제, `list.conf` 순서를 바꾸면 이전 이벤트가 다른 대상을 열던 문제, Apache가 알려 주지 않은 값이 `-1`로 나오던 문제 수정 |
| v0.5.1 | 2026-12-22 | Response 화면의 CSV 저장, 인스턴스 표의 기간 전체 조회, Tomcat DB 풀별 사용 이력(`jmon.war` 3.01), `--check-config`, Events와 Problems의 날짜별 조회, System 화면의 저장 실패 안내. 실패한 Apache, Nginx 점검이 재시작으로 표시되던 문제, 응답시간 정리가 다른 파일까지 비우던 문제, 이름이 같은 대상의 이력이 섞이던 문제, `expect=` 끝의 콜론과 이름의 `\|` 처리, 일부 풀의 최대값이 없을 때 DB 사용률이 과대 표시되던 문제 수정 |
| v0.5.0 | 2026-12-17 | 목록에 상태 지속 시간(`For`), 인증서 남은 일수, 상태를 정하는 옵션(`Rules`) 열, 인스턴스 화면에 요약 타일과 같은 옵션 안내, System 화면과 `list.conf` 문제 배지, 이전 `jmon.war` 교체 안내. 잘린 응답시간 줄 하나 때문에 그 뒤 줄이 모두 빠지던 문제 수정 |
| v0.4.0 | 2026-12-15 | `jmon.war` 3.00(Tomcat 10, 11 지원, CPU, GC, 세션, 커넥션 풀, OS 정보), Apache의 초당 요청 수, 작업자 사용률, CPU, 연결 상태와 Nginx의 초당 요청 수 차트, 서버 재시작 표시, `busy=`, `expect=`, `status=`, `certDays=` 옵션, 모르는 옵션 안내 |
| v0.3.7 | 2026-12-15 | 누적 값이 2,147,483,647을 넘으면 httpd와 nginx 대상이 Down이 되던 문제, Apache event와 worker MPM에서 작업자 상태별 수가 틀리던 문제 수정. 값을 읽지 못해도 응답한 대상은 Down으로 표시하지 않음. Tomcat 10 이상 미지원 명시 |
| v0.3.6 | 2026-12-15 | Apache 2.4.4x의 `server-status`(`workers gracefully restarting` 항목이 있는 형식)를 읽지 못해 httpd 대상이 Down으로 표시되던 문제 수정 |
| v0.3.5 | 2026-12-14 | `list.conf`의 `interval=`에도 최소 3초 적용, 무시된 줄과 읽은 대상 수 안내, 첫 점검을 최대 5개씩 동시에 시작하고 이후 점검 시각을 분산, Overview 가동률을 점검한 대상 기준으로 계산, 실시간 연결이 끊긴 구간을 차트에 표시, 시작할 때 설정 파일과 로그 경로 출력 |
| v0.3.4 | 2026-12-04 | `mon.name`을 설정하지 않았을 때의 기본 이름을 `MOANA`에서 `moana-lite`로 바꿈 |
| v0.3.3 | 2026-12-01 | 로그인 반복 실패 차단, 로그인 없이 열릴 때 시작 경고, `mon.log`에 점검 결과 기록, httpd 트래픽(B, TB, 빈 스코어보드) 수정, 설정 오류 안내 |
| v0.3.2 | 2026-12-01 | 안정성 수정: 점검 중 오류로 점검이 멈추지 않음, `list.conf`의 읽을 수 없는 줄만 건너뜀, 데이터 조회 기간 검사(400), 깨진 성능 데이터 줄만 건너뜀 |
| v0.3.1 | 2026-12-01 | `interval.sec`, Overview 게이지와 실시간 차트와 산점도 기능(Y축, 범례, 드래그 선택, PNG와 JPEG 저장), 목록 페이지 나누기와 OS Info 탭과 Read timeout 열, httpd 누적 차트, Total Traffic 2GB 초과 수정 |
| v0.3.0 | 2026-11-30 | 대시보드 새로 작성, HTTPS 대상, 느림 상태, 선택 로그인, 보안 수정 |
| v0.2.7 | 2026-11-30 | `-i` 주소로 바인딩, 웹소켓 메시지 중계 차단, 옵션 검증 |
| v0.2.6 | 2026-11-30 | `list.conf` 주석 줄 처리, 목록 화면 오류 수정 |
| v0.2.5 | 2026-11-30 | `-s` 없이 실행할 때 멈추던 문제, 메모리 누수, 목록 중복 수정 |
| v0.2.4 | 2026-11-30 | 수집 오류 수정, 단일 jar로 변경 |
| v0.2.3 | 2016-09-24 | 최초 배포 |

변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다. 이전 버전의 jar는 이 저장소의 커밋 이력에 있습니다.

## 관련 문서

- [배포 파일](https://github.com/sarcio/moana-lite): `moana.jar`, `jmon.war`와 예시 설정
- [소스 저장소](https://github.com/sarcio/moana-lite-src)
- [릴리스 노트](RELEASE_NOTES.md)
