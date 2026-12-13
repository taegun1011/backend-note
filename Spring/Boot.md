## Boot 개요·스타터

### Spring Boot의 목적

### 스타터 의존성(`spring-boot-starter-*`)

### 의존성 버전 관리(`spring-boot-starter-parent`, BOM)

### `@SpringBootApplication`

### 프로젝트 구조

## 자동 설정 원리

### 자동 설정(Auto-Configuration) 개념

### `@EnableAutoConfiguration`

### 조건부 설정(`@Conditional*`)

### `AutoConfiguration.imports`

### 자동 설정 비활성화·재정의

### 자동 설정 리포트(`--debug`)

## 설정 파일

### `application.properties` vs `application.yml`

### `@Value`

### `@ConfigurationProperties`

### 설정 값 검증

## 프로파일

### 프로파일 개념

### 프로파일 활성화 방법

### 프로파일별 설정 파일

### `@Profile`

### 프로파일 그룹

## 설정 외부화

### 설정 우선순위

### 환경 변수

### 커맨드라인 인자

### 외부 설정 파일 위치

### 민감 정보 관리

## 내장 서버

### 내장 Tomcat

### 서버 포트·컨텍스트 경로 설정

### 서버 교체(Jetty, Undertow)

### 스레드 풀 설정

### 서블릿 컨테이너 vs 내장 서버

## 실행 가능 JAR 빌드

### `spring-boot-maven-plugin`

### Fat JAR 구조

### `java -jar` 실행

### JAR vs WAR
