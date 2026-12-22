# 릴리스 노트

버전 번호는 버그 수정이면 끝자리, 기능이나 동작이 바뀌면 가운데 자리를 올립니다.

## v0.5.2 (2026-12-22)

Events, Topology, 인스턴스 화면의 결함을 고치고 조회를 보완한 버전입니다. 이전 버전에서 올릴 때 기존 `conf/`, `data/`, `logs/`는 그대로 쓸 수 있습니다. `jmon.war`는 3.01 그대로입니다.

### Added
- Topology 화면: `Only hosts with Down or Slow targets`를 켜면 Down이나 Slow 대상이 있는 호스트만 보여 줍니다. 그 호스트의 정상 대상과 점검 대기 대상은 함께 나옵니다. 기본은 전체 보기입니다.
- Events, Problems 화면: `Day`로 고른 날의 행을 누르면 인스턴스 화면이 그 날짜로 열립니다.
- 인스턴스 화면: 최근 점검에 값이 없어 이전 점검의 값을 보여 주는 타일에 `Earlier check`와 그 점검의 시각이 나옵니다.

### Fixed
- Topology 화면이 상태를 불러오지 못해도 마지막 카드를 현재 상태처럼 계속 보여 주던 문제를 고쳤습니다. 이제 갱신 실패와 마지막으로 응답받은 시각을 카드 위에 표시하고, 9초 안에 응답이 없는 경우도 실패로 봅니다. 처음부터 불러오지 못하면 그 안내가 나옵니다.
- Events, Problems 화면에서 날짜를 빠르게 바꾸면 이전 날짜의 기록이 새 날짜 아래에 나올 수 있던 문제를 고쳤습니다.
- `list.conf`의 순서를 바꾸거나 줄을 빼면 이전 이벤트의 행이 다른 대상의 화면을 열던 문제를 고쳤습니다. 대상이 지금 목록에 없거나 하나로 정해지지 않으면 이유를 보여 주고 열지 않습니다.
- Apache가 누적 요청 수와 트래픽을 알려 주지 않을 때 점검 기록 표에 `-1`로 나오던 것과 평균 시간 타일이 `- ms`로 나오던 것을 고쳤습니다. 이제 표는 비우고 타일은 숨깁니다.

### Compatibility
- 이벤트 파일(`data/event`)의 줄 끝에 대상을 구분하는 `k=` 값이 한 칸 더 붙습니다. 이 값이 없는 이전 줄도 그대로 읽으며, 종류, 호스트, 포트, URI, 이름으로 대상을 찾습니다.
- 대상의 이름, URI, https 여부를 바꾸면 바꾸기 전 이벤트의 행은 그 대상으로 연결되지 않습니다.
- 상태 응답(`/dashboard/state`)의 대상별 값에 `confUri`와 `key`가 추가되었습니다.

### Tested
- `tests/verify.py`(63개 검사): Java 8 (Temurin 8), 17, 21, 25에서 모두 통과했습니다.
- Java 6, 7 (Zulu, Docker): 화면이 열리고 스택 트레이스가 없음을 확인했습니다.
- Chrome(Java 8): 날짜 변경 중 늦은 응답과 실패, 목록 순서를 바꾼 뒤 이전 행 열기, 이전 점검 타일, Topology의 필터와 응답 멈춤, 재개, 서버 종료를 확인했습니다.
- 확인하지 않은 것: 로그인을 켠 상태의 화면, `ExtendedStatus`를 끈 실제 Apache.

## v0.5.1 (2026-12-22)

결함을 고치고 조회 기능을 늘린 버전입니다. 이전 버전에서 올릴 때 기존 `conf/`, `data/`, `logs/`는 그대로 쓸 수 있습니다. `jmon.war`는 3.01로 바뀌었습니다.

### Added
- Response 화면: From, To로 구간을 정해 점검 시각, 종류, 응답시간(ms)을 CSV로 저장합니다. 시작 시각은 포함하고 종료 시각은 제외하며, 범례에서 숨긴 종류는 빠집니다.
- 인스턴스 화면의 점검 기록 표: 선택한 기간의 모든 행을 100/250/500행씩 넘겨 봅니다. 이전에는 최근 2,000행만 나왔습니다.
- Tomcat 인스턴스 화면: DB 커넥션 풀을 골라 풀별 사용 수와 사용률을 봅니다. 풀은 웹앱과 이름으로 구분합니다. 이 버전 이전의 기록에는 풀별 값이 없습니다.
- `--check-config`: 감시를 시작하지 않고 설정 파일만 검사합니다. 모든 줄이 유효하면 종료 코드 0, `list.conf`를 읽지 못하거나 무시되는 줄이 있으면 1입니다. `moana.conf`가 없으면 기본값을 쓰므로 경고입니다.
- Events, Problems 화면: `Day`에서 날짜를 고르면 `data/event`의 파일에서 그날의 기록을 200건씩 읽습니다. 필터는 그날 전체에 적용됩니다.
- System 화면: 점검은 되지만 성능 파일을 쓰지 못하는 대상을 마지막 저장 시각, 연속 실패 횟수와 함께 보여 줍니다.

### Fixed
- 시작할 때와 자정 전의 응답시간 정리가 `data/response/일자` 폴더에 함께 둔 다른 `.dat` 파일까지 비우던 문제를 고쳤습니다.
- 실패한 Apache, Nginx 점검이 수치 0이나 -1로 저장되어 서버 재시작으로 표시되던 문제를 고쳤습니다. 이제 응답시간만 남기고 수치는 비웁니다. 이전에 0으로 저장된 Nginx 행은 구별할 수 없어 그대로입니다.
- Tomcat의 DB 풀 가운데 최대값을 모르는 풀이 있으면 전체 사용률이 실제보다 크게 나오던 문제를 고쳤습니다(`jmon.war` 3.01). 이때 사용률은 비워 둡니다.
- `list.conf`의 마지막 옵션 `expect=` 값 끝에 있는 콜론이 사라지던 문제를 고쳤습니다.
- 대상 이름이나 URI에 `|`가 있으면 Events와 Problems에서 상태와 응답시간이 틀리게 나오던 문제를 고쳤습니다.
- 종류, IP, 포트, 이름이 같고 URI만 다른 대상의 성능 이력이 한 파일에 섞이던 문제를 고쳤습니다. 이런 대상은 URL별 폴더에 저장하며, 이전의 섞인 기록은 보여 주지 않습니다. 한쪽을 목록에서 빼면 남은 대상은 이전 폴더를 다시 읽습니다.

### Changed
- 파일을 쓰지 못할 때 점검마다 스택 트레이스를 찍는 대신 파일마다 처음 한 번만 한 줄로 알립니다.

