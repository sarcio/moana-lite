# moana

Monitor and Alarm (v0.3.0)

Tomcat, 웹 서버(Apache HTTP Server, Nginx), URL의 상태를 에이전트 없이 수집해 한 대시보드에 보여주는 모니터링 도구입니다. 이 저장소에는 실행 파일(`moana.jar`, `jmon.war`)과 예시 설정만 있습니다.

## 요구사항
- Java 6 이상 (Java 5는 지원하지 않음)
- 내장 Jetty 서버가 쓸 HTTP 포트
- moana 폴더 아래 데이터를 저장할 디스크 공간

JSP 화면은 실행 중에 컴파일합니다. Java 6, 7에서는 함께 들어 있는 JDT 컴파일러를, Java 8 이상에서는 JDK의 javac를 씁니다. 그래서 Java 8 이상에서는 JRE가 아니라 **JDK**가 필요합니다.

### 테스트한 Java 버전
| Java | 결과 |
|---|---|
| 8 (JDK) | v0.3.0: 수집, 모든 대시보드 화면, 로그인 정상 (Temurin 8) |
| 17 (JDK) | v0.3.0: 수집, 모든 대시보드 화면 정상 (OpenJDK 17.0.17) |
| 25 (JDK) | v0.2.7에서 확인 (OpenJDK 25.0.2), v0.3.0으로는 다시 확인하지 않음 |
| 7 (JRE) | v0.3.0: 수집, 모든 대시보드 화면 정상 (OpenJDK 1.7.0_201 JRE, JSP는 내장 JDT 컴파일러) |
| 6 (JDK) | v0.3.0: 수집, 모든 대시보드 화면, 로그인 정상 (Zulu 6, 1.6.0_119). Java 6은 TLS 1.0만 지원하므로 TLS 1.1 이상이 필요한 HTTPS 대상은 실패 |
| 5 이하 | 지원하지 않음 (`UnsupportedClassVersionError`. Jetty 8, Guava, Jasper가 Java 6 필요) |
| javac 없는 JRE (8 이상) | 확인하지 않음. 내장 JDT 컴파일러는 Java 8 이상의 클래스 파일을 읽지 못하므로 Java 8 이상에서는 JDK가 필요 |

## 지원 대상
- Tomcat 7 이상 (`jmon.war` 배포 필요)
- Apache HTTP Server 2.2 이상 (mod_status 필요)
- Nginx (http_stub_status_module 필요)
- URL

## 실행
```
java -jar moana.jar -s -i 127.0.0.1 -p 8080
```
브라우저에서 `http://127.0.0.1:8080/`을 열면 대시보드(`/dashboard/overview`)가 뜹니다.

- `-s` 없이 실행하면 수집과 이벤트 파일 기록만 하고 대시보드는 없습니다.
- 기본 포트 80은 Linux에서 root 권한이 필요합니다. 일반 사용자로 띄우려면 `-p`로 1024보다 큰 포트(예: `8080`)를 지정합니다.
- 대시보드는 **기본적으로 로그인이 없고**, `-i`를 주지 않으면 모든 인터페이스에서 접속을 받습니다. 아래 `auth.user`, `auth.password`를 설정하거나, `-i 127.0.0.1`로 이 서버에서만 접속하게 하거나, 신뢰할 수 있는 네트워크에서만 사용하세요.
- 종료는 `Ctrl+C`(또는 프로세스 종료)로 합니다.

moana는 실행한 폴더(또는 `-Dmoana.home=/path`)에서 `conf/`를 읽고 `data/`, `logs/`에 기록합니다.

### 화면
| 화면 | 내용 |
|---|---|
| Overview | 지금 장애이거나 느린 대상, 종류별 가용성, 대상별 타일, 최근 10분 응답시간, 실시간 점검 결과 |
| Web / App / URL | 종류별 대상 목록과 마지막 결과, 응답시간 통계 |
| Events / Problems | 최근 점검 결과, 또는 장애와 느림만 |
| Response | 최근 24시간 응답시간 |
| Topology | 호스트별로 묶은 대상 |

화면은 브라우저의 밝은 화면, 어두운 화면 설정을 따르고 Theme 버튼으로 바꿀 수 있습니다. 실시간 연결이 끊기면 Overview에 표시하고 스스로 다시 연결합니다.

