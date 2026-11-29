# 🏦 광운뱅크 (Kwangwoon Bank) — 실시간 멀티스레드 금융 거래 시스템

Java TCP/IP 소켓 통신과 멀티스레딩을 기반으로 구현한 실시간 인트라넷 금융 거래 데스크톱 애플리케이션입니다. 여러 클라이언트가 동시에 접속하여 계좌 관리, 입금·출금·타 계좌 송금, 거래 내역 필터링 조회를 실시간으로 처리할 수 있도록 설계했습니다.

---

## 👥 팀 구성 및 역할 분담

- **팀명:** 광운뱅크 (김성현, 김승범, 김정윤, 김정현)
- **담당 역할 (김승범 — 실시간 거래 및 네트워크 통신 모듈):**
  - `NetworkServer.java` / `NetworkClient.java`: TCP/IP 소켓 기반 클라이언트-서버 양방향 통신 구조 설계 및 요청·응답 메시지 프로토콜 구현
  - `RealTimeTransactionProcessor.java`: 다중 사용자 동시 접속 환경에서 멀티스레드 기반 실시간 거래 요청 처리 및 공유 계좌 상태 동기화(`synchronized`) 구현
- **팀원 담당 모듈:**
  - **김정현:** 계좌 개설·수정·삭제 관리 모듈 (`Account.java`, `AccountManager.java`)
  - **김성현:** 입금·출금·타 계좌 송금 금융 거래 처리 모듈 (`Transaction.java`, `TransactionManager.java`)
  - **김정윤:** 날짜별·유형별 거래 내역 조회 및 필터링 모듈 (`TransactionHistory.java`)
  - **통합 UI:** Java Swing 기반 데스크톱 GUI (`LauncherGUI.java`, `FinancialManagementGUI.java`)

---

## 📌 주요 기능

1. **실시간 멀티스레드 소켓 통신 (`NetworkServer`, `NetworkClient`, `RealTimeTransactionProcessor`)**
   - 서버-클라이언트 구조로 다중 사용자 동시 접속 지원
   - 공유 자원(계좌 잔액 및 거래 원장) 접근 시 동기화 처리를 통한 데이터 무결성 보장
2. **계좌 관리 (`Account`, `AccountManager`)**
   - 신규 계좌 개설, 계좌 정보 조회·수정·삭제 및 계좌 ID·비밀번호 인증 제공
3. **입출금 및 계좌 간 실시간 송금 (`Transaction`, `TransactionManager`)**
   - 인증된 계좌의 입금, 출금, 타 계좌 실시간 송금 처리 지원
   - 잔액 부족, 존재하지 않는 계좌, 비밀번호 불일치 등 잘못된 입력에 대한 예외 처리(`Exception`) 적용
4. **거래 내역 조회 및 필터링 (`TransactionHistory`)**
   - Java 컬렉션 프레임워크 및 Stream API를 활용한 날짜별·거래 유형별 내역 정렬 및 조건 필터링
5. **Swing 기반 통합 GUI (`LauncherGUI`, `FinancialManagementGUI`)**
   - 서버/클라이언트 모드 선택 런처(`LauncherGUI`) 및 계좌 관리·거래 관리·거래 내역 탭을 갖춘 대시보드 화면 제공

---

## 🛠️ 기술 스택 및 활용 개념

- **Language & GUI:** Java (JDK 17+), Java Swing
- **Network & Concurrency:** `java.net` (`ServerSocket`, `Socket`), Multi-threading, Thread Synchronization (`synchronized`)
- **Data & Logic:** Java Collections Framework, Stream API, Custom Exception Handling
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
    ├── TransactionHistory.java           # Stream API 기반 거래 내역 조회/필터링
    └── Proposal.md                       # 초기 프로젝트 기획서

---

## 🚀 실행 방법

1. **전체 `.java` 파일 컴파일:**

       javac -encoding UTF-8 *.java

2. **런처 또는 서버 실행:**

       java LauncherGUI

   *(또는 `java NetworkServer` 실행 후 `java FinancialManagementGUI`로 다중 클라이언트 접속 테스트)*