### Compatibility
- moana-lite 0.5.1은 `jmon.war` 3.00, 2.01과도 동작합니다. 3.00은 풀의 웹앱을 알려 주지 않아 이름이 같은 풀이 구분되지 않습니다.
- Tomcat의 저장 줄 끝에 풀별 값이 한 칸 더 붙습니다. 이전 줄과 함께 읽을 수 있습니다.

### Tested
- `tests/verify.py`(57개 검사): Java 8 (Temurin 8), 17, 21, 25에서 모두 통과했습니다. v0.5.0 jar로는 새 검사가 실패합니다.
- Java 6 (Zulu 6, Docker): 설정 검사, 화면 열림, 날짜별 조회, 실제 Tomcat 9의 풀별 값 수집을 확인했습니다.
- `jmon.war` 3.01: 실제 Tomcat 9, 11에 배포해 응답을 확인했고, Tomcat 9에서 두 웹앱의 같은 이름 풀이 구분되는 것을 확인했습니다.
- Chrome(Java 8): 재시작 표시, 2,001행 표, 풀 선택, 날짜별 조회, CSV, 저장 실패 안내를 확인했습니다.
- 확인하지 않은 것: Java 7, 로그인을 켠 상태의 화면, 실제 Tomcat에서 최대값을 모르는 풀이 있는 경우.

## v0.5.0 (2026-12-17)

화면에 보여 주는 정보를 늘린 버전입니다. 이전 버전에서 올릴 때 기존 `conf/`, `data/`, `logs/`는 그대로 쓸 수 있고 저장 형식은 바뀌지 않았습니다. `jmon.war`는 3.00 그대로입니다.

### Added
- 목록 화면: 현재 상태가 이어진 시간(`For`), 인증서 남은 일수(`Certificate`, https URL 대상), 상태를 정하는 옵션(`Rules`)이 열로 생겼습니다. `Rules`에는 `busy 80%`, `expect "..."`, `up on status 301/302`, `certificate warning 30 days`, `certificate not verified`처럼 그 대상에 적용되는 옵션만 나옵니다.
- 인스턴스 화면: 맨 위에 최신 값 타일을 보여 줍니다. Tomcat은 스레드, 힙, 프로세스 CPU, 시스템 CPU, 세션, DB 커넥션, 가동 시간, 응답시간, Apache는 작업자, 초당 요청 수, 초당 트래픽, 요청당 평균 시간, CPU, 서버 부하, 가동 시간, Nginx와 URL도 각자 값이 나옵니다. 값이 없는 타일은 숨깁니다. 상태 옆에 이어진 시간이, 그 아래에 상태를 정하는 옵션이 한 줄로 나옵니다.
- System 화면(`/dashboard/system`): moana-lite의 버전, 시작 시각, 실행 시간, Java, 기본 점검 주기, 대상 수와 상태별 개수, `list.conf`에서 무시된 줄과 모르는 옵션을 보여 줍니다. 문제가 있으면 모든 화면 머리글에 `list.conf: N problems`가 나오고 누르면 이 화면으로 갑니다.
- 이전 `jmon.war`(3.00 미만)를 쓰는 Tomcat 대상은 목록 아래, 인스턴스 화면, System 화면에 교체 안내가 나옵니다. 마지막 응답에 3.00의 값이 있었는지로 판단하며, Down인 대상에는 나오지 않습니다.
- 상태 응답(`/dashboard/state`)에 `started`, `java`, `intervalSec`, `listNotes`, 대상별 `rules`, Tomcat 대상의 `figures`가 추가되었습니다.

### Fixed
- 응답시간 파일의 줄 하나가 중간에 잘려 있으면 그 파일의 나머지 줄이 모두 빠지던 문제를 고쳤습니다. 이제 잘린 줄만 건너뜁니다.

### Changed
- 내부 정리: 저장된 값의 순서를 아는 코드를 한 곳(`PerfFormat`)으로 모으고, 파일에 줄을 붙이거나 읽는 코드, 로그 클래스, 이벤트 목록, 화면 서블릿의 중복을 줄였습니다. 저장되는 파일과 화면의 값은 이전 버전과 같습니다(같은 입력으로 이전 jar와 비교했고, 위의 잘린 줄 처리만 다릅니다).

### Tested
- `tests/verify.py`(41개 검사): Java 8 (Temurin 8), 17, 21, 25에서 모두 통과했습니다. 이전 v0.4.0 jar로는 같은 검사 중 3개가 실패합니다(인스턴스 화면의 값 이름, 잘린 응답시간 줄, 콘솔의 스택 트레이스).
- Java 6 (Zulu 6, Docker): 새 상태 필드와 System, 목록, 인스턴스 화면이 열리고 스택 트레이스가 없음을 확인했습니다.
- Chrome(Java 8): 목록, Tomcat(jmon 3.00과 이전 `jmon.war`), Apache, Nginx, URL 인스턴스 화면과 System 화면을 열어 값, 안내 문구, 배지를 확인했고 콘솔 오류가 없습니다.
- 확인하지 않은 것: `Certificate` 열을 https 대상으로 브라우저에서 확인하지 않았고(상태 응답의 값은 `tests/verify.py`가 확인), Java 7에서는 이 버전을 다시 실행하지 않았으며, 로그인을 켠 상태의 화면은 이 버전에서 다시 확인하지 않았습니다.

## v0.4.0 (2026-12-15)

수집하는 값과 화면을 넓힌 버전입니다. Tomcat용 `jmon.war`를 새로 만들었고, Apache HTTP Server와 Nginx는 이미 받던 응답에서 더 많은 값을 읽습니다. 이전 버전에서 올릴 때 기존 `conf/`, `data/`, `logs/`는 그대로 쓸 수 있습니다. Tomcat의 새 값을 보려면 대상 Tomcat의 `jmon.war`도 바꿔 배포합니다.

### Added
- `jmon.war` 3.00: 서블릿 클래스가 아니라 JSP 하나로 다시 만들었습니다. 같은 파일이 Tomcat 7, 8.5, 9(`javax.servlet`)와 Tomcat 10.1, 11(`jakarta.servlet`)에서 동작합니다. 소스는 소스 저장소의 `jmon/`에 있고 빌드하면 `dist/jmon.war`가 됩니다.
  - 수집 값 추가: 프로세스 CPU, 시스템 CPU, 시스템 부하, GC 횟수와 시간, 세션 수, JVM 스레드 수, 처리 중인 커넥터 스레드 수, Non-heap, 가동 시간, DB 커넥션 사용 수와 최대 수.
  - `/jmon/?d=i`: OS 이름, 버전, 아키텍처, 프로세서 수, Java 버전, Tomcat 버전을 JSON으로 돌려줍니다. 목록 화면의 OS Info 탭과 인스턴스 화면의 Info 탭이 이 값으로 채워집니다.
  - 커넥션 풀: Tomcat 기본 풀(DBCP)과 tomcat-jdbc 풀을 모두 읽습니다. 엔진 이름이 `Catalina`가 아니어도 읽습니다.
  - 이전 화면(`?d=simple`, `?d=simple&c=iwms`, `?d=full`, `?d=full&s=y`, `?d=info`)은 그대로 있습니다. `?d=info`의 DataSource 표에 풀 이름, 사용 수, 최대 수, 드라이버가 나옵니다.