## 옵션
| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-s`, `--server` | 내장 Jetty 웹 서버(대시보드) 시작 |
| `-i`, `--ip` | 수신 IP 주소 (기본: 모든 인터페이스) |
| `-p`, `--port` | 수신 포트, 1~65535 (기본 `80`) |
| `-d`, `--debug` | 디버그 출력 |
| `-dl`, `--debuglevel` | 디버그 레벨 (0 이상) |

## 설정
설정 파일은 `conf/moana.conf`와 `conf/list.conf`입니다. 예시는 [conf/](conf/)에 있으니 `moana.jar` 옆에 복사해 고쳐 씁니다.

### moana.conf
| 키 | 설명 | 기본값 |
|---|---|---|
| `mon.name` | 콘솔과 대시보드에 표시할 모니터링 이름 | - |
| `console.uri.max.length` | 콘솔 인스턴스 목록에 표시할 URI 최대 길이(넘으면 `...`로 자름) | `20` |
| `event.console.max.history` | 대시보드 목록에 남길 이벤트, 장애 최대 개수 | `100` |
| `mon.slow.ms` | 정상 응답이라도 이 시간(ms)을 넘으면 느림으로 표시. `0`이면 끔 | `0` |
| `auth.user`, `auth.password` | 대시보드 로그인. 둘 다 설정했을 때만 켜짐 | 끔 |

### 상태
| 상태 | 뜻 |
|---|---|
| Up | 대상이 응답함 |
| Slow | 응답했지만 `slow` 기준보다 느림. 장애 목록에 함께 나옴 |
| Down | 응답 없음, HTTP 상태 400 이상, 또는 moana가 읽을 수 없는 응답 |

### 로그인
`moana.conf`에 `auth.user`와 `auth.password`를 설정하면 화면, 데이터, 실시간 연결 모두 로그인이 필요합니다. 비밀번호는 평문 대신 `sha256:<hex>` 형식으로 쓸 수 있습니다(`printf '%s' 'password' | shasum -a 256`). 세션은 메모리에만 있으므로 재시작하면 모두 로그아웃됩니다. 앞에 TLS 프록시를 두지 않으면 로그인 정보가 평문으로 전송됩니다.

### HTTPS 대상
대상에 `https` 옵션을 붙입니다. 인증서는 moana를 실행하는 Java의 신뢰 저장소로 확인하며, 자체 서명이나 사내 인증서는 `insecure`를 함께 붙입니다. 오래된 Java는 오래된 TLS만 지원하므로(Java 6은 TLS 1.0, Java 7은 설정해야 TLS 1.2) HTTPS 대상에는 Java 8 이상을 쓰세요.

## 모니터링 대상 서버 준비
- Tomcat: `jmon.war`를 Tomcat에 배포합니다(예: `webapps/`에 복사). `/jmon/`으로 서비스되며, 이 주소를 `list.conf`에 씁니다(`was:IP:Port:/jmon/:이름`).
- Apache HTTP Server: `mod_status`를 켜고 moana 서버에서 읽을 수 있게 허용합니다.
  ```
  <Location /server-status>
      SetHandler server-status
      Require ip <moana 서버 IP>
  </Location>
  ```
  Apache 2.2는 `Require` 대신 `Order deny,allow`, `Deny from all`, `Allow from <moana 서버 IP>`를 씁니다.
- Nginx: `http_stub_status_module`이 필요합니다(`nginx -V`로 확인).
  ```
  location /nginx_status {
      stub_status;
      allow <moana 서버 IP>;
      deny all;
  }
  ```
  Nginx 1.7.5 미만은 `stub_status on;`으로 씁니다.
- URL: 준비할 것이 없습니다. moana가 URL을 요청해 응답을 확인합니다.

## 대상 목록 형식 (list.conf)
```
종류:IP:Port:URI:이름[:옵션]
```
- 종류: `was`, `httpd`, `nginx`, `url`
- URI: `httpd`(`/server-status`)와 `nginx`(`/nginx_status`)는 비워 둘 수 있습니다.
- 옵션(선택): 쉼표로 구분

| 옵션 | 설명 | 기본값 |
|---|---|---|
| `interval=<초>` | 점검 주기 | `60` |
| `readTimeout=<초>` | 읽기 제한 시간 | `10` |
| `slow=<ms>` | 응답이 이보다 오래 걸리면 느림으로 표시 | `mon.slow.ms` |
| `https` | `http` 대신 `https`로 요청 | 끔 |
| `insecure` | `https`와 함께: 모든 인증서 허용(자체 서명, 사내 CA) | 끔 |

예:
```
was:192.168.1.101:8080:/jmon/:TOMCAT_1
was:192.168.1.102:8080:/jmon/:TOMCAT_2:interval=30,readTimeout=5
httpd:192.168.2.101:80:/server-status:HTTPD_1
httpd:192.168.2.102:80:/server-status:HTTPD_2
nginx:192.168.2.103:80:/nginx_status:NGINX_1
url:hr.moana.sarc.io.test:80:/hr/login.do:MOANA_HR_LOGIN
url:crm.moana.sarc.io.test:80:/crm/login.do:MOANA_CRM_LOGIN
url:www.moana.sarc.io.test:443:/:MOANA_WWW:https,slow=3000
```

## 주의
- 대시보드 로그인은 기본으로 꺼져 있고, `-i`를 주지 않으면 모든 인터페이스에서 접속을 받습니다.
- Java 8 이상에서는 JSP 컴파일에 JDK가 필요합니다.

## 버전
| 버전 | 날짜 | 내용 |
|---|---|---|
| v0.3.0 | 2026-11-30 | 대시보드 새로 작성, HTTPS 대상, 느림 상태, 선택 로그인, 보안 수정 |
| v0.2.7 | 2026-11-30 | `-i` 주소로 바인딩, 웹소켓 메시지 중계 차단, 옵션 검증 |
| v0.2.6 | 2026-11-30 | `list.conf` 주석 줄 처리, 목록 화면 오류 수정 |
| v0.2.5 | 2026-11-30 | `-s` 없이 실행할 때 멈추던 문제, 메모리 누수, 목록 중복 수정 |
| v0.2.4 | 2026-11-30 | 2016년 jar를 디컴파일해 소스를 만들고 수집 오류 수정, 단일 jar로 변경 |
| v0.2.3 | 2016-09-24 | 최초 배포 |

변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다. 이전 버전의 jar는 이 저장소의 커밋 이력에 있습니다.
