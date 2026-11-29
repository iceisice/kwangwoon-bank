# 🏦 광운뱅크 (Kwangwoon Bank) — 실시간 멀티스레드 금융 거래 시스템

Java TCP/IP 소켓 통신과 멀티스레딩, Java Swing GUI를 기반으로 구현한 클라이언트-서버 금융 관리 시스템입니다. 파이프(`|`) 구분자 기반 커스텀 텍스트 프로토콜을 통해 다중 클라이언트가 동시에 접속하여 계좌 개설·인증, 입금·출금·타 계좌 송금, 계좌별 거래 내역 조회를 실시간으로 처리할 수 있도록 설계했습니다.

---

## 👥 팀 구성 및 역할 분담

- **팀명:** 광운뱅크 (김성현, 김승범, 김정윤, 김정현)
- **담당 역할 (김승범 — 실시간 거래 및 네트워크 통신 모듈):**
  - `NetworkServer.java` / `NetworkClient.java`: TCP/IP 소켓 기반 클라이언트-서버 양방향 통신 구조 설계 및 파이프(`|`) 구분자·`END_OF_RESPONSE` 종결 토큰 커스텀 프로토콜 구현
  - `RealTimeTransactionProcessor.java`: 멀티스레드 기반 비동기 거래 요청 처리 모듈 구현 및 클라이언트 측 요청 동기화(`synchronized`) 적용
- **팀원 담당 모듈:**
  - **김정현:** 계좌 개설·수정·삭제 관리 모듈 (`Account.java`, `AccountManager.java`)
  - **김성현:** 입금·출금·타 계좌 송금 금융 거래 처리 모듈 (`Transaction.java`, `TransactionManager.java`)
  - **김정윤:** 거래 내역 기록 및 조회 모듈 (`TransactionHistory.java`)
  - **통합 UI:** Java Swing 기반 데스크톱 GUI (`LauncherGUI.java`, `FinancialManagementGUI.java`)

---

## 📌 주요 기능 (실제 구현 기준)

1. **커스텀 TCP/IP 소켓 통신 및 멀티스레드 처리 (`NetworkServer`, `NetworkClient`)**
   - `CREATE`, `DEPOSIT`, `WITHDRAW`, `TRANSFER`, `GET_HISTORY` 명령을 파이프(`|`) 구분자 문자열로 직렬화하여 송수신
   - 다중 행 응답(`GET_HISTORY`)의 수신 완료 시점을 판별하기 위한 `END_OF_RESPONSE` 종결 프로토콜 적용
   - `ServerSocket.accept()` 시 클라이언트마다 독립된 작업 스레드(`Thread`)를 할당하여 동시 요청 병렬 처리 및 `try-with-resources` 기반 스트림 자원 관리
2. **계좌 관리 (`Account`, `AccountManager`)**
   - `HashMap<String, Account>` 기반 신규 계좌 개설, 계좌 정보 조회·수정·삭제 및 계좌 ID·비밀번호 인증 제공
3. **입출금 및 계좌 간 실시간 송금 (`Transaction`, `TransactionManager`)**
   - 인증된 계좌의 입금, 출금, 타 계좌 실시간 송금 처리(출금 계좌 및 입금 계좌 원장 동시 기록)
   - 중복 계좌, 미존재 계좌, 비밀번호 불일치, 잔액 부족 시 `IllegalArgumentException` 예외 발생 및 서버 `ERROR:` 응답 반환
4. **거래 내역 조회 (`TransactionHistory`)**
   - `ArrayList<Transaction>`에 누적된 거래 원장에서 요청 계좌의 입출금·송금 이력을 필터링하여 반환
5. **Swing 기반 통합 GUI (`LauncherGUI`, `FinancialManagementGUI`)**
   - 단일 런처(`LauncherGUI`)에서 서버 모드(백그라운드 스레드)와 클라이언트 모드 전환 실행
   - `계좌 관리`, `거래 관리`, `거래 내역` 3개 탭으로 구성된 대시보드 및 `JOptionPane` 결과·오류 알림 제공

---

## 🛠️ 기술 스택 및 활용 개념

- **Language & GUI:** Java (JDK 17+), Java Swing (`JFrame`, `JTabbedPane`, `GridLayout`, `BorderLayout`)
- **Network & Concurrency:** `java.net` (`ServerSocket`, `Socket`), Multi-threading (`Thread`), `synchronized`, `try-with-resources`
- **Data & Exception:** Java Collections (`HashMap`, `ArrayList`), `IllegalArgumentException` 기반 검증 및 에러 프로토콜
- **IDE:** Visual Studio Code

---

## 📂 파일 구조

    team-project-25/
    ├── LauncherGUI.java                  # 서버 및 클라이언트 실행 런처 GUI
    ├── FinancialManagementGUI.java       # 메인 금융 거래 및 조회 대시보드 GUI
    ├── NetworkServer.java                # 다중 클라이언트 수신 TCP/IP 소켓 서버
    ├── NetworkClient.java                # 서버 연결 및 요청 송수신 TCP/IP 클라이언트
    ├── RealTimeTransactionProcessor.java # 스레드 기반 실시간 거래 처리기
    ├── Account.java                      # 계좌 도메인 모델
    ├── AccountManager.java               # 계좌 생성/수정/삭제 비즈니스 로직
    ├── Transaction.java                  # 거래 도메인 모델
    ├── TransactionManager.java           # 입금/출금/송금 트랜잭션 처리 로직
    ├── TransactionHistory.java           # 거래 내역 기록 및 조회 로직
    └── Proposal.md                       # 초기 프로젝트 기획서

---

## 🚀 실행 방법

1. **전체 `.java` 파일 컴파일:**

       javac -encoding UTF-8 *.java

2. **런처 실행 (단일 실행 파일로 서버·클라이언트 동시 테스트 가능):**

       java LauncherGUI