- Tomcat 인스턴스 화면: 스레드 사용률, 힙 사용률, 프로세스 CPU, 시스템 CPU, 분당 GC 횟수, 초당 GC 시간, 세션 수, JVM 스레드 수, Non-heap, DB 커넥션 사용 수와 사용률 차트.
- Apache HTTP Server: 상태 페이지에서 Total Duration, Server uptime, CPU load, Server load, Server MPM, Restart Time과 event MPM의 연결 표(전체, 쓰는 중, keep-alive, 닫는 중)를 읽습니다. 인스턴스 화면에 작업자 사용률, 초당 요청 수, 초당 트래픽, 요청당 평균 처리 시간, CPU, 서버 부하, 연결 수 차트가 생겼습니다.
- Nginx 인스턴스 화면: 초당 요청 수, 초당 연결 수, 점검 사이에 끊긴 연결 수(`accepts - handled`의 증가), Reading, Writing, Waiting 차트.
- 서버 재시작 표시: 누적 값이나 가동 시간이 줄어들면 재시작으로 보고, 인스턴스 화면 아래에 그 시각을 알려 줍니다(Tomcat은 `jmon.war` 3.00 필요). 재시작을 사이에 둔 구간은 증감을 계산하지 않습니다.
- 인스턴스 화면의 Info 탭: Apache는 서버 버전, MPM, 재시작 시각, 가동 시간, Tomcat은 OS와 Java, HTTPS URL은 인증서 만료일과 남은 날짜를 보여 줍니다.
- `list.conf` 옵션
  - `busy=<퍼센트>` (`was`, `httpd`): 처리 중인 스레드나 작업자의 비율이 이 값 이상이면 느림(S)으로 표시하고 `Busy 90% (9/10 workers) >= 80%`처럼 알립니다.
  - `expect=<문자열>` (`url`): 응답 내용에 이 문자열이 없으면 Down으로 표시합니다(`Expected text not found (...)`). 응답의 처음 1MB를 `Content-Type`의 문자셋(없으면 UTF-8)으로 읽어 확인합니다.
  - `status=<코드>` (`url`): 정상으로 볼 HTTP 상태를 `/`로 구분해 줍니다(예: `status=200/302`, `status=401`). 300번대를 쓰면 리다이렉트를 따라가지 않고 그 응답을 확인합니다. 목록에 없는 상태가 오면 `Unexpected status 200 (OK)`로 Down입니다.
  - `certDays=<일>` (`url`, `https`): 인증서 만료까지 이 일수 이하로 남으면 느림(S)으로 표시하고 `Certificate expires in 9 days (2026-12-25) <= 30 days`처럼 알립니다.
- 모르는 옵션(예: `slwo=5`)을 시작할 때 `conf/list.conf:<줄 번호> unknown option is ignored (...)`로 알립니다. 이전에는 아무 말 없이 무시했습니다.

### Changed
- httpd 인스턴스 화면의 "Requests per check", "Traffic per check" 차트를 "Requests per second", "Traffic per second"로 바꿨습니다. 점검 주기가 다른 대상끼리 비교할 수 있습니다.
- `list.conf`에서 옵션은 여섯 번째 필드부터 줄 끝까지입니다. `expect=` 값에 콜론을 쓸 수 있게 하려는 것이며, 이전에는 일곱 번째 필드부터 버렸습니다.
- 이전 `jmon.war`(2.01)는 `?d=i` 요청에 수집 값을 그대로 돌려주어 인스턴스 화면의 OS info 탭에 `mm`, `tt` 같은 값이 나왔습니다. 이제 OS 정보가 아닌 응답은 정보로 쓰지 않습니다.
- 저장 형식: httpd와 Tomcat의 줄 끝에 값이 더 붙습니다. 이전 줄과 새 줄을 함께 읽을 수 있고, 이전 버전의 moana-lite도 새 파일을 읽습니다.

### Compatibility
- moana-lite 0.4.0은 이전 `jmon.war`(2.01)와도 동작합니다. 이때 Tomcat의 새 값과 OS 정보는 나오지 않습니다.
- `jmon.war` 3.00은 이전 moana-lite와도 동작합니다(이전 값은 같은 이름으로 그대로 보냅니다).
- `jmon.war` 3.00은 Tomcat의 JSP 기능(Jasper)을 씁니다. JSP를 꺼 둔 Tomcat에서는 동작하지 않습니다.
- `jmon`의 `/jmon/?d=info`와 `/jmon/?d=full&s=y`는 이전처럼 시스템 속성과 스레드 스택을 누구에게나 보여 줍니다. moana-lite 서버에서만 접근하도록 Tomcat에서 막으십시오.

### Tested
- `tests/verify.py`(32개 검사): Java 8 (Temurin 8), 17, 21, 25에서 모두 통과했습니다. 새 값의 저장, Info, `busy=`, `expect=`, `status=`, `certDays=`(10일 뒤 만료되는 자체 서명 인증서의 HTTPS 서버), 모르는 옵션 안내를 포함합니다.
- Java 6 (Zulu 6), 7 (OpenJDK 7u211 JRE), 둘 다 Docker: 새 값의 저장, Info, `busy=`, `expect=`, `status=`, 모르는 옵션 안내, Overview와 인스턴스, 목록 화면 열림을 확인했습니다.
- `jmon.war` 3.00을 실제 Tomcat에 배포해 수집용 JSON, `?d=i`, `?d=simple`, `?d=simple&c=iwms`, `?d=full`, `?d=full&s=y`, `?d=info`를 모두 확인했습니다: Tomcat 7.0.94(Java 7), 7.0.109(Java 8), 8.5.100(Java 8과 Java 21), 9.0.125(Java 25), 10.1.63(Java 25), 11.0.30(Java 25).
- 커넥션 풀: Tomcat 7, 9, 10.1에 DBCP 풀과 tomcat-jdbc 풀을 하나씩 정의해 이름과 최대 수(33, 44)가 읽히는 것을 확인했습니다.
- 실제 서버에 moana-lite를 연결해(Java 8) Tomcat 7, 9, 10.1, 11, Apache 2.4.71 event MPM, Nginx의 인스턴스 화면을 Chrome으로 확인했습니다. 차트와 Info 탭이 나오고 콘솔 오류가 없으며, Apache와 Tomcat을 재시작하면 재시작 시각이 표시됩니다.

