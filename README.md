# bbs_m2

Spring MVC와 MyBatis를 기반으로 게시판 및 데이터 접근 구조를 학습한 Java 프로젝트입니다.

## 프로젝트 소개

게시판을 구성하면서 요청 처리, 비즈니스 로직, 데이터 접근 계층을 나누고
Spring의 의존성 주입(DI), AOP와 MyBatis의 SQL 매핑을 실습한 기록입니다.
`BoardWeb` 웹 프로젝트와 별도의 `MybatisProject` 실습 프로젝트를 포함합니다.

## 프로젝트 구성

| 프로젝트 | 내용 |
|---|---|
| [BoardWeb/](BoardWeb/) | Spring MVC 기반 게시판, 서비스·DAO 계층, JSP 화면 |
| [MybatisProject/](MybatisProject/) | MyBatis SQL 매핑 및 SqlSession 기반 데이터 접근 실습 |

### BoardWeb

- 게시글 등록·조회·수정·삭제, 검색 조건 및 목록 처리
- 로그인·로그아웃과 세션 관련 요청 처리
- JDBC, Spring JDBC, MyBatis 방식의 DAO 구현 비교
- AOP 로깅, 예외 처리 및 XML 설정 실습
- 한국어·영어 메시지 리소스, 첨부 파일 및 데이터 변환 관련 코드
- IoC/DI, 다형성 실습 및 JUnit 테스트 코드

### MybatisProject

- 게시판 VO와 DAO
- SqlSession 생성 도우미
- XML 매퍼의 등록·조회·수정·삭제 SQL 구성
- 데이터 접근 실습용 클라이언트

위 항목은 소스와 설정에서 확인한 범위입니다. 모든 코드가 현재 웹 실행 경로에서 사용되거나 정상 동작한다는 뜻은 아닙니다.

## 기술 구조

```text
BoardWeb의 계층 구성 (구조 개요)
  Spring MVC Controller / JSP
          │
      Service / VO
          │
      DAO 구현 및 SQL 매퍼
          │
          H2

MybatisProject: DAO → SqlSession → XML 매퍼 → DB
```

`BoardWeb`에는 여러 DAO 방식이 함께 남아 있습니다. 모든 요청이 위 계층을 동일하게 통과하는지 또는 어떤 DAO가 실제 선택되는지는 실행으로 확인하지 않았습니다.

| 경로 | 역할 |
|---|---|
| [BoardController.java](BoardWeb/src/main/java/com/springbook/view/board/BoardController.java) | 게시판 요청 처리 |
| [board/impl/](BoardWeb/src/main/java/com/springbook/biz/board/impl/) | 서비스 구현 및 여러 DAO 방식 |
| [applicationContext.xml](BoardWeb/src/main/resources/applicationContext.xml) | Spring 빈, AOP 및 관련 설정 |
| [presentation-layer.xml](BoardWeb/src/main/webapp/WEB-INF/config/presentation-layer.xml) | 웹 계층 설정 |
| [board-mapping.xml](BoardWeb/src/main/resources/mappings/board-mapping.xml) | 게시판 SQL 매핑 |
| [H2 DATABASE.sql](BoardWeb/H2%20DATABASE.sql) | USERS, BOARD 테이블 정의 |
| [MybatisProject 매퍼](MybatisProject/src/main/resources/mappings/board-mapping.xml) | 독립적인 MyBatis 실습 |

## 개발 환경

| 항목 | BoardWeb | MybatisProject |
|---|---|---|
| Maven 설정 | [pom.xml](BoardWeb/pom.xml) | [pom.xml](MybatisProject/pom.xml) |
| 프로젝트 버전 | 1.0.0-BUILD-SNAPSHOT | 0.0.1-SNAPSHOT |
| Spring | 4.2.4.RELEASE | 3.2.3.RELEASE |
| Java POM 속성 | 1.6 | 1.6 |
| MyBatis | 3.3.1 | 3.3.1 |
| H2 | 1.4.196 | 1.4.196 |
| 구성 | WAR | Maven / Wrapper |

위 버전은 원본 설정에 기록된 값입니다. `BoardWeb`의 Eclipse facet에는 Java 12가 기록되어 있어 POM의 Java 속성과 차이가 있습니다. 실제 컴파일 환경은 검증되지 않았습니다.

## 검증 범위와 한계

2026-12-12 문서 정리에서는 Java 소스 구조, Maven 설정, JSP, Spring XML과 SQL 매퍼를 정적으로 확인했습니다.
[BoardWeb 테스트 코드](BoardWeb/src/test/java/)와 [MybatisProject 실습 클라이언트](MybatisProject/src/test/java/)가 남아 있으나 실행하지 않았습니다.
Java 빌드, DB 연결, WAR 배포 및 실제 웹 동작도 재검증하지 않았습니다.

오래된 의존성과 DB 설정의 보안·호환성 검토가 필요합니다. 설정값은 이 문서에 옮기지 않았으며, 기존 빌드 산출물과 IDE 작업 자료도 원본 보존을 위해 유지합니다.
현재 운영 가능한 서비스 또는 보안 검증이 완료된 프로젝트로 간주하지 않습니다.

## 관련 프로젝트

[bbs](https://github.com/testkkj/bbs) — JSP와 JDBC로 기본 게시판 기능을 구현한 학습 프로젝트입니다.
학습한 기술의 차이를 비교할 수 있지만 직접적인 소스 이전 관계는 확인되지 않았습니다.

## 이용 조건

별도의 공개 사용 라이선스가 지정되어 있지 않습니다.