### Not tested
- 커넥션 풀의 사용 수는 0인 상태만 확인했습니다(테스트 환경에 DB가 없어 연결을 맺지 못했습니다).
- 세션 수는 0인 상태만 확인했습니다.
- 목록 화면의 OS Info 탭은 브라우저로 보지 않았습니다(같은 값을 쓰는 인스턴스 화면의 Info 탭은 확인했습니다).
- `expect=`의 문자셋 처리는 UTF-8 응답으로만 확인했습니다.
- `certDays=`와 HTTPS 인증서 만료일은 Java 6, 7에서 확인하지 않았습니다.
- Tomcat 8.0과 Java 6으로 도는 Tomcat에는 `jmon.war`를 배포해 보지 않았습니다.
- Apache 2.2의 상태 페이지에서 새 값이 어떻게 나오는지는 확인하지 않았습니다(없는 값은 차트가 나오지 않습니다).
- 로그인과 모든 대시보드 화면의 전체 점검은 이 버전에서 다시 하지 않았습니다(v0.3.5에서 확인).

## v0.3.7 (2026-12-15)

수집한 응답을 읽는 부분을 고친 버전입니다. 실제 Apache 2.4.71(event, worker, prefork MPM), Nginx, Tomcat 9, 10.1, 11의 응답으로 확인하며 찾은 문제입니다. 이전 버전에서 jar만 바꾸면 됩니다.

### Fixed
- httpd: `Total accesses`가 2,147,483,647을 넘으면 `java.lang.NumberFormatException`으로 대상이 Down이 되던 문제를 고쳤습니다.
- nginx: `accepts`, `handled`, `requests` 중 하나가 2,147,483,647을 넘으면 `ParseError (java.lang.NumberFormatException ...)`로 대상이 Down이 되던 문제를 고쳤습니다.
- httpd, event MPM(Apache 2.4의 기본값): 스코어보드 앞에 표가 있는 형식을 읽지 못해 작업자 상태별 수가 모두 0이던 문제를 고쳤습니다.
- httpd, worker MPM: 스코어보드의 끝을 찾지 못해 페이지의 나머지 글자까지 세던 문제를 고쳤습니다. 대기 74개인 서버가 101개로 나오고, 0이어야 할 상태가 26, 9, 343처럼 나왔습니다. prefork MPM은 이전에도 맞았습니다.

### Changed
- 응답한 대상은 값을 읽지 못해도 Down으로 표시하지 않습니다. 상태는 Up(O)으로 두고 메시지에 `OK, figures not read: <이유>`를 보여 주며, 같은 내용을 콘솔에 대상마다 한 번 출력합니다. 이 점검의 값은 저장하지 않고 응답시간만 저장합니다. 해당하는 경우는 다음과 같습니다.
  - httpd, nginx: 응답에 상태 값이 없음(주소가 상태 페이지가 아닌 경우 등). 이전에는 httpd는 값이 빈 채 정상으로, nginx는 `ParseError (java.lang.NullPointerException)`로 Down이 되어 서로 달랐습니다.
  - httpd, nginx: 숫자로 읽을 수 없는 줄이 있음.
  - Tomcat: `jmon` 응답에 `mm`, `mu`, `tt`, `ta` 중 빠진 값이 있음. 이전에는 `ParseError (java.lang.NumberFormatException: For input string: "null")`로 Down이 되었습니다.
- Tomcat 대상의 응답이 JSON이 아니면 이전처럼 Down입니다(`InvalidResponse (not JSON)`).

### Docs
- 지원 대상을 "Tomcat 7, 8, 9"로 고쳤습니다. `jmon.war`는 `javax.servlet`용이라 Tomcat 10.1과 11에서는 배포는 되지만 `/jmon/`이 404로 응답합니다(Tomcat 9.0은 정상).

### Tested
- Java 8 (Temurin 8), 17, 21, 25: `tests/verify.py`(22개 검사). 실제 Apache 2.4.71의 event, worker, prefork MPM과 Nginx에서 받은 상태 페이지(`tests/fixtures/`)를 쓰고, 스코어보드 값은 저장된 값과 페이지에서 직접 센 값을 비교합니다. 이전 v0.3.6 jar로는 같은 검사 중 7개가 실패합니다.
- Java 6 (Zulu 6), 7 (OpenJDK 7u211 JRE), 둘 다 Docker: 같은 응답으로 상태와 저장된 값(스코어보드, 2,147,483,647을 넘는 누적 값, 값을 읽지 못한 대상의 메시지), Overview 화면 열림을 확인했습니다.
- 실제 서버(Docker, Java 8): Apache 2.4.71 event, worker, prefork MPM, Nginx, Tomcat 9.0에 연결해 저장된 값이 각 서버의 상태 페이지와 맞는지 확인했습니다(event 대기 74, 처리 중 1, 빈 자리 325).

### Not tested
- 2,147,483,647을 넘는 누적 값과 값이 빠진 `jmon` 응답은 흉내 낸 응답으로 확인했습니다(실제 서버에서 그 값에 이르게 하지는 않았습니다).
- Apache 2.2와 Tomcat 7, 8에는 이 버전에서 연결해 보지 않았습니다.
- 로그인과 모든 대시보드 화면의 전체 점검은 이 버전에서 다시 하지 않았습니다(v0.3.5에서 확인).

## v0.3.6 (2026-12-15)

httpd 점검의 버그를 고친 버전입니다. 이전 버전에서 jar만 바꾸면 됩니다.

### Fixed
- httpd: Apache 2.4.4x의 `server-status`는 작업 수 줄에 `0 workers gracefully restarting` 항목이 더 들어갑니다(`1 requests currently being processed, 0 workers gracefully restarting, 147 idle workers`). 이 형식을 읽지 못해 `java.lang.NumberFormatException: For input string: "0 workers gracefully restarting, 147"`로 대상이 Down이 되던 문제를 고쳤습니다. 이제 처리 중인 요청 수와 대기 작업자 수를 각 문구 바로 앞의 숫자로 읽으므로 이전 형식과 새 형식을 모두 읽습니다.

### Tested
- Java 8 (Temurin 8), 17, 21, 25: `tests/verify.py`(14개 검사, Apache 2.4.4x 형식의 httpd 대상 포함). 이전 v0.3.5 jar로는 같은 검사에서 위 오류로 실패합니다.
- Java 6 (Zulu 6), 7 (OpenJDK 7u211 JRE), 둘 다 Docker: 같은 형식(`Total Duration`이 붙은 `Total Traffic` 줄 포함)의 httpd 대상이 정상(O)입니다.
- 읽은 값: 새 형식에서 처리 중 1, 전체 148, 이전 형식에서 처리 중 2, 전체 10.

### Not tested
- 실제 Apache 2.4.4x 서버에는 연결해 보지 않았습니다. 보고된 화면의 응답 형식을 흉내 낸 테스트 서버로 확인했습니다.

## v0.3.5 (2026-12-14)

설정 오류 안내, 점검 시작과 주기, Overview 표시를 고친 버전입니다. 이전 버전에서 올릴 때 기존 `conf/`, `data/`, `logs/`는 그대로 쓸 수 있고, 아래 Changed의 동작 변화만 확인하면 됩니다.

### Added
- 시작할 때 `[ Files ]`에 `moana.conf`, `data`, `list.conf`, `logs`의 절대 경로를 출력합니다. `-Dmoana.home`이 실행한 폴더와 다르면 `list.conf`와 `logs/`는 실행한 폴더 기준이라는 NOTE도 출력합니다.
- `list.conf` 안내: 필드가 5개 미만인 줄과 알 수 없는 종류(예: `NGNIX`)의 줄을 `conf/list.conf:<줄 번호> is ignored (...)`로 알립니다. 읽은 대상 수를 `N target(s) loaded (was .., httpd/nginx .., url ..), M line(s) ignored.`로 출력하고, 대상이 하나도 없으면 안내합니다.
- Overview: 실시간 연결이 끊기면 차트 선을 끊고 "Live connection lost. Last reading at ..."로 마지막 수신 시각을 보여줍니다. 연결이 돌아와 새 측정값이 오면 선이 다시 이어집니다.

### Changed
- 점검 주기 최소 3초: `list.conf`의 `interval=`에도 `interval.sec`와 같은 3초 하한을 적용합니다. 이전에는 `interval=0`이 그대로 적용되어 점검이 끝나자마자 다음 요청을 보냈습니다. 올린 줄은 시작할 때 줄 번호와 함께 알립니다(`moana.conf`의 `interval.sec`도 같습니다).
- 알 수 없는 종류의 줄: 이전에는 토폴로지에만 올라가고 점검은 시작되지 않았습니다. 이제 읽지 않고 안내합니다.
- 시작: 대상을 5초 간격으로 하나씩 시작하지 않고, 첫 점검을 최대 5개까지 동시에 하며 하나가 끝나면 다음 대상을 시작합니다. 이전에는 대상이 100개면 마지막 대상의 첫 점검이 첫 번째보다 8분 15초 이상 늦었습니다. 이제 응답이 정상이면 1~2초(Java 6, 7 Docker 에뮬레이션에서 약 6초), 응답 없는 대상이 섞여도 몇 초에서 십여 초 안에 모든 대상의 첫 점검이 끝납니다.
- 점검 주기 분산: 모든 대상이 거의 동시에 시작하므로, 각 대상의 첫 대기에만 점검 주기의 0에서 20퍼센트를 무작위로 더해 이후 점검이 한꺼번에 몰리지 않게 합니다. 점검 시각이 정확히 주기의 배수로 맞춰지지는 않습니다.
- Overview 가동률: `(점검한 대상 - Down) / 점검한 대상`으로 계산합니다. 이전에는 아직 점검하지 않은 대상도 전체에 포함해, 대상 10개 중 첫 번째만 점검했고 Down이면 90%로 보였습니다(이제 0%). 모든 대상을 점검한 뒤에는 이전과 같습니다. 점검한 대상이 없으면 이전처럼 대기 상태입니다.

### Tested
- Java 6 (Zulu 6, Docker amd64 에뮬레이션), 7 (OpenJDK 7u211 JRE와 Zulu 7 JDK, Docker), 8 (Temurin 8), 17 (OpenJDK 17.0.17): 모든 대시보드 화면(17개 주소), 수집(정상, 느림, HTTP 500, 응답 없음, Tomcat, httpd, nginx), `mon.log` 기록, 로그인, 로그인 차단(5번 실패 뒤 429, 막힌 동안 올바른 비밀번호도 429), 로그아웃 뒤 이전 쿠키 거부가 동작합니다.
- Java 8, 17, 21, 25: 수집, 점검 주기 최소 3초, `list.conf` 안내와 요약, 시작할 때의 파일 경로 출력을 `tests/verify.py`(13개 검사)로 확인했습니다.
- 첫 점검: 대상 1, 5, 6, 50, 100개, 응답 없는 대상 10개와 HTTP 500 5개가 섞인 100개, 응답 없는 대상 30개, 접속 시간 초과 12개와 정상 5개가 섞인 경우.
- Overview (Chrome, Java 8): 서버를 두 번 껐다 켜며 차트 선 끊김, 마지막 수신 시각 문구, 재연결 뒤 선 재개, 콘솔 오류 없음을 확인했습니다. 가동률은 대상 10개 중 1개만 점검되어 Down이면 0%, 모두 점검되어 1개가 Down이면 90%입니다.

### Not tested
- Java 6, 7은 Docker(amd64 에뮬레이션)에서만 실행했고 실제 장비에서는 확인하지 않았습니다.
- Overview의 연결 끊김 표시와 가동률 화면은 Java 8의 Chrome에서만 확인했습니다(브라우저 쪽 코드라 Java 버전과 무관합니다).
- Java 21, 25에서 로그인과 모든 대시보드 화면은 이 버전에서 확인하지 않았습니다(`tests/verify.py`만 실행).
- HTTPS 대상(`https`, `insecure`)은 이 버전에서 다시 확인하지 않았습니다(코드 변경 없음).

## v0.3.4 (2026-12-04)

제품 이름이 moana-lite로 바뀐 데 맞춰 기본 모니터링 이름을 바꾼 버전입니다.

### Changed
- `mon.name`을 설정하지 않으면 `MOANA` 대신 `moana-lite`를 씁니다. 함께 배포하는 `conf/moana.conf`의 `mon.name`도 `moana-lite`로 바꿨습니다. 이미 `mon.name`을 설정해 쓰고 있다면 바뀌지 않습니다.

### Tested
- Java 6 (Zulu 6), 7 (Zulu 7), 8 (Temurin 8), 17 (OpenJDK 17.0.17): `mon.name`이 있을 때와 없을 때 모두 콘솔의 `Monitoring Name`과 `/dashboard/state`의 `name`이 `moana-lite`이고, Overview 화면이 열립니다.

### Not tested
- 수집, 로그인, 로그인 차단은 이 버전에서 다시 확인하지 않았습니다(코드 변경은 기본 이름 하나뿐).

## v0.3.3 (2026-12-01)

로그인 보호와 로그 파일, 설정 오류 안내를 고친 버전입니다.

### Added
- 대시보드에 로그인이 없고 모든 인터페이스(또는 이 서버가 아닌 주소)에서 접속을 받는 상태로 시작하면, 시작할 때 경고를 출력합니다. 경고만 출력하고 동작은 바뀌지 않습니다. `-i 127.0.0.1`이나 `auth.user`, `auth.password`를 설정하면 나오지 않습니다.

### Changed
- 로그인 실패: 이전에는 실패한 로그인이 1초씩 서버 스레드를 붙잡아 잘못된 로그인이 많이 오면 서버가 느려질 수 있었습니다. 이제 같은 주소에서 5분 안에 5번 실패하면 그 주소를 5분 동안 막고(HTTP 429, `Retry-After`) 기다리지 않습니다. 막힌 동안에는 비밀번호가 맞아도 들어갈 수 없고, 성공하면 실패 횟수가 지워집니다. 프록시 뒤에서는 모든 사용자가 프록시 주소로 보이므로 한 사람의 반복 실패가 모두를 막을 수 있습니다.
- 로그 파일: `logs/mon.log`에 점검 결과가 한 줄씩 기록됩니다. 이전에는 모든 줄이 `logs/interface.log`로 가고 `mon.log`와 `counter.log`는 항상 비어 있었습니다. 이제 `counter.log`와 `interface.log`에는 `-d -dl 3`일 때만 각각 집계와 인터페이스 디버그 줄이 기록됩니다. 점검 결과를 `interface.log`에서 읽던 도구가 있다면 `mon.log`를 읽도록 바꿔야 합니다.
- `mon.name`을 설정하지 않으면 `MOANA`를 씁니다(이전에는 `null`이 표시됨).

### Fixed
- httpd 누적 트래픽: 스코어보드가 빈 응답에서 읽지 못하던 문제, 5kB 미만(`523 B`처럼 B 단위)을 읽지 못하던 문제를 고쳤고 TB 단위도 읽습니다.
- `moana.conf`: 숫자여야 하는 값이 숫자가 아니면(예: `console.uri.max.length=abc`) 스택트레이스 대신 어떤 키가 문제인지 알리고 종료합니다. 파일을 읽지 못하면 CLASSPATH 안내 대신 시도한 경로를 알립니다.
- 로그 파일을 열지 못해도 NullPointerException이 나지 않습니다.

### Tested
- Java 6 (Zulu 1.6.0_119), 7 (OpenJDK 1.7.0_201 JRE), 8 (Temurin), 17 (OpenJDK 17.0.17): 로그인, 모든 대시보드 화면, 수집(정상, 느림, 장애 판정), 로그인 차단(5번 실패 뒤 429, 막힌 동안 올바른 비밀번호도 429), `mon.log` 기록이 동작합니다. HTTPS 대상은 Java 7, 8, 17에서 `insecure`로 정상이고, Java 6에서는 TLS 1.1 이상이 필요해 실패합니다(이전과 같음).
- 시작 경고(경고가 나오는 경우와 나오지 않는 경우 5가지), 서로 다른 두 주소에서의 로그인 차단과 400개 동시 요청, httpd 트래픽(kB, B, GB, TB, 빈 스코어보드, 2GB 초과), 설정 오류 메시지, 각 로그 파일 내용을 직접 확인했습니다.

### Not tested
- Java 25에서 이 버전의 실행(v0.2.7에서는 확인)
- 로그인 차단이 5분 뒤에 풀리는 동작(시간이 걸려 확인하지 않음)

## v0.3.2 (2026-12-01)

안정성을 높이는 수정 버전입니다. 기능과 화면은 바뀌지 않았습니다.

### Fixed
- 점검 중 예상하지 못한 오류가 나도 그 대상의 점검이 멈추지 않습니다. 이전에는 점검이 조용히 멈추고 마지막 결과가 그대로 남아 정상으로 보였습니다. 이제 대상이 `X (InternalError ...)`로 표시되고 다음 점검에서 다시 시도합니다. 같은 오류의 스택트레이스는 대상마다 처음 한 번만 출력합니다.
- 여러 점검 스레드가 같은 집계를 동시에 갱신하다 집계 스레드가 멈출 수 있던 문제
- `/dashboard/data`: 종료일이 시작일보다 앞서면 500 대신 400을 돌려줍니다. 기간이 366일을 넘어도 400입니다(아주 긴 기간을 요청해 서버를 멈출 수 있었습니다).
- `list.conf`: 읽을 수 없는 줄(포트가 숫자가 아님 등)이 있으면 그 아래 대상이 모두 로드되지 않던 문제. 이제 그 줄만 `conf/list.conf:3 is ignored (...)`처럼 줄 번호와 함께 알리고 건너뜁니다. 파일이 없으면 경로와 함께 알립니다.
- 성능 데이터 파일에서 잘린 줄이나 깨진 줄 하나 때문에 그 뒤 데이터가 조회되지 않던 문제. 그 줄만 건너뜁니다.

### Changed
- 데이터를 조회할 때마다 콘솔에 찍던 경로와 날짜 출력을 `-d`와 `-dl 2` 또는 `-dl 3`을 줄 때만 출력합니다.

### Tested
- Java 6 (Zulu 1.6.0_119), 7 (OpenJDK 1.7.0_201 JRE), 8 (Temurin), 17 (OpenJDK 17.0.17): 로그인, 모든 대시보드 화면과 데이터 요청, 수집(정상, 느림, 장애 판정), 새 400 응답이 동작합니다. HTTPS 대상은 Java 7, 8, 17에서 `insecure`로 정상이고, Java 6에서는 TLS 1.1 이상이 필요해 실패합니다(이전과 같음).
- 이전 버전에서 문제를 재현하고 새 버전에서 고쳐진 것을 확인했습니다: 잘못된 `list.conf` 줄, 깨진 성능 데이터 줄, 종료일이 앞선 요청, 점검 중 예외(`console.uri.max.length=-1`).

### Not tested
- Java 25에서 이 버전의 실행(v0.2.7에서는 확인)
- 여러 점검 스레드가 동시에 집계를 갱신할 때의 충돌(재현하기 어려워 코드로만 확인)

## v0.3.1 (2026-12-01)

점검 주기 설정과 Overview 화면 기능을 추가하고, 목록과 이벤트 화면을 보완한 버전입니다.

### Added
- `moana.conf`의 `interval.sec`: `list.conf`에서 `interval=`을 주지 않은 대상의 점검 주기(초)입니다. 기본은 60이고, 3보다 작게 주면 3으로 올립니다.
- 디버그 로그(`-d`): `-dl 1`에서 `interval.sec` 값, 점검 주기, 웹 화면 준비 단계를 보여 주고, `-dl 2`에서 Java 시스템 속성 전체를 보여 줍니다.
- httpd 인스턴스 화면: 누적 Total Access와 Total Traffic 차트(기존의 점검마다 증감 차트는 그대로)
- 응답시간 산점도(Overview, response): PNG, JPEG로 저장하는 버튼
- 응답시간 산점도: 범례를 눌러 WEB, APP, URL 계열을 켜고 끄며, 계열마다 점 개수를 보여 줍니다.
- 목록 화면: Read timeout 열
- 목록(25, 50, 75, 전체), 이벤트와 장애(50, 100, 200, 전체) 화면의 페이지 나누기. 필터와 정렬을 적용한 뒤 나누고, 필터나 정렬을 바꾸면 1쪽으로 돌아갑니다.
- `/dashboard/state`에 대상별 `readTimeout`
- Overview: 가동률 게이지(Web, App, URL). 구간(70, 95 기준)을 색으로 나누고 가운데에 퍼센트를 보여 줍니다.
- Overview: 1초마다 갱신하는 실시간 차트(활성 요청, 활성 스레드, URL 평균 응답)와 최대치를 보여 주는 점선, 대상 종류별 장애 수 추이 차트.
- Overview 산점도: Y축을 0에서 10,000ms로 고정하고(범위는 `Y axis` 버튼으로 바꿈), 그보다 느린 점은 위쪽 가장자리에 삼각형으로 표시합니다. 느릴수록 진하게 그리고, 범례를 끌어 그리는 순서를 바꿀 수 있습니다(Alt와 방향키도 됨).
- Overview 산점도: 마우스로 끌어 점을 선택하면 선택한 점 개수와 목록을 보여 주고, 브라우저 콘솔에도 기록합니다. 선택은 마우스 전용이고 클릭하면 해제됩니다.
- 목록 화면: OS Info 탭(OS 이름, 버전, 아키텍처, 프로세서 수). 값은 Tomcat(WAS)만 있고 나머지는 비어 있습니다.
- Overview 이벤트 콘솔: 시간을 날짜까지 보여 주고, 행을 누르면 인스턴스 화면을 새 창으로 엽니다.

### Changed
- `/dashboard/event`: `k`가 없거나 `all`이면 전체 이벤트, 그 밖의 값은 모두 장애 목록입니다. 이전에는 `k=problem`만 장애 목록이었습니다.
- 목록 화면의 Status 표에서 OS, CPUs 열을 OS Info 탭으로 옮겼습니다.

### Fixed
- httpd 누적 트래픽(`Total Traffic`)이 2GB를 넘으면 2147483647에서 멈추던 문제. 값을 실수로 계산한 뒤 정수로 줄이던 것이 원인이었고, 이제 long으로 계산합니다. 이 값이 멈추면 증감(Traffic per check)이 0으로 나왔습니다.

### Tested
- Java 8 (Temurin): 수집, 모든 대시보드 화면, `interval.sec`(7과 1), 새 화면 기능(headless Chrome으로 페이지 나누기, 범례 토글, 저장 링크 생성)
- Java 6 (Zulu 1.6.0_119), 7 (OpenJDK 1.7.0_201 JRE), 17 (OpenJDK 17.0.17): 로그인(잘못된 비밀번호 거부 포함), 모든 대시보드 화면과 데이터 요청, 수집(정상, 느림, 장애 판정)이 동작합니다. HTTPS 대상은 Java 7과 17에서 `insecure`로 정상이고, Java 6에서는 TLS 1.1 이상이 필요해 실패합니다(이전과 같음).

- 새 Overview 기능(게이지, 실시간 차트, Y축 고정, 드래그 선택, Y축 범위 검증)은 headless Chrome으로 동작과 화면(밝은 화면, 어두운 화면, 휴대폰 폭)을 확인했습니다.

### Not tested
- Java 25에서 이 버전의 실행(v0.2.7에서는 확인)
- 실제 브라우저에서 PNG, JPEG 파일이 내려받아지는지, 휴대폰 실기기의 표시와 터치(드래그 선택은 마우스 전용)
- 범례를 끌어 순서를 바꾸는 동작(코드만 있고 자동 조작으로 실행해 보지 못함), 10,000ms를 넘는 실제 응답 데이터에서의 삼각형 표시(Y축 범위를 100으로 줄여 대신 확인)
- Safari, Firefox(Chrome만 확인)

## v0.3.0 (2026-11-30)

### Added
- HTTPS 대상: `list.conf`의 `https` 옵션, 자체 서명이나 사내 인증서를 허용하는 `insecure` 옵션
- 느림 상태: 기준보다 늦게 응답한 대상(`list.conf`의 `slow=<ms>`, 또는 전체에 적용하는 `moana.conf`의 `mon.slow.ms`)을 Slow로 표시하고 장애 목록에 넣습니다. 기본은 꺼져 있습니다.
- 선택 로그인: `moana.conf`에 `auth.user`, `auth.password`를 설정하면 화면, 데이터, 정적 파일, 웹소켓이 `/login`에서 받은 세션 쿠키를 요구합니다.
- `/dashboard/state`가 모든 대상의 현재 상태를 JSON으로 돌려줍니다(`?k=event`, `?k=problem`은 최근 기록).
- `/`로 접속하면 Overview로 이동합니다.

### Changed
- 대시보드를 새로 작성했습니다. PC와 휴대폰이 같은 화면을 쓰고(별도 모바일 화면 삭제), 밝은 화면과 어두운 화면을 지원하며, JavaScript 라이브러리를 쓰지 않습니다(jQuery, Chart.js 등 삭제).
- Overview: 지금 장애이거나 느린 대상을 맨 위에 지속 시간과 함께 보여 주고, 대상마다 타일로 표시하며, 다음 점검을 기다리지 않고 화면을 열자마자 현재 상태를 보여 줍니다.
- 실시간 연결이 끊기면 스스로 다시 연결하고 끊긴 상태를 화면에 표시합니다(이전에는 경고 창이 뜨고 화면이 조용히 멈췄습니다).
- 웹소켓 주소를 화면 주소에서 가져오므로 프록시를 거치거나 모든 인터페이스에서 수신할 때도 실시간 갱신이 동작합니다.
- 인스턴스 화면: 모든 제품이 한 화면을 쓰고, 브라우저 기본 날짜 입력을 쓰며, 차트마다 최소, 평균, 최대를 보여 줍니다.
- 알 수 없는 HTTP 상태 코드는 빈 문자열 대신 `HTTP <코드>`로 표시합니다. URL 점검이 실패하면 `DOWN` 대신 오류 이름을 보여 줍니다.

### Fixed
- 보안: 인스턴스 화면의 시작일과 종료일이 이스케이프 없이 화면에 들어가던 문제(링크를 통한 스크립트 삽입). 요청 값을 HTML에 넣지 않습니다.
- 보안: `/dashboard/data`가 요청의 제품, ID, 날짜를 확인하지 않고 파일 경로에 쓰던 문제. 알려진 인스턴스와 `yyyyMMdd` 날짜만 받습니다.
- 응답 차트를 지우던 "Destory" 버튼을 없앴습니다.

### Tested
- Java 6 (Zulu 1.6.0_119), 7 (OpenJDK 1.7.0_201 JRE), 8 (Temurin), 17 (OpenJDK 17.0.17): 수집, 모든 대시보드 화면, 데이터 요청이 동작합니다. 로그인은 Java 6과 8에서 확인했습니다.
- HTTPS 대상은 Java 7, 8, 17에서 동작합니다. Java 6에서는 서버가 TLS 1.1 이상을 요구하면 실패합니다.

### Not tested
- 이 버전의 Java 25 실행(v0.2.7은 확인)
- 브라우저에서 실시간 연결이 끊겼다가 다시 연결되는 동작

## v0.2.7 (2026-11-30)

### Security
- `-i` 옵션이 수신 주소를 정합니다. 이전에는 `-i 127.0.0.1`을 줘도 모든 인터페이스에서 수신했습니다. `-i`가 없으면 지금도 모든 인터페이스에서 수신합니다.
- 웹소켓 서버가 클라이언트에서 받은 메시지를 연결된 모든 대시보드로 중계하지 않습니다. 이전에는 아무 클라이언트나 다른 사용자의 Overview 화면에 HTML이나 스크립트를 넣을 수 있었습니다. Overview는 웹소켓 데이터를 HTML이 아닌 텍스트(`textContent`)로 표시합니다.

### Fixed
- 한 연결에서 웹소켓 전송이 실패해도 다른 연결의 갱신이 멈추지 않습니다. 실패한 연결은 끊습니다.
- 값 없이 준 옵션(`-p`, `-i`, `-dl`)이 ArrayIndexOutOfBoundsException으로 죽지 않습니다. 값이 없거나 숫자가 아니거나 범위(포트 1~65535)를 벗어나면 오류와 사용법을 출력하고 종료 코드 1로 끝납니다.
- 도움말에 실제로 지원하는 옵션만 나옵니다(`-d`, `-dl` 추가, `-f`, `-mr` 삭제).

## v0.2.6 (2026-11-30)

### Fixed
- `list.conf`에 콜론이 들어간 주석 줄(예: `# type:IP:Port:URI:Name`)이 있으면 NumberFormatException으로 목록 전체를 읽지 못하던 문제. `#`으로 시작하는 줄과 빈 줄은 건너뜁니다.
- 모바일 Overview의 List 링크(`/dashboard/list?product=...`)가 HTTP 500을 돌려주던 문제. 목록 화면이 `p`와 `product`를 모두 받고, 둘 다 없으면 WEB 목록을 보여 줍니다.

### Tested
- Java 7 (OpenJDK 1.7.0_201 JRE): 수집과 대시보드 화면 동작
- Java 5: 지원하지 않음(jar가 Java 6 바이트코드)

## v0.2.5 (2026-11-30)

### Fixed
- `-s` 없이 시작하면 HTTP 서버를 끝없이 기다리던 문제. 서버를 켤 때만 기다리고, Jetty 시작에 실패하면 시작된 것으로 처리하지 않고 오류와 함께 종료합니다. 서버를 끄면 콘솔 전송은 건너뛰고 이벤트 파일은 계속 씁니다.
- httpd, nginx 모니터의 메모리 누수(모든 응답을 쓰지 않는 버퍼에 계속 붙임)
- 전체 이벤트 목록과 장애 목록이 큐 하나를 같이 쓰던 문제(장애가 두 번 나오고, 정상 이벤트가 장애 목록에 나옴). 목록은 복사본으로 돌려줍니다.
- 응답시간 이력: 시와 분을 읽을 때 0을 모두 지우던 문제(10이 1이 되고 00은 예외), 전날 화면이 분 값 대신 10분 칸(`minute / 10`)을 쓰도록 수정
- URL 모니터: HTTP 200 뒤에 읽기가 실패하면 OK가 아니라 오류로 표시합니다.

## v0.2.4 (2026-11-30)

시험하면서 찾은 수집 문제를 고친 버전입니다. 기능, 화면, `list.conf` 형식은 바뀌지 않았습니다.

### Fixed
- `list.conf`의 URI가 비어 있으면 `/server-status`(httpd)나 `/nginx_status`(nginx)를 씁니다. 이전에는 기본값이 적용되지 않아 nginx가 일반 페이지를 돌려주고 수집 스레드가 NullPointerException으로 죽었습니다.
- 대상 서버가 꺼져 있거나 예상과 다른 응답을 줘도 수집 스레드가 죽지 않고 오류(`X (...)`)로 표시합니다.
- JSON을 돌려주지 않는 WAS를 `O (OK)` 대신 `X (InvalidResponse (not JSON))`로 표시합니다.
- 처음 시작할 때(`data/response/time.dat`가 아직 없을 때)의 NullPointerException
- 모니터링하는 WAS가 꺼졌을 때 수집 스레드가 끝나던 문제
- Java 6 호환: `getContentLengthLong()`(Java 7 이상)을 `getContentLength()`로 바꿨습니다.
- JDK의 javac가 있으면 그것으로 JSP를 컴파일합니다(내장 JDT는 Java 8 클래스 파일을 읽지 못함).
- Java 9 이상에서 JSP 화면이 동작합니다. JSP 컴파일 수준을 실행 중인 Java에 맞추고(이전의 고정값 `-source/-target 1.5`는 JDK 17 이상이 거부), 컴파일 클래스패스를 직접 지정하며, JSTL 태그 라이브러리를 클래스패스 탐색 대신 TLD 경로(`/WEB-INF/tld/*.tld`)로 참조합니다.
- 정적 파일과 JSP를 클래스패스에서 읽으므로 Eclipse jar-in-jar 로더가 필요 없습니다.

### Changed
- 모든 라이브러리를 `moana.jar` 하나에 넣었습니다(jar-in-jar 실행 파일이 아님).
- README: `list.conf` 옵션, 요구사항, 테스트한 Java 버전

### Known issues
- Java 6, 7은 아직 확인하지 않았습니다.
- Java 8 이상에서는 JDK가 필요합니다(javac 없는 JRE로는 JSP 화면이 동작하지 않음).

## v0.2.3 (2016-09-24)

최초 배포(실행 파일만)
