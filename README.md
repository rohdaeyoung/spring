# SPRING

> # 스프링 부트 프로젝트 시작! (학번 :20230987 이름 : 노대영 )
>
> 매 주 수업 내용을 정리하자.

성결대학교 자바웹프로그래밍(2) 실습 저장소

| 항목        | 내용                   |
| ----------- | ---------------------- |
| IDE         | VS Code                |
| 언어 / JDK  | Java 25 (최소 17 이상) |
| 프레임워크  | Spring Boot 4.1.1      |
| 빌드 도구   | Maven                  |
| 템플릿 엔진 | Thymeleaf              |
| 내장 WAS    | Apache Tomcat (8080)   |

실행 : `./mvnw spring-boot:run` → http://localhost:8080

## 주차별 목차

| 주차 | 수업 내용 | 과제 |
| ---- | --------- | ---- |
| 2주차 | [개발 환경 설정 · URL 매핑과 컨트롤러](#2주차-수업-내용) | [URL 매핑과 컨트롤러 추가하기](#2주차-과제) |
| 3주차 | [부트스트랩 포트폴리오 템플릿 적용](#3주차-수업-내용) | [Lighthouse 성능 분석](#3주차-과제) |
| 4주차 | [데이터베이스(MySQL · JPA) 연동](#4주차-수업-내용) | [사용자 정보 수정 및 출력](#4주차-과제) |
| 5주차 | [로그인 · 로그아웃 · 비밀번호 암호화](#5주차-수업-내용) | [remember-me · 비밀번호 확인](#5주차-과제) |
| 6주차 | [권한(ROLE) 관리 · 관리자 페이지](#6주차-수업-내용) | [관리자 보호 · MANAGER 권한](#6주차-과제) |
| 7주차 | [REST API 와 JSON](#7주차-수업-내용) | [회원 검색 API · 오류 처리 모으기](#7주차-과제) |
| 8주차 | 중간고사 (실습 없음) | - |
| 9주차 | [게시판 CRUD · 본인 확인](#9주차-수업-내용) | [조회수 · 내가 쓴 글](#9주차-과제) |
| 10주차 | [페이징 · 검색 · 댓글](#10주차-수업-내용) | [내가 쓴 글 페이징 · 작성자 검색](#10주차-과제) |
| 11주차 | [모집글 · 파일 업로드 · 신청 바구니 · 트랜잭션](#11주차-수업-내용) | [신청 취소 · 삭제 정리](#11주차-과제) |
| 12주차 | [WebSocket 실시간 알림 (남은 자리 · 개인 알림)](#12주차-수업-내용) | [취소 실시간 · 댓글 알림](#12주차-과제) |
| 13주차 | [동시성 제어 + 선착순 신청 (잠금 · UNIQUE)](#13주차-수업-내용) | [잠그는 순서 (교착 상태 없애기)](#13주차-과제) |

---

# 2주차 수업 내용

## 1. 스프링 부트란

### 스프링 프레임워크에서 스프링 부트로

2004년에 나온 스프링 프레임워크는 오픈소스 기반의 대표 웹 프레임워크지만, 모든 설정을 XML로 직접 작성해야 해서 **진입 장벽이 매우 높았다.** 이 문제를 해결하려고 2014년에 등장한 것이 스프링 부트다.

| 구분      | 스프링 프레임워크 (2004) | 스프링 부트 (2014)  |
| --------- | ------------------------ | ------------------- |
| 설정      | XML 기반 수동 설정       | **자동 환경설정**   |
| 진입 장벽 | 매우 높음                | 낮음                |
| 서버      | 외부 WAS 별도 설치       | **WAS 내장**        |
| 빌드      | 수동                     | 자동 빌드 및 리로드 |

스프링 부트는 스프링을 **대체한 것이 아니라 감싼 것**이다. 아래에 스프링이 그대로 있고, 그 위에서 설정을 자동화해 준다.

> **비유** — 스프링이 재료를 하나하나 직접 손질하는 것이라면, 스프링 부트는 재료를 믹서기에 넣고 버튼만 누르는 것이다.

**핵심 정리**

- 스프링 부트의 핵심은 **작은 규모 및 단순 서블릿 관리**
- 자바 언어로 작성되어 **JVM 위에서 실행**된다
- 주요 기능은 **자동 환경설정**, 자동 빌드 및 리로드

### 전자정부 표준 프레임워크 (eGov)

스프링을 기반으로 2010년 이후 공개된, 국내 공공기관 웹 프로젝트의 표준이다. 요구 기술은 **자바, JSP, jQuery, eGov**이며 최근 스프링 부트 지원이 시작되었다.

프레임워크를 쓰는 이유는 다음 8가지로 정리된다.

| 개발 용이성     | 시스템 복잡도 감소    | 이식성          | 품질보증                   |
| --------------- | --------------------- | --------------- | -------------------------- |
| **운영 용이성** | **개발코드의 최소화** | **변경 용이성** | **설계와 코드의 재사용성** |

---

## 2. 개발 환경 설정

### 2-1. VS Code 확장 모듈

직접 검색해서 설치한 뒤 **VS Code를 재시작**해야 적용된다.

| 설치할 확장 팩                 | 자동으로 함께 추가되는 확장                                                                                                         |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Extension Pack for Java**    | Visual Studio IntelliCode, Language Support for Java, Debugger for Java, Maven for Java, Java Test Runner, Project Manager for Java |
| **Spring Boot Extension Pack** | Spring Boot Tools, Spring Initializr Java Support, Spring Boot Dashboard, Cloudfoundry Manifest YML, Concourse CI Pipeline Editor   |

### 2-2. JDK 환경 설정

자바 연동에 문제가 생긴 경우에만 하면 된다.

`파일 → 기본설정 → 설정` → 검색창에 **java home** 입력 → **`settings.json`에서 편집** 클릭 → 경로 **2개**를 직접 추가한다.

```jsonc
// Windows — 백슬래시를 이스케이프해야 함
{
  "spring-boot.ls.java.home": "C:\\Program Files\\Java\\jdk-25.0.2",
  "java.jdt.ls.java.home": "C:\\Program Files\\Java\\jdk-25.0.2",
}
```

```jsonc
// macOS — 이 저장소의 실제 설정
{
  "spring-boot.ls.java.home": "/opt/homebrew/opt/openjdk@25/libexec/openjdk.jdk/Contents/Home",
  "java.jdt.ls.java.home": "/opt/homebrew/opt/openjdk@25/libexec/openjdk.jdk/Contents/Home",
}
```

> **주의** — 설치된 JDK의 **버전 경로를 정확히** 확인할 것

### 2-3. 새 프로젝트 만들기 (Spring Initializr)

팔레트 `Ctrl + Shift + P` → **spring maven** 입력 → `Spring Initializr: Create a Maven Project`

| 단계 | 선택                                  |
| ---- | ------------------------------------- |
| 1    | 스프링 부트 버전 : **4.x**            |
| 2    | 프로젝트 그룹 : `com.example`         |
| 3    | 패키징 : **Jar**                      |
| 4    | 언어 : 자바 / 자바 버전 : **25**      |
| 5    | 의존성 **7가지** 선택                 |
| 6    | 새 폴더를 생성한 뒤 지정              |
| 7    | 하단 알림에서 **Open** → 폴더 신뢰 OK |

선택할 의존성 7가지

| 분류             | 의존성                          |
| ---------------- | ------------------------------- |
| Developer Tools  | Spring Boot DevTools, Lombok    |
| Web              | Spring Web, Spring Web Services |
| Template Engines | Thymeleaf                       |
| SQL              | Spring Data JPA, MySQL Driver   |

> **주의** — 폴더 경로에 **한글이 들어가면 안 된다.**

프로젝트가 열리면 하단에 뜨는 설정 알림을 **모두 수락**한다.

---

## 3. 프로젝트 폴더 구조 (Maven)

```
spring
├── .mvn                                # Maven Wrapper
├── .vscode                             # VS Code 설정
├── src
│   ├── main
│   │   ├── java/com/example/demo       # 루트 패키지 경로
│   │   │   ├── DemoApplication.java    # 프로그램 시작점
│   │   │   └── DemoController.java     # URL 매핑 담당
│   │   └── resources
│   │       ├── static                  # css, 이미지, js 등
│   │       ├── templates               # Thymeleaf 템플릿 (뷰)
│   │       └── application.properties  # 애플리케이션 환경 설정
│   └── test                            # 테스트 코드 (실행하면 생성됨)
├── target                              # 빌드 산출물
└── pom.xml                             # 빌드 및 종속성 설정
```

기억할 점

- **`src → main → java`** 가 루트 패키지 경로다
- **패키지 = 폴더 구조**로 프로젝트를 구분하는 단위
- 빌드 도구는 **Gradle**과 **Maven**이 있으며, Maven은 기존 레거시에 적합하고 소규모 프로젝트에서 많이 쓰인다

---

## 4. 자바 클래스 파일 — DemoApplication.java

`demo` 폴더 하위의 `.java` 소스파일이며, **프로그램의 시작점**이다.

```java
package com.example.demo; // 현재 폴더 위치

import org.springframework.boot.SpringApplication;              // 스프링 핵심 클래스
import org.springframework.boot.autoconfigure.SpringBootApplication; // 자동 설정 기능 활성화

@SpringBootApplication // 애노테이션(스프링 부트 APP 명시, 하위 다양한 설정을 자동 등록)
public class DemoApplication { // 클래스 이름

    public static void main(String[] args) { // 메인 메서드(프로그램 시작점)
        SpringApplication.run(DemoApplication.class, args); // run 메서드로 실행
    }
}
```

스프링 부트는 **애노테이션을 통해 자동 설정**된다. 코드 상단에 특정 역할을 명시하는 방식이다.

| 애노테이션               | 의미                                  |
| ------------------------ | ------------------------------------- |
| `@SpringBootApplication` | Spring Boot application 으로 설정     |
| `@Controller`            | View를 제공하는 controller로 설정     |
| `@RestController`        | REST API를 제공하는 controller로 설정 |
| `@RequestMapping`        | URL 주소를 맵핑                       |
| `@GetMapping`            | Http GetMethod URL 주소 맵핑          |
| `@PostMapping`           | Http PostMethod URL 주소 맵핑         |
| `@PutMapping`            | Http PutMethod URL 주소 맵핑          |
| `@DeleteMapping`         | Http DeleteMethod URL 주소 맵핑       |
| `@RequestParam`          | URL Query Parameter 맵핑              |
| `@RequestBody`           | Http Body를 Parsing 맵핑              |
| `@Valid`                 | POJO Java class의 검증                |

### JVM (자바 가상 머신)

자바 소스는 **바이트 코드**로 컴파일되고, JVM이 이를 실행/해석/JIT 컴파일한다. C#과 같이 **GC**(가비지 컬렉션)가 있어 메모리를 자동 관리한다.

```
[컴파일 타임]  Hello.java  ──javac──▶  Hello.class (바이트 코드)
[런타임]       Hello.class ──클래스 로더──▶ JVM ──▶ 운영체제 ──▶ 하드웨어
```

| 특징            | 설명                                     | 장점                          | 단점                          |
| --------------- | ---------------------------------------- | ----------------------------- | ----------------------------- |
| 플랫폼 독립성   | 운영체제나 하드웨어에 독립적으로 작동    | 어떤 환경에서도 동일하게 실행 | 초기 컴파일 과정 필요         |
| 바이트코드 실행 | 소스 코드를 바이트코드로 컴파일하여 실행 | 플랫폼 독립성 확보            | 인터프리터 또는 JIT 과정 필요 |
| 가비지 컬렉션   | 개발자가 메모리 관리를 직접 하지 않음    | 메모리 누수 방지              | 초기 성능 저하 가능성         |
| 보안            | 샌드박스 방식으로 실행                   | 시스템 보안 강화              | 복잡한 구현 필요              |
| 성능            | JIT 컴파일러 사용                        | 빠른 실행 속도                | 초기 컴파일 과정 필요         |

---

## 5. 기본 화면 실행하기

`src/main/resources/templates` 하위에 **index.html**을 생성한다. 기존 HTML5를 그대로 사용할 수 있다.

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8" />
    <title>index 메인페이지</title>
  </head>
  <body>
    <h1>안녕하세요!</h1>
    <a href="/hello">홈페이지 메인</a>
  </body>
</html>
```

`DemoApplication.java`를 열고 메인 함수를 확인한 뒤 **디버깅 없이 실행 (`Ctrl + F5`)** 한다. 초기 로딩에 시간이 걸리므로 잠시 대기한다.

```
Tomcat initialized with port 8080 (http)
Starting Servlet engine: [Apache Tomcat/10.1.26]
Tomcat started on port 8080 (http) with context path ''
Started DemoApplication in 0.625 seconds
```

좌측 **Spring Boot Dashboard**에서 `demo [:8080]` 항목의 인터넷 아이콘을 클릭하거나, 브라우저에서 직접 접속한다.

**실행 결과 — http://localhost:8080**

![index 메인페이지](docs/images/index.png)

### 실행 시 에러가 나는 경우

DB 관련 소프트웨어를 아직 설정하지 않았으므로, 최상단 `pom.xml`에서 DB 관련 의존성을 **주석 처리**한다. 주석 단축키는 선택 후 `Ctrl + /` 이다.

```xml
<!-- <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency> -->
```

> 이 저장소에서는 `spring-boot-starter-data-jpa`, `spring-boot-starter-data-jpa-test`, `mysql-connector-j` 를 주석 처리했다.

**왜 주석 처리해야 하나** — 스프링 부트는 시작할 때 JPA와 MySQL Driver를 발견하면 DB 접속 정보(DataSource)를 자동으로 만들려 한다. 그런데 아직 접속 정보를 설정하지 않았으므로 실패하면서 애플리케이션이 종료된다.

---

## 6. 스프링 부트 동작 과정

### 6-1. 웹 서버와 WAS

대표적인 웹 서버로 NGINX, **APACHE**, IIS 등이 있다. 웹은 **정적 웹 페이지에서 동적 웹 페이지 개발로 변화**했고, 이에 따라 DB와 서버 사이드 언어가 확장되었다.

현존하는 대부분의 웹 서버는 기본 WAS를 기반으로 다수의 서버를 연동하며, 대표적인 것이 **DB 서버**다.

```
Client ── Web Server ── WAS ── DB
```

스프링 부트 프레임워크는 **톰캣(TOMCAT)을 내장**하고 있다.

- 웹 애플리케이션 서버(WAS)
- 자바 기반 동적 웹 페이지 실행
- 오픈소스

또한 **스프링 컨테이너**가 자바 객체의 **생성, 초기화, 호출, 종료**를 관리하고 **의존성 주입(DI)** 을 수행한다.

### 6-2. DispatcherServlet 내부 동작

`DispatcherServlet`은 **프론트 컨트롤러** 역할로 페이지 요청과 응답을 처리한다.

```
1. 사용자가 /이름 형태로 URI 요청
2. DispatcherServlet → HandlerMapping 에게 매핑되는 컨트롤러 검색 요청
3. Controller 가 비즈니스 로직 수행 후 ModelAndView 반환
4. ViewResolver 가 처리 결과를 생성할 뷰를 결정
5. View(Thymeleaf)가 서버 측에서 HTML 렌더링 후 클라이언트에 응답
```

`/hello` 를 입력했을 때 실제로 일어나는 일

```
브라우저 → 내장 톰캣 → DispatcherServlet
  → HandlerMapping이 DemoController.hello() 를 찾음
  → Model에 "data" = "반갑습니다." 를 담고 "hello" 리턴
  → ViewResolver가 templates/hello.html 을 찾음
  → Thymeleaf가 ${data}를 "반갑습니다."로 치환해 HTML 완성
  → 브라우저에 응답
```

### 6-3. URI 와 URL

```
http://www.example.co.uk/seo-tools/uri-encoder?name=value
└── Domain ──┘└──────── URI ────────┘└─ Query String ─┘
```

| 용어         | 의미                                            |
| ------------ | ----------------------------------------------- |
| Domain       | 웹사이트가 호스팅된 실제 서버                   |
| URI          | 서버의 파일에 매핑되는 식별자 — 자원의 **이름** |
| URL          | 자원의 **위치**                                 |
| Query String | GET 요청으로 값을 전달하는 부분                 |

### 6-4. MVC 디자인 패턴

디자인 패턴이란 개발에 앞서 **설계 구조를 정형화한 방법론**이다.

| 구성               | 역할             | 비고                               |
| ------------------ | ---------------- | ---------------------------------- |
| **M** (Model)      | 페이지 정보 저장 | 컨트롤러가 뷰로 넘길 데이터를 담음 |
| **V** (View)       | 페이지 화면 구성 | 템플릿 엔진 : jsp, thymeleaf 등    |
| **C** (Controller) | 페이지 흐름 제어 | URL을 받아 어떤 뷰를 보여줄지 결정 |

```
                 Web request
                      ↓
                 Controller
            ↙                  ↘
   Update data              Update presentation
      Model    ◀── Get data ──   View
```

---

## 7. Thymeleaf

HTML 기반 **템플릿 엔진**으로, MVC에서 화면 출력을 담당하는 **뷰(V)** 역할을 한다. `DispatcherServlet`을 통해 동작하며 `TemplateEngine`을 내장하고 있다. HTML, XML, JS, CSS 등을 지원한다.

주요 기능은 데이터 바인딩·연산·객체 호출, 템플릿 Fragment, 전용 제어문(반복·조건) 등이다.

| 템플릿                 | Spring Boot starter dependency         |
| ---------------------- | -------------------------------------- |
| FreeMarker             | `spring-boot-starter-freemarker`       |
| Groovy templates       | `spring-boot-starter-groovy-templates` |
| JavaServer Pages (JSP) | None (provided by Tomcat or Jetty)     |
| Mustache               | `spring-boot-starter-mustache`         |
| **Thymeleaf**          | `spring-boot-starter-thymeleaf`        |

> 레거시 템플릿 엔진인 **JSP는 사용 금지**다.

### 문법

| 구분        | 문법                                                                |
| ----------- | ------------------------------------------------------------------- |
| 선언        | `<html lang="en" xmlns:th="http://www.thymeleaf.org">`              |
| 주석        | `<!--/* This code will be removed at thymeleaf parsing time! */-->` |
| 텍스트 출력 | `<span th:text="${data}"> </span>`                                  |
| 변수 표현식 | `${...}`                                                            |

### 동작 규칙

- **모든 링크는 컨트롤러를 통해 동작**한다
- URL 요청 이후 컨트롤러는 **viewName**을 리턴하고, `templates/viewName.html` 과 연결된다
- `resources/templates` 에는 뷰를, `resources/static` 에는 그 외 자원을 배치한다

---

## 8. URL 매핑과 컨트롤러

루트 폴더 하위 `demo` 폴더에 **DemoController.java** 를 생성한다. **대소문자 및 이름이 일치해야 한다.**

```java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller // 컨트롤러 애노테이션 명시
public class DemoController {

    @GetMapping("/hello") // 전송 방식 GET
    public String hello(Model model) {
        model.addAttribute("data", "반갑습니다."); // model 설정
        return "hello"; // hello.html 연결
    }
}
```

읽는 법

- `@GetMapping("/hello")` — 주소창에 `/hello` 를 치면 이 메서드가 실행된다
- `model.addAttribute("data", "반갑습니다.")` — 뷰로 넘길 데이터를 `data` 라는 이름으로 담는다
- `return "hello"` — 이 문자열이 **viewName**이며 `templates/hello.html` 과 연결된다

### 클래스 이름 작성 규칙

| 작성 규칙                               | 예                                    |
| --------------------------------------- | ------------------------------------- |
| 하나 이상의 문자로 이루어져야 한다      | `Car`, `SportsCar`                    |
| 첫 번째 글자는 숫자가 올 수 없다        | `3Car` (X)                            |
| `$`, `_` 외의 특수문자는 사용할 수 없다 | `$Car`, `_Car` / `@Car`(X), `#Car`(X) |
| 자바 키워드는 사용할 수 없다            | `int`(X), `for`(X)                    |

### 404 에러가 나는 경우

`index.html`에서 링크를 `/hello.html` 로 걸면 **Whitelabel Error Page (404)** 가 발생한다.

```
This application has no explicit mapping for /error, so you are seeing this as a fallback.
There was an unexpected error (type=Not Found, status=404).
No static resource hello.html.
NoResourceFoundException
```

`templates` 폴더의 파일은 정적 자원이 아니라 **컨트롤러를 거쳐야만** 접근된다. 따라서 링크를 파일명이 아닌 **매핑 주소 `/hello`** 로 수정해야 한다.

```html
<a href="/hello.html">홈페이지 메인</a>
<!-- ✗ 404 -->
<a href="/hello">홈페이지 메인</a>
<!-- ✓ -->
```

**실행 결과 — http://localhost:8080/hello**

![hello 페이지](docs/images/hello.png)

`th:text="${data}"` 가 컨트롤러에서 담은 `"반갑습니다."` 로 치환되어 출력된 것이다.

### 수업 완료 시점의 URL 매핑

| URL      | 컨트롤러 메서드 | 연결 화면    | 출력                      |
| -------- | --------------- | ------------ | ------------------------- |
| `/`      | (정적 연결)     | `index.html` | 안녕하세요!               |
| `/hello` | `hello()`       | `hello.html` | 안녕하세요! / 반갑습니다. |

---

# 2주차 과제

## 문제 — URL 매핑과 컨트롤러 추가하기

1. 기존 `hello.html` 링크를 수정한다
   - 링크명 : **두번째 헬로 페이지**
   - URL 매핑으로 통일 : **`/hello2`**
2. 컨트롤러에 매핑을 추가한다
   - `hello2` 메서드를 작성하고 **5개의 속성**을 각자 추가
3. **`hello2.html`** 을 작성한다
   - 5개 속성 변수를 출력

## 풀이 순서

### 1단계. hello.html 의 링크를 수정한다

기존 링크를 `/hello2` 로 바꾸고 링크명을 "두번째 헬로 페이지"로 수정한다.

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8" />
    <title>Hello 페이지</title>
  </head>
  <body>
    <h1>안녕하세요!</h1>
    <p th:text="${data}"></p>
    <a href="/hello2">두번째 헬로 페이지</a>
  </body>
</html>
```

여기서도 `/hello2.html` 이 아니라 **`/hello2`** 로 써야 한다. 파일명으로 쓰면 404가 난다.

**실행 결과 — http://localhost:8080/hello**

![hello 페이지](docs/images/hello.png)

### 2단계. 컨트롤러에 hello2 매핑을 추가한다

`DemoController.java` 에 메서드를 하나 더 만든다. 속성 5개를 각각 다른 이름으로 담는다.

```java
@GetMapping("/hello2") // 2주차 연습문제 : URL 매핑 추가
public String hello2(Model model) {
    model.addAttribute("name", "홍길동님.");        // 속성 1
    model.addAttribute("greeting", "방갑습니다.");   // 속성 2
    model.addAttribute("day", "오늘.");             // 속성 3
    model.addAttribute("weather", "날씨는.");        // 속성 4
    model.addAttribute("comment", "매우 좋습니다.");  // 속성 5
    return "hello2"; // hello2.html 연결
}
```

`addAttribute("키", "값")` 으로 담은 값을 뷰에서 `${키}` 로 꺼내 쓴다. **키 이름이 서로 달라야** 5개가 모두 출력된다.

### 3단계. hello2.html 을 작성한다

담은 속성 5개를 `th:text` 로 각각 출력한다.

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8" />
    <title>Hello2 페이지</title>
  </head>
  <body>
    <h1>안녕하세요!</h1>
    <p th:text="${name}"></p>
    <p th:text="${greeting}"></p>
    <p th:text="${day}"></p>
    <p th:text="${weather}"></p>
    <p th:text="${comment}"></p>
    <a href="/">홈페이지 메인</a>
  </body>
</html>
```

**실행 결과 — http://localhost:8080/hello2**

![hello2 페이지](docs/images/hello2.png)

## 결과 정리

| URL       | 컨트롤러 메서드 | 뷰            | 전달 속성                                       | 다음 링크 |
| --------- | --------------- | ------------- | ----------------------------------------------- | --------- |
| `/`       | (정적 연결)     | `index.html`  | -                                               | `/hello`  |
| `/hello`  | `hello()`       | `hello.html`  | `data`                                          | `/hello2` |
| `/hello2` | `hello2()`      | `hello2.html` | `name`, `greeting`, `day`, `weather`, `comment` | `/`       |

화면 이동 흐름

```
/  ──▶  /hello  ──▶  /hello2  ──▶  /
```

이 과제로 확인한 것은 **컨트롤러에 매핑을 추가하는 방법**, **Model로 값을 여러 개 전달하는 방법**, 그리고 **Thymeleaf에서 변수를 출력하는 방법** 세 가지다.

---

# 3주차 수업 내용

3주차는 **부트스트랩 5 기반 포트폴리오 템플릿을 스프링 부트 프로젝트에 이식하고, 내 정보로 바꾸는 것**이 목표다.
2주차까지는 `hello.html` 같은 연습용 화면만 만들었다면, 3주차부터는 **실제로 학기말까지 계속 쓸 메인 화면**을 만들기 시작한다.

## 1. 웹 트렌드 — 웹 호스팅과 기술 스택

### 웹 호스팅의 종류

| 구분    | 내용                         | 특징                           |
| ------- | ---------------------------- | ------------------------------ |
| 일반 웹 | 카페24, 아임웹, 윅스, 가비아 | 서버의 일부(공간)만 임대, 저렴 |
| 맞춤형  | VPS 호스팅, 클라우드         | 확장 가능하지만 비용이 높음    |

- **웹 사이트의 종류** : 랜딩(원페이지) / 회사소개 / 맞춤형(쇼핑몰, 예약 등)
- **고객이 원하는 가격대** : 배포 가능한 최저가 → 확장은 고려하지 않는 경우가 많다
- **개발 전 최우선 과제** : 호스팅 및 추가 기능을 포함한 **최종 견적서**

### 스프링 부트는 어디에 적합한가?

스프링 부트는 **맞춤형 웹 서비스**에 적합하고, 그래서 **VPS/클라우드 환경이 필요**하다.
일반 웹 호스팅(카페24 저가 상품)에는 올릴 수 없다는 뜻이다.

- 우리 프로젝트 기준 환경 : **CAFE24 VPS(자바)**, 스프링 3.5 버전(JAVA 21)
- 요금제 : DEV-B, C 기준 월 66,000 ~ 132,000원
- 개발자의 고충 : **배포 시에 발생하는 문제들** (로컬에선 되는데 서버에선 안 되는 상황)

### 전체 기술 스택 흐름

```
Client(브라우저) ──HTTP Request──▶ WAS(Apache Tomcat) ──▶ Spring Boot
                                                            ├─ ① MVC 방식  → Thymeleaf(템플릿 엔진) → 렌더링된 View
                                                            └─ ② API 방식  → JSON 응답
                                     빌드 : Maven / 테스트 : JUnit 5
                                     DB 접근 : MySQL Driver → MySQL
```

이번 학기 개발 요약(매주 누적)

- 메인 화면 : **(PUBLIC) 개인 포트폴리오 화면 추가**, **프로필 정보 업데이트**
- 데이터베이스 연동(필수) : 로그인/로그아웃, 이미지 업로드/페이징, 게시판 CRUD, 주문/장바구니, 실시간 알림, 예약/중복 방지

## 2. 부트스트랩(Bootstrap 5) 이란

미리 정의된 **CSS 클래스와 컴포넌트를 제공**하는 프론트엔드 툴킷이다.
직접 CSS를 짜지 않고 `class="이름"` 만 붙이면 디자인이 적용된다.

| 영역            | 내용                                                   |
| --------------- | ------------------------------------------------------ |
| 반응형 레이아웃 | 컴포넌트/그리드 — 행(row), 열(col)을 사용해 정렬       |
| 열/거터         | 세부 열 간격·패딩 수정 가능                            |
| 컨텐츠          | 리부트/타이포그래피 — 브라우저 기본 스타일을 재정의    |
| 이미지          | 반응형 이미지/피규어, 썸네일 및 정렬, 이미지 위 텍스트 |
| 테이블          | 전용 테이블 스타일 지원                                |

> 핵심 : 부트스트랩은 **대부분 `class="템플릿 이름"` 으로 지정**해서 쓴다.
> 예) `bg-primary`, `bg-success`, `btn`, `container`, `row`, `col-lg-6`

## 3. 개인 포트폴리오 템플릿 적용하기

### 사용한 템플릿

- **First Portfolio (TemplateMo 578)**
- 단일 페이지(One-page) 구성 / **Bootstrap 5.1.3** 기반
- `templatemo_578_first_portfolio.zip` 다운로드 후 압축 해제

### 파일 및 폴더 이동 (가장 중요)

압축을 풀면 `css/`, `js/`, `images/`, `fonts/`, `index.html` 이 나온다.
스프링 부트는 **정적 자원과 템플릿의 위치가 정해져 있으므로** 아래처럼 나눠서 넣어야 한다.

| 원본 파일                      | 이동 위치                       | 이유                                |
| ------------------------------ | ------------------------------- | ----------------------------------- |
| `index.html`                   | `src/main/resources/templates/` | Thymeleaf가 렌더링하는 화면이므로   |
| `css`, `js`, `images`, `fonts` | `src/main/resources/static/`    | 가공 없이 그대로 내려주는 정적 자원 |

- 기존 `index.html` 은 **백업**해 둔다 (`index copy.html`)
- `resources` 폴더 안에 **`static` 폴더를 새로 생성**하고 4개 폴더를 통째로 이동한다

완성된 구조

```
src/main/resources/
├── static/                 ← 정적 자원 (컨트롤러 없이 바로 접근)
│   ├── css/    bootstrap.min.css, bootstrap-icons.css, magnific-popup.css,
│   │           templatemo-first-portfolio-style.css
│   ├── fonts/  bootstrap-icons.woff, .woff2
│   ├── images/ clients/, projects/, worker.png ...
│   └── js/     jquery.min.js, bootstrap.min.js, click-scroll.js ...
├── templates/              ← Thymeleaf 화면
│   ├── index.html          ← 포트폴리오 메인
│   ├── index copy.html     ← 2주차 index 백업
│   ├── hello.html
│   └── hello2.html
└── application.properties
```

### 자원 경로를 Thymeleaf 문법으로 수정하기 (오늘의 문법)

템플릿 원본은 `href="css/bootstrap.min.css"` 처럼 **상대경로**로 되어 있다.
상대경로는 현재 URL이 무엇이냐에 따라 깨지기 때문에, **Thymeleaf의 `@{...}` 로 바꿔야 한다.**

```html
<!-- 최상단 선언 추가 -->
<html xmlns:th="http://www.thymeleaf.org">
  <!-- 수정 전 : 상대경로 → 에러 가능성 존재 -->
  <link href="css/bootstrap.min.css" rel="stylesheet" />
  <script src="js/jquery.min.js"></script>

  <!-- 수정 후 : Thymeleaf URL 문법 -->
  <link th:href="@{/css/bootstrap.min.css}" rel="stylesheet" />
  <script th:src="@{/js/jquery.min.js}"></script>
</html>
```

- `@{...}` 는 **컨텍스트 경로를 자동으로 반영**한다. 나중에 배포 경로가 바뀌어도 링크가 안 깨진다.
- 일괄 치환용 정규식 (수업에서 사용)
  - 찾기 : `(href|src)="(css|js|images)(/[^"]*)"`
  - 바꾸기 : `th:$1="@{/$2$3}"`
- 정규식으로 안 잡히는 **1개는 직접 수정** — 51번 라인 `th:href="@{/}"` (로고 First 링크)

### HEAD 영역 연동 확인

| 파일                                   | 역할                                   |
| -------------------------------------- | -------------------------------------- |
| Google Fonts : DM Sans                 | 폰트                                   |
| `bootstrap.min.css`                    | 부트스트랩 본체 (5.1.3, CDN 방식 아님) |
| `bootstrap-icons.css`                  | 아이콘                                 |
| `magnific-popup.css`                   | 이미지 팝업 (jQuery 기반 플러그인)     |
| `templatemo-first-portfolio-style.css` | **사이트의 실제 디자인 = 메인 테마**   |

### 네비게이션 바 구조

- 상단 고정 nav, `#section_1` ~ `#section_5` 앵커로 연결
- 부드러운 스크롤은 `click-scroll.js` 가 처리
- **`#링크`는 페이지 전환이 아니라 문서 내 특정 ID 위치로 스크롤 이동**이다

```html
<li class="nav-item">
  <a class="nav-link click-scroll" href="#section_1">홈페이지</a>
</li>
<li class="nav-item">
  <a class="nav-link click-scroll" href="#section_2">소개</a>
</li>
<li class="nav-item">
  <a class="nav-link click-scroll" href="#section_3">기술/경험</a>
</li>
<li class="nav-item">
  <a class="nav-link click-scroll" href="#section_4">프로젝트</a>
</li>
<li class="nav-item">
  <a class="nav-link click-scroll" href="#section_5">연락처</a>
</li>
```

영문 메뉴(HOME, ABOUT, SERVICES, PROJECTS, CONTACT)를 위처럼 한글로 수정했다.
한글 글씨가 작아 보이면 `css/templatemo-first-portfolio-style.css` 의 폰트 변수를 수정한다.

```css
--h6-font-size: 22px;
--p-font-size: 20px;
--menu-font-size: 20px;
--copyright-font-size: 14px;
```

### 개발자 모드(F12)로 확인한 버그

- 소스 코드는 정상 로딩되지만 **에러 라인 497, 505, 557** 에서 경고가 뜬다
- 원인 : **`id` 와 `label` 의 `for` 속성 이름이 일치하지 않음**
- 폼 전송 자체는 문제없지만, 라벨 클릭 시 포커스 이동 / 브라우저 자동완성 힌트 / 스크린리더 접근성이 깨진다

## 4. 프로필 수정하기 (오늘 수업의 메인)

### ① 내 소개 키워드 찾기

| 순위  | 기준              | 내 주제 예시                        |
| ----- | ----------------- | ----------------------------------- |
| 1순위 | 현재 관심 있는 것 | AI 활용, 스쿼시/헬스, 주식          |
| 2순위 | 현재 잘 하는 것   | 성실하게 작업하기, 기술 트렌드 분석 |
| 3순위 | 하고 싶은 것      | AI 보안 연구, 웹 소셜 플랫폼 구축   |

### ② Hero section 수정 — 기본 소개 작성

메인 최상단(Hero section)의 인사말을 내 소개로 바꿨다.

```html
<h1 class="hero-title ms-3 mb-0">안녕하세요!</h1>
<h2 class="mb-4">나는 백엔드를 꿈꾸는 대학생입니다.</h2>
```

**실행 결과 — http://localhost:8080/** (아래 ③ 의 사진 교체까지 반영한 화면)

![3주차 메인 화면](docs/images/week3-hero.png)

### ③ 본인 사진으로 교체하기

템플릿 원본 사진 2장을 **내 사진**으로 바꿨다. 두 파일 모두 `static/images` 폴더에 넣는다.

| 위치 | 템플릿 원본 | 내 사진 |
| ---- | ----------- | ------- |
| 작은 아바타 (안녕하세요! 옆) | `worker.png` | **`profile.jpg`** (600 × 600) |
| 큰 메인 사진 (오른쪽 원형) | `portrait-happy-excited-man-holding-laptop-computer.png` | **`hero-profile.jpg`** (900 × 594) |

```html
<img th:src="@{/images/profile.jpg}" class="avatar-image avatar-image-large img-fluid" alt="" />
<img th:src="@{/images/hero-profile.jpg}" class="hero-image img-fluid" alt="" />
```

바꾸면서 두 가지를 손봤다.

**① PNG 대신 JPEG 으로 저장했다.**
사진을 PNG 로 넣으니 큰 사진이 **962K** 나 됐다. 3주차 과제(Lighthouse)에서 "최적화 안 된 이미지"를 지적해 놓고
같은 실수를 반복할 수는 없으므로, 사진에 맞는 **JPEG(품질 80)** 으로 바꿔 **196K** 로 줄였다. (아바타는 65K)

**② 네모 사진을 원형으로 잘랐다.**
템플릿 원본은 **배경이 없는 컷아웃 이미지**라서 흰 원 위에 사람만 떠 있는 디자인이었다.
배경이 있는 네모 사진을 그대로 넣으면 사각형 액자처럼 보여서, `<style>` 에 아래를 추가해 흰 원(350px)에 맞췄다.

```css
/* 본인 사진 적용 : 원본은 배경이 없는 컷아웃 이미지라 네모 사진은 흰 원에 맞춰 잘라준다 */
.hero-image {
    width: 350px; min-width: 350px; height: 350px;
    object-fit: cover; border-radius: 100%;
    top: -50px; right: 0; left: 0; margin: auto;
}
```

| 속성 | 역할 |
| ---- | ---- |
| `object-fit: cover` | 비율을 유지한 채 영역을 꽉 채우고 넘치는 부분은 잘라낸다 |
| `border-radius: 100%` | 정사각형을 원으로 만든다 |

- 주의 : 원본 이미지 크기(가로·세로) 이상으로 준비할 것. 너무 작으면 확대 시 해상도가 떨어진다
- 크기는 부트스트랩의 `img-fluid` 덕분에 **자동으로 적절하게 맞춰진다**

### ④ 기술(기존 Services) 영역을 내 분야 4가지로 수정

미디어소프트웨어 학과의 세부 분야(게임/웹앱 개발, 게임 기획/디자인, 멀티미디어 콘텐츠) 중
**내가 관심 있는 4가지**를 골라 Services 영역의 제목과 하위 내용을 한글로 바꿨다.

| 카드 | 제목                 | 아이콘 클래스       |
| ---- | -------------------- | ------------------- |
| 1    | 웹-Websites          | `bi-globe`          |
| 2    | 앱개발-APP           | `bi-android`        |
| 3    | 헬스-Gym             | `bi-lungs`          |
| 4    | 로직 공부-Code Study | `bi-diagram-2-fill` |

아이콘은 <https://icons.getbootstrap.com/> 에서 검색해 클래스 이름만 바꿔 끼우면 된다.

```html
<i class="services-icon bi-android"></i>
```

- 저장 후 아이콘이 안 나오면 **최신 부트스트랩 아이콘 CDN 주소로 교체**한다
  (프로젝트에 포함된 `bootstrap-icons.css` 는 5.1.3 시절 버전이라 새 아이콘이 없다)

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css"
  rel="stylesheet"
/>
```

**실행 결과 — 기술/경험 영역**

![3주차 기술/경험 영역](docs/images/week3-skills.png)

### ⑤ 기술의 상세 페이지 만들기 — 왜 컨트롤러를 안 쓰나?

`DemoController.java` 를 열어보면 `/hello` 는 **GET 방식으로 컨트롤러를 거친다.**
상세 페이지도 일반적인 페이지 접근(= GET 요청)인데, **컨트롤러에 등록하지 않는다.**

> 이유 : 전달할 데이터가 없는 **일반 소개 페이지**이기 때문이다.
> 스프링 부트는 `static`, `public` 같은 **특정 폴더를 컨트롤러 없이 그대로 허용**한다.

그래서 `resources` 하위에 **`public` 폴더를 만들고** `detailed_web.html` 을 넣는다.

```
src/main/resources/
└── public/
    └── detailed_web.html    ← 컨트롤러 없이 /detailed_web.html 로 바로 접근
```

Services 카드의 **Discover More 버튼(현재 링크가 비어 있음)** 을 상세 페이지로 연결한다.

```html
<a href="/detailed_web.html" target="_blank" rel="noopener noreferrer" ...>
  <!-- Thymeleaf 방식 : th:href="@{/detailed_web.html}" --></a
>
```

| 값           | 역할                                                                                             |
| ------------ | ------------------------------------------------------------------------------------------------ |
| `noopener`   | 새로 열린 페이지가 `window.opener` 로 원래 페이지를 조작하지 못하게 차단 (피싱 사이트 전환 방지) |
| `noreferrer` | 이동한 페이지에 Referer 헤더를 넘기지 않음. 유입 경로 노출을 막음. `noopener` 효과도 포함        |

> 참고 : 실무 프로젝트에서 **모든 페이지 로깅이 필요한 경우**에는 이렇게 하지 않고 컨트롤러에서 처리한다.

## 5. 반응형 화면 확인

- PC는 큰 문제 없음
- 모바일 모드로 확인하는 방법
  - **F12** 개발자 모드 전환 → **좌측 상단 기기 툴바 아이콘** 또는 **Ctrl + Shift + M**
  - Device 타입을 바꿔가며 각 장치 별 화면 비율을 확인한다

## 6. GIT 연동 — 소스코드 업로드

- `README.md` 에 이번 주 한 내용을 정리한다
- 추가된 파일을 `+` 로 스테이징 → **COMMIT** → **PUSH**
- 앞으로 실습 코드를 계속 업데이트하며, 폴더나 소스코드를 링크로 걸 수 있다

## 수업에서 확인한 것 정리

| 항목                 | 핵심                                                         |
| -------------------- | ------------------------------------------------------------ |
| 정적 자원 위치       | `resources/static` (css, js, images, fonts)                  |
| 화면 위치            | `resources/templates` (Thymeleaf가 렌더링)                   |
| 컨트롤러 없는 페이지 | `resources/public` → URL로 바로 접근 가능                    |
| 경로 문법            | `th:href="@{/...}"`, `th:src="@{/...}"` — 컨텍스트 자동 반영 |
| `#section_N`         | 페이지 전환이 아니라 문서 내 스크롤 이동                     |
| 아이콘 교체          | 클래스 이름만 교체 (`bi-globe` → `bi-android`)               |

---

# 3주차 과제

## 문제 — 성능 확인 및 원인 분석 (Lighthouse)

1. **F12 개발자 모드**에서 **Lighthouse 보고서를 생성**한다
2. **PC(Desktop) / 모바일(Mobile) 둘 다** 검사한다
3. Performance 부분의 결과를 비교하고, **왜 둘의 성능에 차이가 있는지** 확인한다
4. **가장 성능을 감소시키는 항목 2개**를 찾는다

## 풀이 순서

### 1단계. Lighthouse 보고서 생성하기

1. `http://localhost:8080/` 접속
2. **F12** → 상단 탭에서 **Lighthouse** 선택
3. 설정
   - Mode : **Navigation (default)** — 페이지를 새로고침하며 전체 로딩 과정을 측정하는 모드
   - Device : **Mobile** 로 한 번, **Desktop** 으로 한 번
4. **Analyze page load** 클릭 → 보고서 생성

측정되는 4가지 지표

| 지표           | 의미                               |
| -------------- | ---------------------------------- |
| Performance    | 로딩 속도 / 렌더링 성능            |
| Accessibility  | 접근성 (스크린리더, 라벨, 대비 등) |
| Best Practices | 웹 표준·보안 권장사항 준수         |
| SEO            | 검색 엔진 최적화                   |

### 측정 결과

**모바일(Mobile)**

![Lighthouse 모바일 결과](docs/images/week3-lighthouse-mobile.png)

**데스크톱(Desktop)**

![Lighthouse 데스크톱 결과](docs/images/week3-lighthouse-desktop.png)

| 카테고리        | Mobile | Desktop | 차이    |
| --------------- | ------ | ------- | ------- |
| **Performance** | **73** | **95**  | **-22** |
| Accessibility   | 88     | 83      | +5      |
| Best Practices  | 89     | 93      | -4      |
| SEO             | 91     | 91      | 0       |

Performance 세부 지표

| 지표                               | Mobile    | Desktop | 의미                                      |
| ---------------------------------- | --------- | ------- | ----------------------------------------- |
| First Contentful Paint (FCP)       | 2.6 s     | 0.9 s   | 첫 내용이 그려지기까지의 시간             |
| **Largest Contentful Paint (LCP)** | **6.1 s** | 1.3 s   | 가장 큰 요소(= Hero 이미지)가 그려진 시점 |
| Speed Index                        | 3.6 s     | 1.4 s   | 화면이 채워지는 체감 속도                 |
| Total Blocking Time (TBT)          | 0 ms      | 0 ms    | 메인 스레드가 막힌 시간                   |
| Cumulative Layout Shift (CLS)      | 0.002     | 0.001   | 레이아웃이 밀리는 정도                    |

> Performance만 **22점** 차이가 나고, SEO는 동일하다.
> 즉 **HTML 구조의 문제가 아니라 "로딩 속도"의 문제**라는 뜻이다.
> 특히 모바일 LCP가 **6.1초** — 권장 기준(2.5초)의 두 배를 넘는다.

### 2단계. PC와 모바일의 성능 차이가 나는 이유

**같은 페이지, 같은 서버인데 모바일 점수만 73점으로 낮게 나온다.** 이유는 Lighthouse가 두 모드에서 **다른 조건으로 측정**하기 때문이다.

| 항목      | Desktop                  | Mobile                                     |
| --------- | ------------------------ | ------------------------------------------ |
| CPU       | 제한 없음                | **4배 느리게(CPU throttling) 시뮬레이션**  |
| 네트워크  | 빠른 유선 기준           | **저속 4G로 제한(network throttling)**     |
| 화면 크기 | 넓음 (한 번에 많이 보임) | 좁음 → 화면에 먼저 그려야 할 요소가 달라짐 |

TBT가 양쪽 다 0ms인 점이 중요한 증거다. **자바스크립트 연산이 무거워서 느린 게 아니라**,
파일을 **내려받는 데 시간이 걸려서** 느린 것이다. 그래서 네트워크가 제한된 모바일에서만 점수가 떨어진다.

즉 **모바일 점수는 "느린 폰 + 느린 네트워크"를 가정한 점수**라서 낮게 나오는 것이 정상이며,
개선할 부분을 찾을 때는 **모바일 보고서를 기준**으로 보는 것이 맞다.

### 3단계. 가장 성능을 감소시키는 항목 2개 찾기

모바일 보고서의 Opportunities를 **절감 가능 시간 순**으로 정렬한 실제 결과다.

| 순위  | 항목                                    | 절감 가능 시간 | 절감 가능 용량 |
| ----- | --------------------------------------- | -------------- | -------------- |
| **1** | **Enable text compression**             | **1,840 ms**   | 301 KiB        |
| **2** | **Eliminate render-blocking resources** | **1,651 ms**   | -              |
| 3     | Reduce unused CSS                       | 1,090 ms       | 166 KiB        |
| 4     | Serve images in next-gen formats        | 1,050 ms       | 334 KiB        |
| 5     | Properly size images                    | 1,050 ms       | 247 KiB        |
| 6     | Reduce unused JavaScript                | 600 ms         | 85 KiB         |

#### ① 텍스트 압축 미적용 — _Enable text compression_ (1,840 ms)

CSS·JS 같은 텍스트 파일을 **압축하지 않고 원본 그대로** 내려주고 있다.
gzip만 켜도 **301 KiB**를 줄일 수 있다 — 이 프로젝트에서 가장 큰 손해다.

| 파일                    | 원본 용량 |
| ----------------------- | --------- |
| `css/bootstrap.min.css` | 160K      |
| `js/jquery.min.js`      | 84K       |
| `js/bootstrap.min.js`   | 58K       |

**해결 방법** — 스프링 부트는 설정 한 줄로 켤 수 있다.

```properties
# application.properties
server.compression.enabled=true
server.compression.mime-types=text/html,text/css,application/javascript
server.compression.min-response-size=1024
```

> 코드를 한 줄도 안 고치고 설정만으로 개선되는 항목이라, 가장 먼저 적용할 부분이다.

#### ② 렌더링 차단 리소스 — _Eliminate render-blocking resources_ (1,651 ms)

`<head>` 에서 **CSS 4개 + Google Fonts**를 전부 불러온다.
브라우저는 이 파일들을 **다 받아서 해석할 때까지 화면을 그리지 못한다(= 렌더링 차단).**
모바일 FCP가 2.6초까지 밀린 직접적인 원인이다.

```html
<link th:href="@{/css/bootstrap.min.css}" rel="stylesheet" />
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/..."
  rel="stylesheet"
/>
<link th:href="@{/css/magnific-popup.css}" rel="stylesheet" />
<link th:href="@{/css/templatemo-first-portfolio-style.css}" rel="stylesheet" />
```

여기에 **사용하지 않는 CSS가 166 KiB** (3위 항목)나 섞여 있다. 부트스트랩 전체를 넣고 일부 클래스만 쓰기 때문이다.

**해결 방법** — 사용하는 부트스트랩 컴포넌트만 남기기, 첫 화면에 필요 없는 CSS는 나중에 불러오기,
폰트는 `display=swap` 적용, 스크립트에는 `defer` 적용

#### 참고 : 이미지 문제 (3~5위)

예상과 달리 이미지는 1·2위가 아니었다. 이미 `img-fluid` 로 적절히 줄여 쓰고 있어서다.
그래도 **WebP로 변환하면 334 KiB**, **실제 표시 크기로 리사이즈하면 247 KiB** 를 더 줄일 수 있고,
**모바일 LCP 6.1초의 주인공이 Hero 이미지**이므로 개선 효과는 확실하다.

### 결론

| 구분        | 측정값 / 원인                                          | 개선 방향                                     |
| ----------- | ------------------------------------------------------ | --------------------------------------------- |
| 점수 차이   | Mobile 73 vs Desktop 95 (**-22**)                      | 모바일 기준으로 개선한다                      |
| 차이의 이유 | 모바일은 CPU 4배 + 저속 4G로 제한 측정, TBT는 0ms      | 연산이 아니라 **다운로드 속도** 문제          |
| 성능 저하 ① | 텍스트 압축 미적용 — **1,840 ms / 301 KiB**            | `server.compression.enabled=true` 설정 추가   |
| 성능 저하 ② | 렌더링 차단 CSS 4개 — **1,651 ms**, 미사용 CSS 166 KiB | 미사용 CSS 제거, `defer`, 폰트 `display=swap` |

이 과제로 확인한 것은 **성능은 "코드가 잘 동작하느냐"와 별개의 문제라는 점**,
그리고 **체감 속도를 좌우하는 것은 무거운 연산이 아니라 다운로드해야 하는 파일의 크기와 순서라는 점**이다.

---

# 4주차 수업 내용

4주차는 **스프링 부트에 MySQL을 연결하고, JPA로 데이터를 꺼내 화면에 출력**하는 것이 목표다.
3주차까지는 화면(프론트)만 만들었다면, 이번 주부터는 **실제 데이터베이스에서 값을 읽어온다.**

## 1. 웹 트렌드 — 데이터베이스와 MySQL

### 데이터베이스 동향

- **ORACLE, MySQL이 아직 RDB 대세** (그 외 PostgreSQL, MariaDB, SQLite 등)
- **오픈소스 DBMS 인기** — 클라우드·컨테이너 환경 확산, 사이버 보안, AI/ML
- 최신 AI 및 빅데이터 영역에서 **NoSQL** 시장이 크게 성장

프로젝트 시작 단계에서 데이터베이스를 고를 때의 기준

| 기준 | 내용 |
| ---- | ---- |
| 비용 | 가장 먼저 고려하는 항목 |
| 안정성/호환성 | 게임 서버의 경우 특히 중요 |
| 최적화 vs 플랫폼 종속성 | 유니티는 SQLite, MySQL 등 |
| 장르별 환경 | 속도/일관성/지연, 확장성, 접속자 규모 변화 |

### MySQL

- 오픈 소스 기반 RDB, **2010년 오라클이 썬(Sun)을 인수**하며 오라클 소유가 됨
- 무료/상용화 버전이 분리되어 있음 — **오픈 코어 모델**
  - 소스는 공개하지만 **부가 기능은 유료화** (MySQL Enterprise : 백업, 모니터링, 고가용성)
- 최신 8.X~9 버전에서 **NoSQL 지원 시작**
- 게시판, 블로그, CMS 등에서 폭넓게 활용 (워드프레스, 리눅스 기본 APM)
- **스프링 부트 4.x 환경에서는 JPA를 통해 데이터를 제어**한다

## 2. JPA란 무엇인가

### JPA (Java Persistence API)

**ORM(Object-Relational Mapping)** — 자바의 객체(클래스)와 DB의 테이블을 매핑해주는 역할이다.

| 항목 | 내용 |
| ---- | ---- |
| SQL 생성 | 내가 쿼리를 쓰지 않고 **JPA가 대신 생성** |
| 제어 방식 | 쿼리가 아니라 **메서드로 DB 제어** (자바 코드로 제어) |
| 기능 | 데이터 조회, 수정, 생성, 삭제 |
| 도입 이유 | 개발자마다 데이터 제어 구현 방식이 다름 → **표준화** |

### 영속성(Persistence)이란

- **영속성** : 프로그램이 종료된 이후에도 데이터가 DB에 남아 있는 것
- 영속 계층(Persistence layer)에 위치한다

```
Presentation layer  (화면)
        ↕
Business logic      (로직)
        ↕
Persistence layer   (영속 계층) ← JPA가 여기
        ↕
       DB
```

- **Repository 내부의 엔티티 매니저(EntityManager)** 가
  - 영속성 컨텍스트를 자동 관리하고
  - 트랜잭션 처리의 복잡성을 줄여준다
- **JPA의 대표 구현체(ORM)는 하이버네이트(Hibernate)** 다

계층 구조로 보면 이렇게 쌓여 있다.

```
Application
    ↓
Spring Data JPA (Repository)   ← 우리가 쓰는 부분
    ↓
JPA  →  Hibernate  →  JDBC
    ↓
Relational Database (MySQL)
```

## 3. 데이터베이스 연동하기

### ① pom.xml 주석 해제

2주차에 주석 처리했던 모듈 2개를 **다시 살린다.**

```xml
<!-- Spring Data JPA -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- MySQL 커넥터 : JPA에 MySQL 연결 드라이버는 포함되어 있지 않다 -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

> **주의** : JPA에는 MySQL 연결 드라이버가 **포함되어 있지 않다.** 커넥터를 따로 추가해야 한다.
> 참고로 스프링 3 버전 이후 이름이 `mysql-connector-java` → **`mysql-connector-j`** 로 변경되었다.

JDBC 인터페이스가 각 DB의 드라이버를 통해 연결되는 구조다.

```
Java Application → JDBC Interface → MySQL Driver → MySQL
                                  → ORACLE Driver → ORACLE
```

### ② MySQL 설치 및 데이터베이스 생성

- 공식 웹사이트에서 최신 8버전 설치, **Server only** 로 진행
- root 관리자 계정 + 패스워드, 추가로 `spring` 계정 생성
- **맥·리눅스 사용자는 Docker로 설치** (PDF는 윈도우 인스톨러 기준)

Command Line Client 에서 데이터베이스를 만든다.

```sql
show databases;        -- 기본 db가 생성되어 있다
create database spring;
flush privileges;
```

### ③ application.properties에 접속 정보 추가

**MySQL 서버 기본 포트는 3306** 이다.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/spring?serverTimezone=Asia/Seoul
spring.datasource.username=root
spring.config.import=optional:file:./local.properties
spring.datasource.password=
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

| 설정 | 의미 |
| ---- | ---- |
| `serverTimezone=Asia/Seoul` | 서버 시간대를 한국으로 맞춤 |
| `ddl-auto=update` | **엔티티 클래스를 읽어 테이블을 자동 생성/수정** |
| `show-sql=true` | JPA가 만든 SQL을 터미널에 출력 |

> **비밀번호 분리** : 이 저장소는 공개 저장소이므로 비밀번호를 `application.properties` 에 직접 적지 않았다.
> `spring.config.import` 으로 **프로젝트 최상단의 `local.properties`** 를 불러오고, 그 파일은 `.gitignore` 에 등록해 깃에 올리지 않는다.
> (PDF 원본은 비밀번호를 그대로 적는다)
>
> 그래서 이 저장소를 내려받아 실행하려면 최상단에 `local.properties` 파일을 만들고 아래 한 줄을 넣으면 된다.
>
> ```properties
> spring.datasource.password=본인_MySQL_비밀번호
> ```
>
> `optional:` 을 붙였기 때문에 파일이 없어도 서버는 뜬다 (DB 접속만 실패).

### ④ 정상 접속 확인

실행 후 터미널에서 **`HikariPool-1 - Start completed`** 가 보이면 성공이다.

```
HikariPool-1 - Starting...
HikariPool-1 - Added connection com.mysql.cj.jdbc.ConnectionImpl@12c56648
HikariPool-1 - Start completed.
```

- **HikariPool** : 스프링 부트의 기본 커넥션 Pool, 연결을 미리 만들어 두고 재사용해 최적화한다

정상 실행이 안 되는 경우

| 증상 | 원인 |
| ---- | ---- |
| `NullPointerException` / `Unable to determine Dialect` | 패스워드 오류, db 이름 오류 |
| 위와 동일 | **pom.xml의 2가지 모듈(JPA, 커넥터)을 주석 해제하지 않은 경우** |

### ⑤ VS Code MySQL 확장 설치

- 확장에서 **mysql 검색 후 설치** → 좌측 Database 버튼 활성화
- Host `127.0.0.1`, Port `3306`, Username `root`, Database `spring` 입력 후 SAVE → 연결
- 빈 데이터베이스가 보이면 성공
- 이후 서버 상태 확인, dump/import 백업, Open in terminal 등 **관리 툴로 계속 사용**한다

## 4. 구조 변경 — 계층별 패키지 분리

### 왜 나누나

지금까지는 `demo` **단일 폴더**에 모든 파일이 있었다. 기능이 늘어나면 관리가 안 되므로 **패키지를 세분화**한다.
잘 알려진 모델이 **MVC 모델**이다.

| 계층 | 폴더 | 역할 |
| ---- | ---- | ---- |
| **M** : model/domain | `model/domain` | 객체 클래스 — 엔티티, **DB 테이블 구조** |
| **V** : view | `templates` (기존 유지) | 화면 |
| **C** : controller | `controller` | 요청/응답 흐름 제어·반환 |
| Service | `model/service` | **중간 로직 처리(데이터 가공)** |
| Repository | `model/repository` | **DB 연결/접근(쿼리)** |

> 참고 : **DTO** 는 계층간 데이터 교환(보안)을 담당하며 일반적으로 MODEL에 포함된다.

### 변경된 폴더 구조

```
src/main/java/com/example/demo/
├── controller/
│   └── DemoController.java      ← 기존 파일을 여기로 이동
├── model/
│   ├── domain/
│   │   └── TestDB.java          ← 엔티티 (DB 테이블 구조)
│   ├── repository/
│   │   └── TestRepository.java  ← DB 접근
│   └── service/
│       └── TestService.java     ← 비즈니스 로직
└── DemoApplication.java
```

> 파일을 옮기면 **`package` 선언도 같이 바꿔야 한다.**
> `package com.example.demo;` → `package com.example.demo.controller;`

### 전체 처리 흐름 (핵심)

```
웹 브라우저
   │ ① HTTP 요청
   ▼
Controller  @Controller     ← DemoController.java   (URL 매핑, 파라미터 수집, Service 호출)
   │ ② 메서드 호출
   ▼
Service     @Service        ← TestService.java      (데이터 가공, 트랜잭션 관리)
   │ ③ 메서드 호출
   ▼
Repository  @Repository     ← TestRepository.java   (JPA Repository, 쿼리 생성/실행)
   │ ④ JPA 호출
   ▼
JPA (Hibernate)             ← EntityManager         (SQL 자동 생성, 영속성 관리)
   │ ④ SQL 실행
   ▼
MySQL (spring)
```

결과는 다시 ⑤ → ⑥ → ⑦ → ⑧ 순서로 거꾸로 올라와 화면(JSON/HTML)으로 응답된다.
**핵심은 컨트롤러, 서비스, 리포지토리 세 가지다.**

## 5. 테스트 페이지 만들기

### ① 엔티티 클래스 — `model/domain/TestDB.java`

**데이터베이스 구조(테이블)를 자바 클래스로 작성**한다. 이 클래스가 곧 테이블이 된다.

```java
package com.example.demo.model.domain;

import jakarta.persistence.*;
import lombok.Data;

@Entity // TestDB라는 객체와 DB 테이블을 매핑. JPA가 관리
@Table(name = "testdb") // 테이블 이름은 testdb
@Data // set/get/tostring 등 필수 메서드 자동 생성
public class TestDB {
    @Id // 해당 변수가 PK
    @GeneratedValue(strategy = GenerationType.IDENTITY) // 값이 없어도 자동으로 할당
    private Long id;

    @Column(nullable = true) // 테이블의 컬럼 설정 값을 명시
    private String name;
}
```

| 어노테이션 | 역할 |
| ---------- | ---- |
| `@Entity` | 이 객체와 DB 테이블을 매핑한다. JPA가 관리 |
| `@Table(name = "testdb")` | 테이블 이름 지정 |
| `@Data` | **롬복** — getter/setter/toString 등을 자동 생성 |
| `@Id` | 해당 변수가 PK(기본키) |
| `@GeneratedValue(IDENTITY)` | 값이 없어도 자동으로 번호 할당 (auto_increment) |
| `@Column(nullable = true)` | 컬럼 설정 값 명시 |

### ② 리포지토리 — `model/repository/TestRepository.java`

**데이터베이스 제어 기능**을 작성한다. 클래스가 아니라 **인터페이스**이며, `JpaRepository` 를 상속받는 것만으로 DB 제어가 된다.

```java
package com.example.demo.model.repository;

import org.springframework.data.jpa.repository.JpaRepository; // JPA 필수 등록
import org.springframework.stereotype.Repository; // 빈 등록
import com.example.demo.model.domain.TestDB; // 도메인 연동

@Repository // 리포지토리 등록
public interface TestRepository extends JpaRepository<TestDB, Long> {

    // Find all TestDB entities by a name
    TestDB findByName(String name);
}
```

- `JpaRepository<TestDB, Long>` — **<엔티티 타입, PK 타입>**
- `findByName` 처럼 **메서드 이름만 규칙대로 적으면 JPA가 쿼리를 자동 생성**한다

`JpaRepository` 가 기본 제공하는 주요 메서드

| 메서드 | 설명 |
| ------ | ---- |
| `findAll()` | 전체 조회 (SELECT * FROM testdb) |
| `findAll(Sort sort)` | 정렬하여 전체 조회 |
| `findAll(Pageable pageable)` | 페이징 조회 |
| `findById(ID id)` | PK로 1건 조회, 없으면 `Optional.empty()` |
| `existsById(ID id)` | PK 존재 여부 |
| `count()` | 전체 행 개수 |
| `save(S entity)` | 저장. PK가 없거나 새 엔티티면 INSERT, 있으면 UPDATE(merge) |
| `saveAll(Iterable<S>)` | 여러 건 저장 |
| `saveAndFlush(S entity)` | 저장 후 즉시 DB에 반영(flush) |
| `flush()` | 영속성 컨텍스트의 변경 내용을 DB에 반영 |
| `deleteById(ID id)` | PK로 삭제 |
| `deleteAll()` | 전체 삭제 |
| `deleteAllInBatch()` | 한 번의 쿼리로 전체 삭제 |

### ③ 서비스 — `model/service/TestService.java`

**주요 기능(로직)** 을 작성한다.

```java
package com.example.demo.model.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import com.example.demo.model.domain.TestDB;
import com.example.demo.model.repository.TestRepository;

@Service // 서비스 등록, 자동 등록됨
public class TestService {
    @Autowired // 객체 의존성 주입 DI(컨테이너 내부 등록)
    private TestRepository testRepository;

    public TestDB findByName(String name) { // 이름 찾기
        return (TestDB) testRepository.findByName(name);
    }
}
```

**의존성 주입(DI)이란?**

| 구분 | 설명 |
| ---- | ---- |
| 의존성 주입 X (강한 결합) | 학급이 선생님을 **직접 요구** — 바꾸려면 코드를 고쳐야 함 |
| 의존성 주입 O (약한 결합) | 학급이 **스프링에게 간접 요구**, 스프링이 선생님을 넣어줌 |

`@Autowired` 를 붙이면 스프링이 알아서 객체를 찾아 넣어준다.

```
스캔(빈 등록) → @Autowired 발견 → 타입 기반 빈 검색 → 의존성 주입 → 사용 가능 상태
```

세 어노테이션 모두 `@Component` 에서 파생된다.

| 어노테이션 | 계층 |
| ---------- | ---- |
| `@Controller` | Spring MVC presentation layer |
| `@Service` | Business layer |
| `@Repository` | Persistence/Data Access Layer |

### ④ 컨트롤러 — 기존 `DemoController.java` 에 추가

```java
import com.example.demo.model.service.TestService; // 최상단 서비스 클래스 연동 추가

// 클래스 하단 작성
@Autowired
TestService testService; // DemoController 클래스 아래 객체 주입

// 하단에 맵핑 이어서 추가
@GetMapping("/testdb")
public String getAllTestDBs(Model model) {
    TestDB test = testService.findByName("홍길동");
    model.addAttribute("data4", test);
    System.out.println("데이터 출력 디버그 : " + test);
    return "testdb";
}
```

> 에러가 나면 **의존성 주입 등에 필요한 import 추가**를 확인한다.

### ⑤ 뷰 — `templates/testdb.html`

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>데이터베이스 테스트</title>
</head>
<body>
    <h1>User List</h1>
    <p>아이디(기본키) : <span th:text="${data4.id}"></span></p>
    <p>이름 : <span th:text="${data4.name}"></span></p>
</body>
</html>
```

### ⑥ 서버 재시작 후 DB 확인

저장 후 서버를 **정지했다가 다시 실행**한다. 내가 작성한 엔티티 클래스를 JPA가 인식해서
**testdb 테이블이 자동 생성**된다 — 테이블 객체와 DB가 자동 맵핑된 것이다.

```
Hibernate: create table testdb (id bigint not null auto_increment, name varchar(255), primary key (id)) engine=InnoDB
```

`localhost:8080/testdb` 에 접속하면 **데이터베이스는 OK 인데 데이터가 없어서** 빈 화면 또는 에러 페이지가 출력된다.

### ⑦ 직접 사용자 추가하기

VS Code MySQL 확장에서 `testdb` 우클릭 → **SQL Template → INSERT** 클릭 → 수정 후 Run

```sql
insert into testdb (id, name) values (1, '홍길동');
```

다시 `localhost:8080/testdb` 에 접속(새로고침)하면 입력된 키와 이름이 보인다.

### ⑧ 다수 사용자 출력하기 (오늘의 문법 : `th:each`)

한 명이 아니라 **전체 목록**을 출력하도록 고친다. 기존 코드는 주석 처리한다.

`TestService.java`

```java
public List<TestDB> findAll() {
    return testRepository.findAll();
}
```

`DemoController.java`

```java
List<TestDB> users = testService.findAll();
model.addAttribute("users", users);
```

`testdb.html` — **`th:each` 로 `<tr>` 을 반복 처리**한다. `user : ${users}` 에서 `users`가 리스트(컬렉션) 속성 이름이다.

```html
<table border="1">
    <tr th:each="user : ${users}">
        <td th:text="${user.id}"></td>
        <td th:text="${user.name}"></td>
    </tr>
</table>
```

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| JPA | 쿼리가 아니라 **메서드로 DB 제어**, SQL은 JPA가 자동 생성 |
| 구현체 | **하이버네이트(Hibernate)** |
| 커넥터 | JPA에 MySQL 드라이버는 **없다** → `mysql-connector-j` 별도 추가 |
| `ddl-auto=update` | 엔티티 클래스를 읽어 **테이블 자동 생성** |
| 연결 성공 신호 | 터미널의 **`HikariPool-1 - Start completed`** |
| 계층 구조 | Controller → Service → Repository → JPA → DB |
| `@Autowired` | 의존성 주입(DI) — 약한 결합 |
| `th:each` | 리스트를 반복 출력 |

---

# 4주차 과제

## 문제 — 사용자 정보 수정 및 출력하기

1. **엔티티 클래스(도메인)를 수정한다** — 현재 이름밖에 없으므로 **나이, 성별 컬럼을 추가**한다
2. **VS CODE의 MySQL 확장을 활용**해 각 사용자의 정보를 db에서 직접 추가한다 (INSERT 문 활용)
3. **뷰를 수정한다** — `testdb.html` 을 수정 후 출력한다

## 풀이 순서

### 1단계. 엔티티 클래스에 나이·성별 컬럼 추가

`TestDB.java` 에 필드 2개를 추가한다. **필드만 추가하면 `ddl-auto=update` 가 테이블 컬럼을 알아서 늘려준다.**

```java
@Column(nullable = true) // 4주차 연습문제 : 나이 컬럼 추가
private Integer age;

@Column(nullable = true) // 4주차 연습문제 : 성별 컬럼 추가
private String gender;
```

서버를 재시작하면 컬럼이 추가된 것을 확인할 수 있다.

```
+--------+--------------+------+-----+---------+----------------+
| Field  | Type         | Null | Key | Default | Extra          |
+--------+--------------+------+-----+---------+----------------+
| id     | bigint       | NO   | PRI | NULL    | auto_increment |
| age    | int          | YES  |     | NULL    |                |
| gender | varchar(255) | YES  |     | NULL    |                |
| name   | varchar(255) | YES  |     | NULL    |                |
+--------+--------------+------+-----+---------+----------------+
```

> **중요** : 자바의 `Integer age` 가 DB에서는 `int` 로, `String gender` 가 `varchar(255)` 로 매핑된다.
> 내가 SQL을 한 줄도 쓰지 않았는데 **JPA가 자바 타입을 보고 컬럼 타입을 정해준 것**이다.

### 2단계. MySQL 확장에서 사용자 직접 추가

`testdb` 우클릭 → SQL Template → **INSERT** → 수정 후 Run

```sql
insert into testdb (name, age, gender) values
  ('홍길동', 25, '남'),
  ('아저씨', 40, '남'),
  ('김영희', 30, '여'),
  ('이철수', 22, '남');
```

> `id` 는 `@GeneratedValue(IDENTITY)` 덕분에 **적지 않아도 자동으로 1, 2, 3, 4가 할당**된다.

SELECT 한 결과

```
+----+------+--------+-----------+
| id | age  | gender | name      |
+----+------+--------+-----------+
|  1 |   25 | 남     | 홍길동    |
|  2 |   40 | 남     | 아저씨    |
|  3 |   30 | 여     | 김영희    |
|  4 |   22 | 남     | 이철수    |
+----+------+--------+-----------+
```

### 3단계. 뷰를 수정해 4개 열로 출력

`testdb.html` 의 표에 **제목 행과 나이·성별 열을 추가**한다.

```html
<table border="1">
    <tr>
        <th>아이디</th>
        <th>이름</th>
        <th>나이</th>
        <th>성별</th>
    </tr>
    <tr th:each="user : ${users}">
        <td th:text="${user.id}"></td>
        <td th:text="${user.name}"></td>
        <td th:text="${user.age}"></td>
        <td th:text="${user.gender}"></td>
    </tr>
</table>
```

- 제목 행(`<th>`)은 **`th:each` 밖에** 두어야 한다. 안에 넣으면 사람 수만큼 제목이 반복된다
- `${user.age}` 는 실제로는 엔티티의 **`getAge()` 를 호출**하는 것이다. 롬복 `@Data` 가 만들어 준 메서드다

**실행 결과 — http://localhost:8080/testdb**

![4주차 과제 실행 결과](docs/images/week4-testdb.png)

## 결과 정리

| 단계 | 수정한 파일 | 계층 |
| ---- | ----------- | ---- |
| 1 | `model/domain/TestDB.java` | 영속 계층 — 컬럼 2개 추가 |
| 2 | (MySQL 확장에서 INSERT) | 데이터베이스 |
| 3 | `templates/testdb.html` | 프레젠테이션 계층 — 4개 열 표 |

이 과제로 확인한 것은 **엔티티 클래스만 고치면 테이블 구조가 따라 바뀐다는 점**(`ddl-auto=update`),
그리고 **데이터를 추가·출력하려면 도메인 → DB → 뷰 세 곳이 맞물려야 한다는 점**이다.

---

# 5주차 수업 내용

5주차는 **로그인/로그아웃을 구현하고, 비밀번호를 BCrypt로 암호화해서 저장**하는 것이 목표다.
4주차까지는 DB에서 값을 읽어오기만 했다면, 이번 주부터는 **누가 접속했는지 확인하고 페이지를 잠근다.**

## 1. 웹 보안 — 왜 로그인인가

**해킹의 시작은 대부분 "로그인"이다.** OWASP Top 10 (2025) 중 오늘 다루는 항목은 2개다.

| 순위 | 항목 | 내용 |
| ---- | ---- | ---- |
| **A01** | 접근 제어 실패 (Broken Access Control) | 로그인 없이 회원·관리자 페이지 접근, URL을 통한 중요 정보 조회 |
| **A07** | 인증 실패 (Authentication Failures) | 인증 기능 자체의 결함 |

### 인증(Authentication) vs 인가(Authorization)

| 구분 | 질문 | 비유 | 내용 |
| ---- | ---- | ---- | ---- |
| **인증** (5주차) | **"너 누구야?"** | 공항 : 신분증 확인 | 로그인 (아이디 + 비밀번호) |
| 인가 (6주차) | "너 이거 해도 돼?" | 공항 : 탑승권·좌석 등급 | 권한 (USER / ADMIN) |

> **인증을 통과해야 인가를 검사할 수 있다.** (인증 → 인가 순서)

## 2. 비밀번호 저장 — 암호화 vs 해시

### 평문 저장은 왜 안 되나

개인정보의 안전성 확보조치 기준에 따라 **비밀번호는 일방향 암호화(해시)하여 저장**해야 한다.

| ✗ 평문 저장 | | ✓ BCrypt 해시 저장 | |
| --- | --- | --- | --- |
| username | password | username | password |
| student1 | 1234 | student1 | `$2a$10$NVoiGbQT...` |
| student2 | 1234 | student2 | `$2a$10$EBmnieSd...` |

같은 비밀번호 `1234`라도 **평문은 그대로 노출되지만, BCrypt는 매번 다른 값**이 된다.

### 암호화와 해시는 다르다

- **암호화** : 복호화 가능 → **키가 털리면 끝**
- **해시** : 되돌릴 수 없음 → 비밀번호 저장용

| 항목 | BCrypt | SHA-256 |
| ---- | ------ | ------- |
| 종류 | 단방향 해시 (암호학적 해시 함수) | 단방향 해시 (암호학적 해시 함수) |
| Salt 적용 | **자동 적용** (매번 무작위 Salt 생성) | 기본적으로 없음 (따로 붙여야 함) |
| 느린가 빠른가 | **일부러 느리게 설계됨** (brute-force 방어) | 엄청 빠름 (파일 무결성 검증용) |
| 사용 목적 | 주로 비밀번호 저장용 | 데이터 무결성 검사, 디지털 서명 |
| 출력 길이 | 60자 문자열 (보통 `$2a$` 로 시작) | 256비트 (64글자 헥사) |

### BCrypt 해시 구조 (60자)

```
$2a$ 10$ NVoiGbQTms7n8bJ2PZszWu Ug7c333QXBefQL7fyD4Eos1BooOBS4m
 │    │            │                          │
알고리즘 cost      솔트 22자                  해시 31자
버전 2a  2^10 반복  매번 랜덤 → 같은 비번도    되돌릴 수 없음
                   다른 결과                  → matches() 로만 비교
```

> **해시도 안전하지 않다?** MD5, SHA-1은 대입 공격에 취약하다.
> 그래서 **BCrypt, Argon2** 같은 "느린 해시 + 솔트"를 쓴다.

## 3. 로그인 방식의 변화

| 방식 | 시기 | 내용 |
| ---- | ---- | ---- |
| **세션(Session)** | **오늘 실습** | 서버가 로그인 저장, 브라우저는 **JSESSIONID** 쿠키. 전통적인 웹 사이트(Thymeleaf, JSP) |
| 토큰(JWT) | 7주차~ | 서버 저장 X, 앱 · REST API |
| 소셜 로그인(OAuth2) | - | 카카오 · 네이버 · 구글 로그인 |
| 패스키(Passkey) | 확산 중 | 지문 · 얼굴 인증, 비밀번호 없음 |

세션 방식의 동작

```
1. 요청           →  서버
2.                   세션ID 발급
3. 응답 🍪        ←  cookie에 세션ID 저장 (JSESSIONID)
4. 요청 🍪        →  세션ID가 담겨있는 cookie
5.                   세션ID 확인, 해당 세션에 관련된 정보 확인
```

**Spring Security** 는 스프링 공식 보안 프레임워크이며, 부트 4.x 에서는 시큐리티 7.1.x 를 사용한다.

## 4. 의존성 모듈 추가

`pom.xml` 에 2개를 추가하고 **새로고침(Reload)** 한다.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.thymeleaf.extras</groupId>
    <artifactId>thymeleaf-extras-springsecurity6</artifactId>
</dependency>
```

> ⚠️ pom.xml을 저장해도 VS Code는 자동으로 다시 읽지 않는다.
> `pom.xml` 우클릭 → **Reload Projects** 를 해야 클래스패스에 반영된다.

### 보안 모듈 추가 후 서버를 재시작하면

- **메인·CSS 포함 모든 페이지가 잠긴다** → 시큐리티는 **기본이 전부 잠금**
- 터미널에 `generated security password` 가 출력된다
- 아이디 `user` + 그 비밀번호로 로그인 가능

```
Using generated security password: 4d26a72d-e0e2-4552-a78c-eea66bb265f0
```

### 필터(Filter) 기반 보안

요청이 **컨트롤러에 도착하기 전에** 검사한다. 여러 보안 필터가 체인(사슬)처럼 연결되어 있다.

```
브라우저 HTTP 요청
   ↓
┌─ SecurityFilterChain ───────────────────────────────────────────┐
│ CsrfFilter → UsernamePassword        → LogoutFilter → Authorization│
│ CSRF 토큰     AuthenticationFilter     POST /logout    Filter      │
│ 검사          POST /login 처리         처리            URL 권한 검사 │
└─────────────────────────────────────────────────────────────────┘
   ↓ 통과                              ✗ 실패 → 302 로그인 화면 / 403 거부
DispatcherServlet → @Controller (통과한 요청만)
```

> **CSRF** : 다른 사이트가 내 쿠키로 몰래 POST 할 수 있는 공격.
> 그래서 폼에 `th:action` 을 쓰면 **hidden `_csrf` 토큰이 자동 삽입**된다.

## 5. 구조 변경 — 오늘 작성할 파일 6개

```
com/example/demo/
├── config/
│   └── SecurityConfig.java      ← 보안 설정 (새 폴더)
├── controller/
│   ├── DemoController.java
│   └── MemberController.java    ← 로그인·가입 요청
├── model/
│   ├── domain/
│   │   ├── Member.java          ← 엔티티
│   │   └── TestDB.java
│   ├── dto/
│   │   └── MemberForm.java      ← DTO (새 폴더)
│   ├── repository/
│   │   ├── MemberRepository.java ← DB 접근
│   │   └── TestRepository.java
│   └── service/
│       ├── MemberService.java   ← 가입(암호화) · 로그인 조회
│       └── TestService.java
└── DemoApplication.java
```

### 로그인 전체 흐름 (핵심)

```
① 브라우저          POST /login (username, password)          ← login.html
       ↓
② Security Filter   UsernamePasswordAuthenticationFilter      ← 시큐리티 제공
       ↓
③ Provider          AuthenticationManager / DaoAuthenticationProvider  ← 시큐리티 제공
       ↓
④ Service           loadUserByUsername()                      ← MemberService.java (우리가 구현)
       ↓
⑤ Repository        findByUsername()                          ← MemberRepository.java
       ↓
⑥ MySQL             member 테이블 $2a$10$...
       ↓
⑦ PasswordEncoder.matches(입력 비번, DB 해시)
       ↓
   성공 → 세션 저장 + JSESSIONID → /        실패 → /login?error
```

## 6. 보안 설정 — SecurityConfig

`config` 폴더에 `SecurityConfig.java` 를 생성한다.

```java
@Configuration // 스프링 설정 클래스 등록
@EnableWebSecurity // 스프링 시큐리티 활성화
public class SecurityConfig {

    @Bean // 비밀번호 암호화 객체 등록 (BCrypt 해시)
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean // 보안 필터 체인 등록
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth // 1. URL 접근 규칙 (인가)
                .requestMatchers("/", "/hello", "/detailed_web.html",
                                 "/login", "/signup", "/error").permitAll()
                .requestMatchers("/css/**", "/js/**", "/images/**", "/fonts/**").permitAll()
                .anyRequest().authenticated())
            .formLogin(form -> form // 2. 폼 로그인 설정 (인증)
                .loginPage("/login")
                .defaultSuccessUrl("/")
                .failureUrl("/login?error")
                .permitAll());
        return http.build();
    }
}
```

### 설정별 의미

| 설정 | 의미 |
| ---- | ---- |
| `permitAll()` | 누구나 접근 (메인, 상세, 로그인, 가입) |
| `/css/**` 등 | 정적 리소스 허용 (**빠지면 디자인 깨짐**) |
| `anyRequest().authenticated()` | 나머지 전부 로그인 필요 → `/testdb` |
| `loginPage("/login")` | 기본 화면 대신 우리 로그인 화면 |
| `defaultSuccessUrl("/")` | 성공 시 메인 (원래 가려던 곳 우선) |
| `failureUrl("/login?error")` | 실패 시 에러 파라미터 |

### 위에서부터 순서대로 검사한다

```
GET /                      → permitAll()       → 200 메인 화면
GET /css/bootstrap.min.css → permitAll()       → 200 디자인 적용
GET /detailed_web.html     → permitAll()       → 200 상세 페이지
GET /login , /signup       → permitAll()       → 200 로그인·가입
GET /testdb (비로그인)      → authenticated()   → 302 → /login
GET /testdb (로그인)        → authenticated()   → 200 회원 목록
```

> `anyRequest()` 는 **항상 마지막**에 와야 한다. 처음 일치한 규칙이 적용되기 때문이다.

### 람다 DSL 문법

| 구분 | 내용 |
| ---- | ---- |
| 매개변수 자동 주입 | `@Bean` 메서드의 매개변수(예: `HttpSecurity http`)는 스프링이 자동으로 삽입 |
| 람다 DSL 사용 | `.and()` 로 이어 쓰는 방식은 6.x에서 사용 중단, **7.x에서 제거** → 람다 방식으로 작성 |

## 7. 요청 페이지 — MemberController

`controller` 폴더에 `MemberController.java` 를 생성한다.

```java
@Controller // 컨트롤러 어노테이션 명시
public class MemberController {

    @GetMapping("/login") // 로그인 화면 (POST /login 은 시큐리티가 처리)
    public String login() {
        return "login"; // login.html 연결
    }

    @GetMapping("/signup") // 회원가입 화면
    public String signupForm() {
        return "signup"; // signup.html 연결
    }
}
```

> **중요** : `loginPage("/login")` 을 지정하는 순간 시큐리티의 기본 로그인 화면은 사라진다.
> 그래서 GET `/login` 을 처리할 컨트롤러가 **반드시 있어야 한다.** 없으면 404가 난다.

**실행 결과 — 메인 우측 상단 (로그인 전)**

![로그인 전 네비게이션](docs/images/week5-nav-before.png)

**실행 결과 — http://localhost:8080/login**

![로그인 화면](docs/images/week5-login.png)

## 8. 회원 엔티티 — Member

`domain` 폴더에 `Member.java` 를 생성한다. 다수 테이블이 생성될 수 있기 때문에 파일로 분리한다.

```java
@Entity // Member 객체와 DB 테이블을 매핑. JPA가 관리
@Table(name = "member") // 테이블 이름은 member
@Data // set/get/tostring 등 필수 메서드 자동 생성
public class Member {
    @Id // 해당 변수가 PK
    @GeneratedValue(strategy = GenerationType.IDENTITY) // 자동 증가
    private Long id;

    @Column(nullable = false, unique = true, length = 50) // 아이디 : 중복 불가
    private String username;

    @Column(nullable = false) // 비밀번호 : BCrypt 암호화 값(60자)
    private String password;

    @Column(nullable = false, length = 50) // 이름
    private String name;

    @Column(nullable = false, length = 20) // 권한 : USER (6주차 ADMIN)
    private String role;
}
```

### 4주차 TestDB 와 비교

| 4주차 TestDB | 5주차 Member |
| ------------ | ------------ |
| id (직접 입력) | **id 자동 증가** |
| nullable = true | **nullable = false** |
| - | **unique = true (아이디)** |
| - | role (권한, 6주차) |

> `username` 은 **로그인 아이디**다. 중복되면 누구인지 알 수 없으므로 `unique = true` 가 필수다.

## 9. 회원 리포지토리 — MemberRepository

```java
@Repository // 리포지토리 등록
public interface MemberRepository extends JpaRepository<Member, Long> {
    // SELECT * FROM member WHERE username = ?
    Optional<Member> findByUsername(String username);

    // 아이디 중복 확인 (존재하면 true)
    boolean existsByUsername(String username);
}
```

| 메서드 이름 | 자동 생성 SQL |
| ----------- | ------------- |
| `findByUsername(u)` | `WHERE username = ?` |
| `existsByUsername(u)` | 존재 여부 true/false |

> **메서드 이름 규칙만 지키면 JPA가 SQL을 대신 만든다.**
> `Optional` 은 회원이 없을 수도 있으므로 null 대신 안전하게 쓰기 위함이다 (자바 8, NPE 방지).

## 10. 가입 데이터 — DTO (MemberForm)

`model` 아래 `dto` 폴더를 생성하고 `MemberForm.java` 를 만든다.

```java
@Data // set/get/tostring 등 필수 메서드 자동 생성
public class MemberForm { // 회원가입 화면 → 컨트롤러로 전달되는 데이터
    private String username;        // input name="username"
    private String password;        // input name="password"
    private String passwordConfirm; // input name="passwordConfirm"
    private String name;            // input name="name"
}
```

### 왜 엔티티(Member)를 바로 안 쓰나?

- 화면 데이터와 DB 필드가 다른 경우가 있다
- **보안 : 권한 조작 방지** — `role=ADMIN` 을 몰래 전송해도 **필드가 없으면 무시**된다

| 필드 | 가입 화면(폼) | DB(Member) |
| ---- | ------------- | ---------- |
| username, password, name | 있음 | 있음 |
| passwordConfirm | 있음 | **없음** (확인용일 뿐 저장 안 함) |
| role | **없음** | 있음 (서버가 USER로 지정) |

> **폼의 `name` 속성 = DTO 필드 이름** 이면 자동으로 저장된다(바인딩).

## 11. 회원가입 서비스 — MemberService

```java
@Service // 서비스 등록
public class MemberService {
    @Autowired
    private MemberRepository memberRepository;

    @Autowired // SecurityConfig 에 등록한 BCryptPasswordEncoder 주입
    private PasswordEncoder passwordEncoder;

    public Member signup(MemberForm form) { // 회원가입
        if (memberRepository.existsByUsername(form.getUsername())) { // ① 중복 확인
            throw new IllegalArgumentException("이미 사용 중인 아이디입니다.");
        }
        Member member = new Member();
        member.setUsername(form.getUsername());
        member.setPassword(passwordEncoder.encode(form.getPassword())); // ② ★ 암호화
        member.setName(form.getName());
        member.setRole("USER"); // ③ 기본 권한
        return memberRepository.save(member); // INSERT
    }
}
```

| 단계 | 내용 |
| ---- | ---- |
| ① 중복 확인 | `existsByUsername` → 예외 발생 |
| ② **★ 암호화** | `passwordEncoder.encode()` : `1234` → `$2a$10$...` |
| ③ 저장 | `role = USER` 기본 권한, `save()` → INSERT |

> `@Autowired` 는 **바로 아래 한 개의 필드에만** 적용된다. 없으면 NPE 발생.

## 12. 회원가입 컨트롤러

기존 `MemberController.java` 에 추가한다.

```java
@Autowired
MemberService memberService; // 클래스 상단에 객체 주입

@PostMapping("/signup") // 회원가입 처리
public String signup(MemberForm memberForm, Model model) {
    try {
        memberService.signup(memberForm);
    } catch (IllegalArgumentException e) { // 중복 아이디 등
        model.addAttribute("error", e.getMessage()); // ${error}
        return "signup"; // 입력값 유지한 채 다시 가입 화면
    }
    return "redirect:/login?signup"; // 성공 → 로그인 화면
}
```

**실행 결과 — http://localhost:8080/signup**

![회원가입 화면](docs/images/week5-signup.png)

### 가입 테스트 : `student1 / 123123`, `student2 / 123123`

**같은 비밀번호로 두 명을 가입**시킨 결과다.

![member 테이블 조회 결과](docs/images/week5-member-table.png)

```
id | name   | password                                                     | role | username
 1 | 홍길동 | $2a$10$AvKrnMZmJuKdr1SwMCeHqeruhglbbbE6/zgg1YbLjGuQKuNFFQHZm | USER | student1
 2 | kim    | $2a$10$ZQDlFetAQtMOBb6RCOVueOW3OSrctTpe/inLoRu93sXRkYxhiWrje | USER | student2
```

> 비밀번호가 **둘 다 `123123` 인데 해시가 완전히 다르다.**
> BCrypt가 매번 다른 **랜덤 솔트**를 붙여 계산하기 때문이다. 평문 저장이었다면 둘 다 똑같이 보였을 것이다.

## 13. 로그인 연결 — UserDetailsService

기존 `MemberService.java` 에 **`implements UserDetailsService`** 를 추가한다.
시큐리티에 **회원 조회 방법**을 제공하는 부분이다.

```java
@Service
public class MemberService implements UserDetailsService { // 로그인을 위한 인터페이스 제공
    // ... 기존 코드 유지 ...

    @Override // 로그인 시 시큐리티가 자동 호출
    public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {
        Member member = memberRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("회원 없음 : " + username));

        return User.builder() // 시큐리티용 사용자 객체로 변환
                .username(member.getUsername())
                .password(member.getPassword()) // 암호화 값 → matches()로 비교
                .roles(member.getRole())        // USER → ROLE_USER
                .build();
    }
}
```

- **비밀번호 비교 코드는 직접 작성하지 않는다** → 시큐리티가 자동 비교
- 없는 아이디 → `UsernameNotFoundException` → `/login?error`

### matches() 한 번에 일어나는 일

우리는 **사용자 조회만** 구현하고, 비교·실패 처리·세션 저장은 시큐리티가 담당한다.

| 구분 | 문제 상황 | 시큐리티의 처리 |
| ---- | --------- | --------------- |
| **타이밍 공격 방지** | `equals()`는 다른 글자를 만나면 바로 멈춤 → 앞부분이 많이 맞을수록 응답이 늦어져 값을 한 글자씩 추측 가능 | `matches()` 가 항상 끝까지 비교하는 **고정 시간 비교** 사용 |
| **계정 존재 여부 숨김** | 아이디 없음은 빠르고, 있음은 BCrypt 연산으로 느림 → 시간 차이로 가입 아이디 파악 가능 | 아이디가 없어도 **가짜 BCrypt 연산을 수행해 응답 시간 통일**, 오류 메시지도 통일 |
| **역할 분리** | 로그인 기능마다 직접 구현하면 보안 수준이 제각각 | 개발자는 사용자 조회(`UserDetailsService`)만 구현 |

## 14. 로그인 테스트

서버를 재시작하면 터미널에서 **`generated security password` 가 사라진다.** 우리 회원 DB를 쓴다는 뜻이다.

| 시나리오 | 결과 |
| -------- | ---- |
| 틀린 비밀번호 | `302 → /login?error` (오류 메시지) |
| 정상 로그인 (`student1 / 123123`) | `302 → /` |
| 로그인 후 메인 | **student1님 + 로그아웃** 표시 |
| 로그인 후 `/testdb` | `200` 회원 목록 |

**실행 결과 — 로그인 후 메인 화면**

![로그인 후 네비게이션](docs/images/week5-nav-after.png)

### 오늘의 문법 — `sec:` (Thymeleaf Security)

최상단 선언이 있어야 동작한다. **`xmlns:sec` 이 없으면 `sec:` 속성은 그냥 무시된다**(에러도 안 남).

```html
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">
```

```html
<a sec:authorize="isAnonymous()" th:href="@{/login}">로그인</a>
<div sec:authorize="isAuthenticated()">
    <span sec:authentication="name"></span>님
</div>
```

| 구분 | `sec:authorize` | `sec:authentication` |
| ---- | --------------- | -------------------- |
| 역할 | 조건에 따라 태그 출력/삭제 | 로그인 사용자 정보 출력 |
| 예시 | `isAuthenticated()`, `isAnonymous()`, `hasRole('ADMIN')`(6주차) | `name` → 로그인 아이디 |
| 값의 출처 | 시큐리티의 인증 상태 | `loadUserByUsername()` 의 UserDetails |

- 비로그인 : 로그인 버튼만 보임
- 로그인 : 아이디님 + 로그아웃

## 15. 로그아웃 설정

기존 `SecurityConfig.java` 의 `.formLogin(...)` 뒤에 이어서 추가한다.
(주의 : `.permitAll());` 의 마지막 `;` 를 지우고 이어서 작성)

```java
.logout(logout -> logout // 3. 로그아웃 설정
    .logoutUrl("/logout") // 로그아웃 처리 URL (POST)
    .logoutSuccessUrl("/login?logout") // 로그아웃 후 이동
    .invalidateHttpSession(true) // 세션 삭제
    .deleteCookies("JSESSIONID", "remember-me")); // 쿠키 삭제
```

**실행 결과 — 로그아웃 후**

![로그아웃 완료](docs/images/week5-logout.png)

| 확인 항목 | 결과 |
| --------- | ---- |
| 메인에서 로그아웃 클릭 | `302 → /login?logout` "로그아웃 되었습니다." |
| 다시 회원목록 클릭 | `302 → /login` (세션 삭제 확인) |
| F12 → Application → Cookies | JSESSIONID 값 변경 확인 |

> **주소창에 `/logout` 직접 입력(GET)은 동작하지 않는다.**
> CSRF 보호 때문에 로그아웃은 **POST 폼만** 가능하다.

## 16. 전체 테스트 & 오류 해결

처음부터 다시 : **가입 → 로그인 → 회원목록 → 로그아웃 → 차단 확인**

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| 메인 디자인 깨짐 | `/css/**` 등 `permitAll` 누락 |
| 로그인 화면 무한 이동 | `/login` `permitAll` 누락 |
| 가입/로그인 시 403 | `action=` 사용 → **`th:action`** 사용 (CSRF 토큰) |
| 로그인이 계속 실패 | `loadUserByUsername` 미구현, `implements` 누락 |
| `There is no PasswordEncoder mapped for the id "null"` | DB에 평문 비밀번호 → 가입 기능으로 다시 생성 |
| 로그인·로그아웃 버튼 둘 다 보임 | extras 의존성 누락 → `pom.xml` 확인 |

> 참고 : `@Autowired` 필드 주입 경고 → 실무는 **생성자 주입** 권장 (추후 변경)

## 17. GIT 업로드 시 주의 — DB 비밀번호 노출

**그냥 업로드하면 `application.properties` 의 DB 비밀번호가 그대로 노출된다.**

이 저장소는 4주차부터 아래 방식으로 분리해 두었다.

```properties
# application.properties (깃에 올라감)
spring.config.import=optional:file:./local.properties
spring.datasource.password=
```

```properties
# local.properties (.gitignore 등록 → 깃에 안 올라감)
spring.datasource.password=본인_MySQL_비밀번호
```

> PDF는 `application-secret.properties` 를 쓰지만 원리는 같다 —
> **비밀번호를 별도 파일로 빼고, 그 파일을 `.gitignore` 에 등록**하는 것.

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| 인증 vs 인가 | 인증 "너 누구야?"(5주차) → 인가 "너 이거 해도 돼?"(6주차) |
| BCrypt | 단방향 해시 + **자동 랜덤 솔트** → 같은 비번도 매번 다른 값 |
| 시큐리티 기본값 | **전부 잠금** → `permitAll()` 로 열어줘야 함 |
| 필터 기반 | 컨트롤러 도착 **전에** 검사 |
| `anyRequest()` | 항상 마지막 (위에서부터 순서대로 검사) |
| DTO를 쓰는 이유 | 화면 ↔ DB 분리, **권한 조작 방지** |
| 우리가 구현할 것 | `loadUserByUsername()` **사용자 조회만** |
| 비밀번호 비교 | 직접 구현 X → `matches()` 가 고정 시간 비교 |
| `xmlns:sec` | 선언 없으면 `sec:` 속성이 **조용히 무시됨** |
| 로그아웃 | **POST만** 가능 (CSRF 보호) |

---

# 5주차 과제

## 문제 — 로그인 기능 개선하기

### ① 로그인 상태 유지 (remember-me)

- `login.html` 체크박스는 이미 제공됨
- `SecurityConfig` 로그아웃 설정 뒤에 **`.rememberMe()` 추가**
  - 힌트 : `key("비밀키")`, `tokenValiditySeconds(7일)`
- 확인 : **브라우저 종료 후 재접속 → 로그인 유지**

### ② 비밀번호 확인 검증

- `signup()` 에서 **password ↔ passwordConfirm 비교**
- 다르면 **"비밀번호가 일치하지 않습니다."** 출력
- **DB 에 저장되지 않아야 함**

## 풀이 순서

### 1단계. remember-me 추가 — SecurityConfig

`.logout(...)` 뒤에 이어서 작성한다.

```java
.rememberMe(remember -> remember // 5주차 연습문제 ① : 로그인 상태 유지
    .key("first-portfolio-remember-me-key") // 쿠키 서명용 비밀키
    .tokenValiditySeconds(60 * 60 * 24 * 7)); // 7일 유지
```

| 설정 | 의미 |
| ---- | ---- |
| `key(...)` | 쿠키 위조를 막기 위한 **서명용 비밀키**. 서버만 아는 값이라 이 값이 바뀌면 기존 쿠키는 전부 무효가 된다 |
| `tokenValiditySeconds(604800)` | 쿠키 유효기간 = 7일 (60초 × 60분 × 24시간 × 7일) |

동작 방식

```
☑ 상태 유지        🍪 쿠키              브라우저 종료        재접속
체크 후 로그인  →  remember-me 7일  →  JSESSIONID 삭제  →  자동 로그인 ✓
```

**세션과 remember-me 쿠키는 별개다.** 브라우저를 닫으면 JSESSIONID는 사라지지만,
remember-me 쿠키는 7일간 남아 있어서 다시 접속할 때 시큐리티가 그 쿠키로 **세션을 새로 만들어 준다.**

**검증 결과** — 로그인 시 발급된 쿠키

```
Set-Cookie: JSESSIONID=DF3F74B85F0A1FB2631125B6FE64D46C; Path=/; HttpOnly
Set-Cookie: remember-me=c3R1ZGVudDE6MTc5MTM0ODA3Nzc4MDpTSEEyNTY6MGRiOWJjOGUwMzkw...;
            Expires=Wed, 07 Oct 2026 04:41:17 GMT; Max-Age=604800; Path=/; HttpOnly
```

**세션 쿠키(JSESSIONID)를 버리고 remember-me 쿠키만으로 `/testdb` 에 접속 → `200`**
= 브라우저를 껐다 켠 것과 같은 상황에서 로그인이 유지됨을 확인했다.

> `Max-Age=604800` 이 정확히 7일이다.
> 쿠키 값은 `아이디:만료시각:SHA256:서명` 을 Base64로 인코딩한 것이라, 비밀번호는 들어있지 않다.

### 2단계. 비밀번호 확인 검증 — MemberService

`signup()` 의 **가장 앞**에 넣는다. 중복 확인보다 먼저 막아야 DB 조회조차 하지 않는다.

```java
public Member signup(MemberForm form) {
    // 5주차 연습문제 ② : 비밀번호 확인 검증 (DB 저장 전에 막는다)
    if (form.getPassword() == null || !form.getPassword().equals(form.getPasswordConfirm())) {
        throw new IllegalArgumentException("비밀번호가 일치하지 않습니다.");
    }
    if (memberRepository.existsByUsername(form.getUsername())) {
        throw new IllegalArgumentException("이미 사용 중인 아이디입니다.");
    }
    // ... 이하 기존 코드 ...
}
```

- `IllegalArgumentException` 을 던지면 **이미 만들어 둔 컨트롤러의 `catch` 가 그대로 받는다.**
  따로 컨트롤러를 고칠 필요가 없다 — `model.addAttribute("error", ...)` → `return "signup"`
- `throw` 되는 순간 메서드가 끝나므로 **`save()` 까지 가지 않는다** → DB에 저장 안 됨

**실행 결과 — `student3` / 비밀번호 `123123` / 확인 `999999`**

![비밀번호 불일치 오류](docs/images/week5-signup-error.png)

```
화면      : "비밀번호가 일치하지 않습니다." (아이디·이름은 유지, 비밀번호만 비워짐)
HTTP      : 200 (리다이렉트 없이 가입 화면 유지)
DB 확인   : select count(*) from member where username='student3';  →  0
```

## 결과 정리

| 구분 | 수정한 파일 | 핵심 |
| ---- | ----------- | ---- |
| ① 로그인 상태 유지 | `config/SecurityConfig.java` | `.rememberMe()` — key + 7일 |
| ② 비밀번호 확인 | `model/service/MemberService.java` | `equals()` 비교 후 예외 |

### 전체 동작 확인 (26p 시나리오)

| 단계 | 요청 | 결과 |
| ---- | ---- | ---- |
| 1 | 가입 `student1 / 123123` | `302 → /login?signup` |
| 2 | 틀린 비밀번호로 로그인 | `302 → /login?error` |
| 3 | 정상 로그인 | `302 → /` + **student1님** 표시 |
| 4 | 회원목록 `/testdb` | `200` |
| 5 | 로그아웃 (POST) | `302 → /login?logout` |
| 6 | 로그아웃 후 `/testdb` | `302 → /login` (차단) |
| 7 | 상태 유지 체크 후 로그인 | `remember-me` 쿠키 7일 발급 |
| 8 | 비밀번호 확인 불일치 | 오류 메시지 + DB 저장 0건 |

이 과제로 확인한 것은 **세션과 쿠키는 별개의 저장소라는 점**(하나가 사라져도 다른 하나로 복구 가능),
그리고 **검증은 DB에 닿기 전에 해야 한다는 점**이다.

---

# 6주차 수업 내용

6주차는 **권한(ROLE)에 따라 접근을 제어하고, 관리자 페이지를 분리**하는 것이 목표다.
5주차가 "너 누구야?"(**인증**)였다면, 6주차는 **"너 이거 해도 돼?"(인가)** 다.

## 1. 접근 제어 실패 — OWASP A01

지난 주에 본 OWASP Top 10 중 **A01 접근 제어 실패**가 오늘의 주제다.

| 유형 | 예시 |
| ---- | ---- |
| 관리자 페이지 노출 | `/admin` 을 직접 입력하니 그냥 열림 |
| 남의 정보 조회 (IDOR) | `/order/1001` → `/order/1002` 번호만 바꿈 |
| 권한 상승 | 일반 회원이 요청을 조작해 USER → ADMIN |

**공통 원인은 하나다.** 로그인은 했는데 **권한 검사(인가)를 빼먹은 것**.

> ⚠️ **"메뉴에 안 보이니 괜찮겠지"** → **화면 숨김은 보안이 아니다.**

## 2. 권한 관리 모델

| 모델 | 방식 | 예시 |
| ---- | ---- | ---- |
| **RBAC** (Role-Based) — 오늘 실습 | 사람 → **역할(Role)** → 권한 | USER / MANAGER / ADMIN |
| ABAC (Attribute-Based) | 부서·시간·위치 등 속성 조건 | - |

```
사람(회원)              역할(ROLE)              권한(할 수 있는 일)
student1  ┐
student2  ├──────▶  USER     ──────▶  내 정보 보기
teacher   │         MANAGER  ──────▶  회원목록 보기
admin     ┘         ADMIN    ──────▶  권한 변경 · 회원 삭제
```

> 사람에게 권한을 하나하나 주지 않고 **역할을 부여한다** → 관리가 쉽고 실수가 적다.

- **최소 권한 원칙 (Least Privilege)** : 해킹 당한 후 피해를 최소화한다
- 보안 기능 구현(필수) : 로그인했어도 **요청마다 권한 검사**

### 서비스별 역할 예시

| 서비스 | 역할(ROLE) 예시 |
| ------ | --------------- |
| 쇼핑몰 | 구매자 · 판매자 · 운영자 |
| 학사 시스템 | 학생 · 교수 · 학사 관리자 |
| GitHub 저장소 | Read · Triage · Write · Maintain · Admin |
| **우리 포트폴리오** | **USER · MANAGER · ADMIN** |

- 관리자 화면은 **URL부터 분리** : `/admin/**`
- 위험한 기능(권한 변경·삭제)은 **관리자만**

## 3. 구조 변경 — 오늘 작성할 파일 4개

```
com/example/demo/
├── config/
│   └── SecurityConfig.java      (M) URL 권한 규칙, 메서드 보안 ON
├── controller/
│   ├── AdminController.java     (U) 관리자 전용 컨트롤러 (신규)
│   └── MemberController.java    (M) /mypage 추가
└── model/service/
    └── MemberService.java       (M) 조회 · 권한 변경 · 삭제 추가

resources/templates/
├── admin/members.html   (U)  회원 관리
├── error/403.html       (U)  접근 거부
├── mypage.html          (U)  내 정보
└── index.html           (M)  권한별 메뉴
```

> **엔티티·리포지토리·DTO 는 그대로 유지!** 5주차에 만든 `Member.role` 컬럼을 오늘 사용한다.
> `JpaRepository` 기본 메서드(`findAll` · `findById` · `save` · `delete`)만으로 충분하다.

## 4. 권한별 메뉴 — index.html

제공 코드의 ①~③ 만 반영했다. (`index_네비게이션_교체부분.html`)

### ① 권한 배지 스타일 추가

```css
.role-badge { font-size: 11px; padding: 2px 8px; border-radius: 20px; color: var(--white-color); }
.role-ADMIN   { background: #e05260; }
.role-MANAGER { background: #f0a030; }
.role-USER    { background: var(--secondary-color); }
.navbar .nav-link.nav-link-admin { color: #e05260; }
```

### ② 권한별 메뉴 추가

```html
<!-- 로그인한 사람만 보이는 메뉴 : 내 정보 -->
<li class="nav-item" sec:authorize="isAuthenticated()">
    <a class="nav-link" th:href="@{/mypage}">내 정보</a>
</li>

<!-- 관리자(ROLE_ADMIN)만 보이는 메뉴 -->
<li class="nav-item" sec:authorize="hasRole('ADMIN')">
    <a class="nav-link nav-link-admin" th:href="@{/admin/members}">관리자</a>
</li>
```

> ⚠️ **메뉴를 숨겨도 주소(URL) 직접 입력은 막지 못한다!** — 뒤에서 직접 뚫어본다.

### ③ 내 권한 배지

```html
<span class="navbar-user me-3"><strong sec:authentication="name">user</strong>님
    <span sec:authorize="hasRole('ADMIN')"   class="role-badge role-ADMIN">ADMIN</span>
    <span sec:authorize="hasRole('MANAGER')" class="role-badge role-MANAGER">MANAGER</span>
    <span sec:authorize="hasRole('USER')"    class="role-badge role-USER">USER</span>
</span>
```

**실행 결과 — USER 로그인 (관리자 메뉴 없음)**

![USER 네비게이션](docs/images/week6-nav-user.png)

## 5. 내 정보 페이지 — /mypage

```java
// MemberService : 로그인한 아이디로 회원 조회
public Member findByUsername(String username) {
    return memberRepository.findByUsername(username)
            .orElseThrow(() -> new IllegalArgumentException(
                    "회원이 존재하지 않습니다 : " + username));
}
```

```java
// MemberController (import java.security.Principal, Member)
@GetMapping("/mypage") // 내 정보 : 로그인한 사람만
public String mypage(Principal principal, Model model) { // 현재 로그인 사용자
    Member member = memberService.findByUsername(principal.getName());
    model.addAttribute("member", member);
    return "mypage"; // mypage.html 연결
}
```

- **`Principal`** : 파라미터에 적기만 하면 시큐리티가 로그인 사용자를 넣어준다
- **왜 `/mypage?id=3` 이 아닐까?** → **번호 조작(IDOR) 차단**
  - id를 URL로 받지 않고 **로그인 아이디로 조회**하면 남의 정보를 볼 수 없다

**실행 결과 — http://localhost:8080/mypage**

![내 정보 화면](docs/images/week6-mypage.png)

## 6. ROLE 과 권한(Authority)

5주차 `MemberService.loadUserByUsername()` 의 이 줄을 다시 보자.

```java
.roles(member.getRole())  // "USER" 가 ROLE_USER 로 변환
```

내부 동작 : **`ROLE_` 을 자동으로 붙여서 비교**한다.

```
DB member.role     loadUserByUsername()      세션 권한 (Authority)
    ADMIN      →      .roles("ADMIN")     →      ROLE_ADMIN
```

| ⭕ 맞는 비교 | ❌ 서버 시작 오류 |
| ------------ | ----------------- |
| `hasRole("ADMIN")` | `hasRole("ROLE_ADMIN")` |
| `hasAuthority("ROLE_ADMIN")` | → `should not start with ROLE_` |

### DB 권한 ≠ 세션 권한 일 수 있다

**권한은 로그인하는 순간 세션에 복사된다.**

```
① 로그인  →  DB member.role = USER  →  세션에 복사 [ROLE_USER]
② 관리자가 DB 를 ADMIN 으로 변경  →  세션은 그대로 [ROLE_USER]
③ 다시 로그인  →  [ROLE_ADMIN] ✓
```

> 즉 **DB를 바꿔도 다시 로그인해야 반영된다.** 내 정보 화면에서 이 둘을 같이 보여주는 이유다.

## 7. 관리자 계정 만들기

```sql
-- 현재 회원과 권한 확인
SELECT id, username, name, role FROM member;

-- admin 계정을 관리자로 지정
UPDATE member SET role = 'ADMIN' WHERE username = 'admin';
```

순서가 중요하다.

1. **회원가입 화면에서** `admin / 1234 / 관리자` 로 가입 (비밀번호가 BCrypt로 저장됨)
2. MySQL 확장에서 위 SQL 실행 → `role` 만 UPDATE
3. 이미 로그인 중이었다면 → **로그아웃 후 다시 로그인**해야 새 권한 적용

### 왜 SQL INSERT 로 만들지 않나?

```sql
-- ❌ 이렇게 하면 안 된다
INSERT INTO member (username, password, name, role) VALUES ('admin2', '1234', '관리자2', 'ADMIN');
```

평문 `1234` 는 **BCrypt 형식이 아니므로 로그인 자체가 불가능**하다.
반드시 **정상 가입 이후 `role` 만 UPDATE** 해야 한다.

**실행 결과 — admin 로그인**

![ADMIN 네비게이션](docs/images/week6-nav-admin.png)

빨간 **관리자** 메뉴와 빨간 **ADMIN 배지**가 나타난다.

## 8. 관리자 회원 목록 — AdminController

```java
// MemberService : 전체 회원 (id 순서)
public List<Member> findAll() {
    return memberRepository.findAll(Sort.by("id"));
}
```

```java
@Controller
@RequestMapping("/admin") // 모든 URL 앞에 /admin (관리자 페이지 분리)
public class AdminController {
    @Autowired
    MemberService memberService;

    @GetMapping("/members") // GET /admin/members
    public String members(Model model) {
        List<Member> members = memberService.findAll();
        model.addAttribute("members", members);
        return "admin/members"; // templates/admin/members.html (폴더 포함)
    }
}
```

> `@RequestMapping("/admin")` 을 클래스에 붙이면 **클래스의 모든 URL 앞에 `/admin`** 이 붙는다.

**실행 결과 — http://localhost:8080/admin/members**

![회원 관리 화면](docs/images/week6-admin-members.png)

## 9. 권한 변경·삭제 서비스

```java
// 관리자가 부여할 수 있는 권한 (화면에서 넘어온 값을 그대로 믿지 않는다)
private static final List<String> ROLES = List.of("USER", "MANAGER", "ADMIN");

public void changeRole(Long id, String role) { // 권한 변경
    if (!ROLES.contains(role)) { // 허용된 권한만
        throw new IllegalArgumentException("허용되지 않는 권한입니다 : " + role);
    }
    Member member = memberRepository.findById(id)
            .orElseThrow(() -> new IllegalArgumentException("회원이 존재하지 않습니다."));
    member.setRole(role);
    memberRepository.save(member); // UPDATE (id 가 있으면 수정)
}

public void deleteMember(Long id) { // 회원 삭제
    Member member = memberRepository.findById(id)
            .orElseThrow(() -> new IllegalArgumentException("회원이 존재하지 않습니다."));
    memberRepository.delete(member); // DELETE
}
```

| 항목 | 내용 |
| ---- | ---- |
| ① **ROLES 화이트리스트** | 개발자도구로 select 값을 `SUPER` 로 바꿔 보내도 거부 |
| ② `findById` | 없는 번호 → 예외 메시지 |
| ③ `save()` | **id 없으면 INSERT, id 있으면 UPDATE** |

## 10. 관리자 컨트롤러 — POST

```java
@PostMapping("/members/{id}/role") // POST /admin/members/3/role
public String changeRole(@PathVariable Long id, @RequestParam String role,
                         RedirectAttributes redirect) {
    try {
        memberService.changeRole(id, role);
        redirect.addFlashAttribute("message", "권한을 " + role + " (으)로 변경했습니다.");
    } catch (IllegalArgumentException e) {
        redirect.addFlashAttribute("error", e.getMessage());
    }
    return "redirect:/admin/members"; // 새로고침 중복 전송 방지 (PRG 패턴)
}
```

| 어노테이션 | 값을 꺼내는 곳 |
| ---------- | -------------- |
| `@PathVariable` | URL 경로 `{id}` → 3 |
| `@RequestParam` | `<select name="role">` |
| `addFlashAttribute` | redirect 후 1회 표시 |

> **PRG 패턴** : redirect + flash 메시지 → 새로고침해도 **다시 전송 안 됨**

## 11. ⚠️ 보안 구멍 발견 — 권한 상승

여기까지 하면 관리자 기능이 완성된 것 같다. **그런데 정말 관리자만 쓸 수 있을까?**

`student1 (USER)` 로 로그인한 뒤, 메뉴에 관리자는 없지만 **주소창에 직접 입력**해본다.

```
/admin/members  →  회원 관리 화면이 그대로 열린다
내 권한을 ADMIN 으로 변경  →  변경 성공
재로그인  →  관리자 메뉴 등장
```

**이것이 OWASP A01 접근 제어 실패 – 권한 상승이다.**

## 12. 접근 제어 3단계

| 단계 | 위치 | 역할 | 비유 |
| ---- | ---- | ---- | ---- |
| ① 화면 `sec:authorize` | Thymeleaf | 보이기/숨기기만 — **보안 아님(편의)** | 안내판 떼기 (문은 열려 있음) |
| ② URL `requestMatchers` | SecurityConfig | **1차 잠금** — 컨트롤러 도착 **전에** 차단 | 출입문 카드키 |
| ③ 메서드 `@PreAuthorize` | Service | **2차 잠금** — 메서드 실행 **직전에** 차단 | 금고 비밀번호 |

> **방금 뚫린 이유 : ①만 했기 때문.** 주소창에 URL을 직접 입력하면 뚫린다.
> ②가 있는데 ③은 왜? → **규칙 실수·누락 대비 (이중 잠금)**

## 13. URL 권한 규칙 추가 (② 1차 잠금)

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/", "/hello", "/detailed_web.html",
                     "/login", "/signup", "/error").permitAll()
    .requestMatchers("/css/**", "/js/**", "/images/**", "/fonts/**").permitAll()
    .requestMatchers("/admin/**").hasRole("ADMIN")                 // [6주차] 관리자만
    .requestMatchers("/testdb").hasAnyRole("ADMIN", "MANAGER")     // 연습문제 ②
    .anyRequest().authenticated())                                 // 나머지 : 로그인 필요
```

- 규칙은 **위에서부터 순서대로** — 구체적인 규칙이 위, `anyRequest()` 는 **항상 마지막**
  - 아래에 쓰면 **서버 시작 오류** (`Can't configure requestMatchers after anyRequest`)
- `/admin/**` : 하위 경로 **전부** (GET·POST 모두)
- `hasRole("ADMIN")` ⭕ / `hasRole("ROLE_ADMIN")` ❌

### 403 접근 거부 테스트

서버 재시작 후 **세 가지 상태**로 `/admin/members` 에 접속한 실제 결과다.

| 상태 | 결과 | 의미 |
| ---- | ---- | ---- |
| 비로그인 | `302 → /login` | 인증 필요 |
| **student1 (USER)** | **403 접근 거부 화면** | **인가 실패** |
| admin (ADMIN) | `200` 회원 관리 | 통과 |

![403 접근 거부](docs/images/week6-403.png)

- 403 화면 : 아이디 · **내 권한 [ROLE_USER]** · 요청 주소 표시
- 공격 접근 재시도 → **화면부터 403, 권한 상승 불가**
- 메뉴(①)는 그대로, **URL(②)을 잠갔다** → 주소 입력도 차단

### 인가 처리 흐름

```
요청 /admin/members
   ↓
AuthorizationFilter (URL 규칙 확인, hasRole("ADMIN"))
   ↓
비로그인     → 302 로그인 화면                  인증 필요
ROLE_USER   → 403 → error/403.html             인가 실패
ROLE_ADMIN  → 통과 → AdminController → @PreAuthorize 재검사
```

> 403 화면은 **컨트롤러가 없다** — `templates/error/403.html` 에 두면 스프링 부트가 자동 연결한다.
> (404 · 500 도 같은 방식)

## 14. 메서드 보안 — @PreAuthorize (③ 2차 잠금)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity // [6주차] 메서드 보안 활성화 : @PreAuthorize 사용
public class SecurityConfig {
```

```java
@PreAuthorize("hasRole('ADMIN')") // 관리자만 실행 가능 (2차 잠금)
public void changeRole(Long id, String role) { ... }

@PreAuthorize("hasRole('ADMIN')") // 관리자만 실행 가능 (2차 잠금)
public void deleteMember(Long id) { ... }
```

- **`@EnableMethodSecurity` 가 없으면 `@PreAuthorize` 는 그냥 무시된다**
- 검사 실패 → 403 (같은 403 화면)
- **무엇을 잠그나?** 조회(`findAll`)는 그대로, **데이터를 바꾸는 메서드**만 잠근다

### 이중 잠금 실험 — 실제로 해봤다

URL 규칙(②)을 잠시 주석 처리하고 USER 계정으로 공격한 **실측 결과**다.

| 상태 | 목록 GET | 변경·삭제 | 데이터 |
| ---- | -------- | --------- | ------ |
| 잠금 없음 | 200 | 성공 😱 | 변경됨 |
| URL 규칙만 | 403 | 403 | 보호 |
| **@PreAuthorize 만** | **200** | **403** | **보호** |
| 둘 다 (최종) | 403 | 403 | 보호 |

```
URL 규칙 해제 상태 / student2(USER) 로 공격
  목록 GET /admin/members        : 200   ← 화면은 열림(② 해제)
  내 권한을 ADMIN 으로 변경      : 403   ← ③ @PreAuthorize 가 차단
  회원 삭제                      : 403   ← ③ 차단
  DB 확인                        : 아무것도 바뀌지 않음
```

> **실험 후 주석은 반드시 원래대로 복구했다.**

### 왜 메서드 수준의 차단이 필요한가

| 경우 | 2차 (URL) | 3차 (메서드) |
| ---- | --------- | ------------ |
| URL 패턴 오타 (`/admin/*`) | 통과 (규칙이 안 걸림) | 차단 |
| 규칙 순서 실수 | 통과 (로그인만 확인) | 차단 |
| 새 URL에서 같은 기능 호출 (`/api/...`) | 통과 (`/admin` 아래가 아님) | 차단 |
| URL을 거치지 않는 호출 (스케줄러·배치) | **검사 자체가 없음** | 차단 |

## 15. 권한 표현식 정리

| 표현식 | 의미 | 사용 예 |
| ------ | ---- | ------- |
| `permitAll` | 누구나 | 메인, 로그인 |
| `authenticated` / `isAuthenticated()` | 로그인한 사람 | `/mypage` |
| `isAnonymous()` | 로그인 안 한 사람 | 로그인 버튼 |
| `hasRole('ADMIN')` | ROLE_ADMIN 보유 | `/admin/**` |
| `hasAnyRole('ADMIN','MANAGER')` | 둘 중 하나 | 연습문제 |
| `hasAuthority('ROLE_ADMIN')` | 권한 문자열 그대로 | hasRole 과 동일 |
| `authentication.name` | 로그인 아이디 | "나" 표시 |

**세 곳(화면·URL·메서드)이 같은 표현식을 쓴다.**

```
화면   sec:authorize="hasRole('ADMIN')"            ← 문자열
URL    .requestMatchers(...).hasRole("ADMIN")      ← 메서드 형태
메서드 @PreAuthorize("hasRole('ADMIN')")           ← 문자열
```

## 16. 전체 테스트 & 오류 해결

세 계정으로 처음부터 다시 : **비로그인 → student1 → admin**

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| `ROLE_ADMIN should not start with ROLE_` | `hasRole("ROLE_ADMIN")` → `hasRole("ADMIN")` |
| `Can't configure requestMatchers after anyRequest` | 규칙 순서 → `/admin/**` 를 위로 |
| USER 도 `@PreAuthorize` 메서드 실행됨 | `@EnableMethodSecurity` 누락 |
| SQL 로 ADMIN 줬는데 메뉴 안 보임 | **다시 로그인** (세션 권한) |
| 403 때 하얀 Whitelabel 화면 | `templates/error/403.html` 위치 확인 |
| `/admin/members` 500 오류 | `return "admin/members"` (폴더 포함) |
| 권한 변경 시 400 | `name="role"` ↔ `@RequestParam String role` |

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| 인증 vs 인가 | 인증(5주차) 통과 후 **요청마다 인가 검사** |
| RBAC | 사람에게 권한이 아니라 **역할**을 준다 |
| 화면 숨김 | **보안이 아니다** — URL 직접 입력으로 뚫린다 |
| 접근 제어 3단계 | 화면(편의) → **URL(1차)** → **메서드(2차)** |
| `hasRole("ADMIN")` | `ROLE_` 은 자동으로 붙는다 — 직접 쓰면 오류 |
| 규칙 순서 | `anyRequest()` 는 항상 마지막 |
| DB 권한 ≠ 세션 권한 | 권한은 **로그인 순간** 복사 → 바뀌면 재로그인 |
| 403 화면 | `templates/error/403.html` (컨트롤러 없음) |
| IDOR 차단 | id를 URL로 받지 않고 **로그인 아이디로 조회** |
| 화이트리스트 | 화면에서 온 `role` 값을 **그대로 믿지 않는다** |
| PRG 패턴 | redirect + flash → 새로고침 중복 전송 방지 |

---

# 6주차 과제

## 문제 — 관리자 보호 & 매니저(MANAGER) 권한 추가하기

### ① 관리자 본인 보호

- 관리자가 **자기 자신을** USER 로 바꾸거나 삭제 → **관리자 0명!**
- `changeRole`, `deleteMember` 에서 대상이 본인이면 거부
  - 힌트 : `SecurityContextHolder … getName()`

### ② 매니저(MANAGER) 권한 추가

- 회원 관리에서 MANAGER 부여 가능하게
- `/testdb` 는 **ADMIN, MANAGER 만** (USER 는 403)
  - 힌트 : `hasAnyRole(...)`

### (추가 도전)

- 회원목록 메뉴도 USER 에게 숨기기

## 풀이 순서

### 1단계. 관리자 본인 보호 — MemberService

로그인한 아이디를 꺼내 **대상과 같으면 거부**한다. 컨트롤러가 아니라 **서비스에 넣는 것이 중요하다** —
어느 경로로 호출해도 막히기 때문이다.

```java
// 6주차 연습문제 ① : 대상이 로그인한 본인이면 거부 (관리자 0명 방지)
private void checkNotSelf(Member target) {
    String loginId = SecurityContextHolder.getContext().getAuthentication().getName();
    if (target.getUsername().equals(loginId)) {
        throw new IllegalArgumentException("자기 자신의 권한 변경·삭제는 할 수 없습니다.");
    }
}
```

두 메서드에서 **회원을 찾은 직후, 바꾸기 직전**에 호출한다.

```java
Member member = memberRepository.findById(id)
        .orElseThrow(() -> new IllegalArgumentException("회원이 존재하지 않습니다."));
checkNotSelf(member); // ← 여기
member.setRole(role);
```

> `Principal` 은 컨트롤러 파라미터에서만 받을 수 있다.
> 서비스처럼 **어디서나** 로그인 정보가 필요하면 **`SecurityContextHolder`** 를 쓴다.

**실행 결과 — admin 이 자기 자신의 권한 변경을 시도**

![본인 보호 메시지](docs/images/week6-self-protect.png)

```
권한 변경 : 302 → /admin/members   "자기 자신의 권한 변경·삭제는 할 수 없습니다."
회원 삭제 : 302 → /admin/members   "자기 자신의 권한 변경·삭제는 할 수 없습니다."
```

### 2단계. MANAGER 권한 추가 — 화이트리스트

```java
// 6주차 연습문제 ② : MANAGER 추가
private static final List<String> ROLES = List.of("USER", "MANAGER", "ADMIN");
```

이 한 줄만 고치면 회원 관리 화면의 select 에서 MANAGER 를 선택해 저장할 수 있다.
반대로 **목록에 없는 값은 계속 거부**된다.

```
role=SUPER 전송  →  "허용되지 않는 권한입니다 : SUPER"
```

### 3단계. /testdb 를 ADMIN·MANAGER 만 — SecurityConfig

```java
.requestMatchers("/testdb").hasAnyRole("ADMIN", "MANAGER") // 연습문제 ②
```

`/admin/**` **아래, `anyRequest()` 위**에 넣어야 한다. 순서가 틀리면 적용되지 않는다.

### 4단계. (추가 도전) 회원목록 메뉴 숨기기 — index.html

```html
<!-- 회원목록은 ADMIN·MANAGER 에게만 보인다 -->
<li class="nav-item" sec:authorize="hasAnyRole('ADMIN','MANAGER')">
    <a class="nav-link" th:href="@{/testdb}">회원목록</a>
</li>
```

> 이건 **①(화면) 단계**일 뿐이다. 실제 차단은 3단계의 URL 규칙이 한다.

## 결과 정리

### 권한별 접근 결과 (실측)

| | USER | MANAGER | ADMIN |
| --- | :---: | :---: | :---: |
| `/mypage` | ✓ 200 | ✓ 200 | ✓ 200 |
| `/testdb` (회원목록) | **403** | ✓ 200 | ✓ 200 |
| `/admin/**` (회원 관리) | **403** | **403** | ✓ 200 |
| 네비게이션 배지 | USER | MANAGER | ADMIN |
| 회원목록 메뉴 | 숨김 | 보임 | 보임 |
| 관리자 메뉴 | 숨김 | 숨김 | 보임 |

PDF 29p 기대 결과표와 정확히 일치한다.

### 수정한 파일

| 구분 | 파일 | 핵심 |
| ---- | ---- | ---- |
| ① 본인 보호 | `model/service/MemberService.java` | `checkNotSelf()` + `SecurityContextHolder` |
| ② MANAGER 추가 | `model/service/MemberService.java` | `ROLES` 에 `"MANAGER"` |
| ② `/testdb` 제한 | `config/SecurityConfig.java` | `hasAnyRole("ADMIN","MANAGER")` |
| 추가 도전 | `templates/index.html` | `sec:authorize="hasAnyRole(...)"` |

이 과제로 확인한 것은 **검사는 화면이 아니라 서비스에 넣어야 한다는 점**(어느 경로로 호출해도 막힘),
그리고 **권한이 바뀐 회원은 다시 로그인해야 적용된다는 점**이다.

> ⚠️ 관리자 계정 `admin / 1234` 는 **실습용**이다. 실제 서비스는 강한 비밀번호 + 별도 관리가 필요하다.

---

# 7주차 수업 내용

7주차는 **지난주 회원 관리 기능을 JSON API 로 바꾸는 것**이 목표다.
6주차까지는 서버가 HTML 화면을 완성해서 보냈다면, 이번 주는 **데이터(JSON)만 보낸다.**

## 1. API 란

**프로그램끼리 데이터(JSON)를 주고받는 약속**이다. 요청(Request) → 응답(Response) 사이의 규격이다.

```
                 ─ JSON ─▶  웹
   우리 서버      ─ JSON ─▶  모바일 앱
   /api/...      ─ JSON ─▶  스마트워치
                 ─ JSON ─▶  AI 챗봇
```

- 화면마다 서버를 따로 만들지 않는다 → **서버는 데이터만** 준다
- 기존 페이지는 완성된 화면을 응답했다
- 오픈 API 예 : 지도·길찾기, 간편결제, 소셜 로그인, 날씨, 공공데이터포털(버스 도착·미세먼지)

## 2. 프론트엔드와 백엔드

| 구분 | 서버가 하는 일 | 브라우저가 하는 일 |
| ---- | -------------- | ------------------ |
| **SSR** (6주차까지 우리 방식) | Thymeleaf 로 **HTML을 완성**해서 보냄 | 받아서 보여 주기만 |
| **CSR** (요즘 많이 쓰는 방식) | **JSON 데이터만** 보냄 (REST API) | React · Vue · 앱이 **화면을 직접 출력** |

| 구분 | React | Vue |
| ---- | ----- | --- |
| 대표 확장 프레임워크 | Next.js | Nuxt |
| 모바일 앱 | React Native 로 앱까지 개발 | 공식 앱 도구 없음 |
| 생태계·자료 | 매우 큼, 라이브러리·채용 공고 가장 많음 | 충분함, 중국·아시아권에서 강세 |
| 잘 맞는 곳 | 대규모 서비스, 웹 + 앱을 함께 하는 팀 | 빠른 개발, 중소 규모, 기존 페이지에 일부만 도입 |

두 방식은 **혼용**한다 — 관리자 화면은 Thymeleaf, 앱·외부 연동은 API.
오늘은 **회원 관리를 API 로 구현**한다.

## 3. REST 와 JSON

**REST** 는 API 설계 방식이다. 핵심은 **주소(URL)는 무엇을, 메서드는 어떻게**다.

| 메서드 | 하는 일 |
| ------ | ------- |
| GET | 조회 |
| POST | 생성 |
| PATCH | 수정 |
| DELETE | 삭제 |

**JSON** 은 데이터를 주고받는 표준 형식이다. 사람도 읽기 쉽고 거의 모든 언어가 지원한다.

```json
{ "username": "student1", "name": "홍길동", "role": "USER" }
```

| 구분 | 기존 페이지(6주차까지) | API 통신 (7주차) |
| ---- | ---------------------- | ---------------- |
| 주소 예 | `/admin/members` | `/api/admin/members` |
| 요청 방식 | 링크 클릭, 폼 제출 (GET·POST) | fetch, 앱 요청 (GET·POST·PATCH·DELETE) |
| 결과 확인 | 바뀐 화면을 눈으로 확인 | **상태 코드**(200, 201, 404…)로 판단 |
| 페이지 이동 | 매번 새로고침 | **새로고침 없음**, 필요한 부분만 바뀜 |

API 테스트 도구 : **Postman**, 브라우저 F12, curl

## 4. 오늘의 실습 순서

```
단계 1      단계 2·3     단계 4      단계 5    단계 6    단계 7      단계 8
첫 API      내 정보      Postman     조회      등록      수정·삭제    화면 연결
/api/hello  비밀번호?    로그인화면? GET·404   POST·201  PATCH·DELETE fetch
            ⚠ 문제        ⚠ 문제
```

⚠ = **일부러 만나는 문제** → 그 자리에서 개념을 배우고 고친다.

## 5. 화면과 데이터 — @Controller vs @RestController

같은 "회원 목록"인데 응답이 두 가지다.

| 어노테이션 | 반환 | 결과 | 받는 쪽 |
| ---------- | ---- | ---- | ------- |
| `@Controller` | 화면 이름 `"admin/members"` | HTML 화면 | 사람(브라우저) |
| **`@RestController`** | **객체** `List<MemberResponse>` | **JSON 데이터** | 프로그램(앱·JS·Postman) |

> `@RestController` = `@Controller` + `@ResponseBody`

JSON 읽는 법

- `{ }` 객체 : `"이름": 값` 의 묶음
- `[ ]` 배열 : 여러 개를 나열
- 값 : `"USER"`, `3`, `true`, `null`

## 6. 첫 번째 API (단계 1)

`controller` 폴더에 `MemberApiController.java` 를 생성한다.

```java
@RestController // 화면(HTML) 대신 데이터(JSON)를 응답하는 컨트롤러
@RequestMapping("/api") // 이 컨트롤러의 모든 URL 앞에 /api
public class MemberApiController {
    @Autowired
    MemberService memberService;

    @GetMapping("/hello") // 첫 번째 API : GET /api/hello (누구나)
    public Map<String, Object> hello() {
        // Map 을 반환하면 스프링이 JSON 으로 바꿔 준다
        return Map.of("message", "안녕하세요, REST API!",
                      "time", LocalDateTime.now().withNano(0));
    }
}
```

`SecurityConfig.java` 에 한 줄 추가 (정적 리소스 줄 아래)

```java
.requestMatchers("/api/hello").permitAll()
```

**실행 결과**

```
GET /api/hello
{"time":"2026-10-21T12:09:58","message":"안녕하세요, REST API!"}
```

> 화면 대신 글자(JSON)가 그대로 나온다. 크롬에서 **Pretty-print** 를 체크하면 정렬돼 보인다.
> 객체를 반환했을 뿐인데 JSON 이 됐다.

## 7. 내 정보 API — ⚠ 비밀번호가 보인다 (단계 2)

6주차 `/mypage` 와 같은 방법으로 만들어 본다.

```java
@GetMapping("/me") // 내 정보 API : GET /api/me (로그인 필요)
public Member me(Principal principal) {
    Member member = memberService.findByUsername(principal.getName());
    return member; // 엔티티를 그대로 반환하면?
}
```

student1 로 로그인하고 `/api/me` 에 접속하면 —

```json
{ "id":1, "name":"홍길동", "password":"$2a$10$NVoiGbQTms7n8bJ2PZszWu...", "role":"USER", "username":"student1" }
```

**비밀번호(해시)가 그대로 보인다!** 해시도 유출되면 공격에 쓰일 수 있다(5주차 BCrypt).
회원 **목록** API 였다면 → **전원 유출**이다.

비밀번호를 뚫는 데 걸리는 시간

| 비밀번호 | 걸리는 시간 |
| -------- | ----------- |
| `1234` (사전 목록) | 몇 번 안에 추측 가능 |
| 숫자 4자리 아무거나 | 10⁴ = 1만 → 약 2초 이내 |
| 대·소문자 + 숫자 + 기호 8자리 | 95⁸ ≈ 6.6 × 10¹⁵ → 수만 년 |

## 8. 응답 DTO (단계 3)

**왜 비밀번호까지 나갔을까?**

- 반환 객체의 **getter 가 있는 값은 전부** JSON 으로 나간다
- `Member` 엔티티 = DB 저장용 → 비밀번호 포함

**해결 : 응답용 객체를 따로 만든다 → 응답 DTO**

`model/dto` 폴더에 `MemberResponse.java` 를 생성한다.

```java
// API 응답용 DTO : 화면(JSON)에 내보낼 값만 담는다 → password 는 빠진다
public record MemberResponse(Long id, String username, String name, String role) {

    public static MemberResponse from(Member member) { // 엔티티 → 응답 DTO 변환
        return new MemberResponse(member.getId(), member.getUsername(),
                                  member.getName(), member.getRole());
    }
}
```

`/api/me` 를 고친다.

```java
public MemberResponse me(Principal principal) { // 반환형 Member → MemberResponse
    Member member = memberService.findByUsername(principal.getName());
    return MemberResponse.from(member); // 엔티티 대신 DTO 반환
}
```

**실행 결과 — 비밀번호가 사라졌다**

```
GET /api/me  (Basic 인증 student1)
{"id":1,"username":"student1","name":"홍길동","role":"USER"}
```

### DTO 3종 비교

| 구분 | Member (엔티티) | MemberForm (5주차 DTO) | **MemberResponse (7주차 DTO)** |
| ---- | --------------- | ---------------------- | ------------------------------ |
| 역할 | DB 저장용 | 들어오는 데이터 (요청) | **나가는 데이터 (응답)** |
| 방향 | DB ↔ 서버 | 사용자 → 서버 | **서버 → 사용자** |
| 담는 값 | id, username, password(해시), name, role 전부 | username, password, passwordConfirm, name | **id, username, name, role** |
| 빠진 값 | 없음 | role | **password** |
| 막는 공격 | — | 권한 조작 (role 을 ADMIN 으로 몰래 보내기) | **정보 노출 (비밀번호 해시 유출)** |

> `record` 는 자바 16 이후 지원 — 클래스를 간결하게 쓸 수 있다.

## 9. Postman 테스트 — ⚠ 로그인 화면이 온다 (단계 4)

**Postman** 은 API 를 호출해 보는 프로그램이다. 외부 앱처럼 요청을 보낼 수 있다.
(무료, 가입 없이 실행 가능 / 없다면 제공 화면 + F12 네트워크 탭으로 대체)

Authorization 을 **No Auth** 로 두고 `/api/me` 를 호출하면 본문에 **로그인 화면 HTML** 이 온다.
실제로는 **302 → `/login`** 으로 이동한 것이다.

| 손님 | 어떻게 "나"를 증명하나 |
| ---- | ---------------------- |
| 브라우저 (로그인 된 상태) | 항상 **세션 쿠키(JSESSIONID)** 를 보낸다 |
| Postman (앱의 API 요청) | **쿠키가 없다** → 로그인 안 된 상태 → 로그인 화면으로 보냄 |

> 서버는 브라우저와 앱을 구분하지 않는다. 그럼 Postman 은 무엇으로 "나"를 증명할까?

## 10. 세션과 Basic 인증

| 브라우저 (화면) | 앱 · Postman (API) |
| --------------- | ------------------ |
| 로그인 한 번 → **세션 쿠키**로 계속 인증 | **요청할 때마다** 인증 정보를 같이 보낸다 |
| `Cookie: JSESSIONID=8F3A...` | `Authorization: Basic c3R1ZGVudDE6MTIzMTIz` |
| 안 했으면 → **302** 로그인 화면 | 안 했으면 → **401 Unauthorized** |

- **Basic 인증 = `아이디:비밀번호` 를 Base64 로 변환한 것**
- Base64 는 **암호화가 아니다** — 영문자·숫자·기호(총 64가지)로 표현해 안전한 ASCII 로 바꾼 것(전송 오류 방지)
- 그래서 **실서비스는 HTTPS 필수**
- 오늘은 Basic 인증, 나중에는 JWT 토큰

| 코드 | 의미 |
| ---- | ---- |
| **401** | "누구세요?" (인증 정보 없음) |
| **403** | "권한이 없어요" |

> 302 와 401 을 나누는 기준은 **주소(`/api/`)** 다.

## 11. API 보안 설정 (단계 4)

`SecurityConfig.java` 의 `.rememberMe(...)` 뒤에 추가한다.
(주의 : 앞 줄 끝의 `;` 를 지우고 이어서 작성)

```java
// 5. [7주차] REST API 설정
.httpBasic(Customizer.withDefaults()) // Postman : 요청마다 아이디·비밀번호 (Basic 인증)
.csrf(csrf -> csrf.ignoringRequestMatchers("/api/**")) // JSON API 는 CSRF 토큰 검사 제외
.exceptionHandling(ex -> ex.defaultAuthenticationEntryPointFor( // 로그인 안 한 API 요청 :
    new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED),         // 로그인 화면(302) 대신 401
    request -> request.getRequestURI().startsWith("/api/")));
```

**실행 결과**

```
GET /api/me  (인증 없음)        → 401   (본문 없음)
GET /api/me  (Basic student1)   → 200   {"id":1,"username":"student1","name":"홍길동","role":"USER"}
```

브라우저(로그인 상태)도 그대로 200 이다. 화면 페이지는 여전히 로그인 화면으로 이동한다.

## 12. REST 주소 규칙

6주차는 화면이라 **GET 과 POST만** 쓸 수 있었다.
7주차는 **주소에 대상만 적고, 할 일은 HTTP 메서드**로 나타낸다.

| 하고 싶은 일 | 6주차 화면 방식 | **7주차 REST 방식** |
| ------------ | --------------- | ------------------- |
| 회원 목록 보기 | GET `/admin/members` | **GET `/api/admin/members`** |
| 회원 1명 보기 | (없음, 목록에서 봄) | **GET `/api/admin/members/3`** |
| 회원 등록 | POST `/signup` | **POST `/api/admin/members`** |
| 권한 변경 | POST `/admin/members/3/role` | **PATCH `/api/admin/members/3/role`** |
| 회원 삭제 | POST `/admin/members/3/delete` | **DELETE `/api/admin/members/3`** |

> 같은 주소라도 **메서드가 다르면 다른 일**이다.
> PATCH 는 일부 수정, PUT 은 전체 교체 — 오늘은 권한만 바꾸니 **PATCH**.

## 13. 상태 코드

6주차 화면은 성공·실패를 눈으로 확인해야 했다.
7주차 응답은 **상태 코드 + 헤더 + 본문**이라 숫자로 상태를 알 수 있다.

| 코드 | 의미 | 언제 |
| ---- | ---- | ---- |
| 200 OK | 성공 | 조회, 수정 성공 |
| **201 Created** | 새로 만들었음 | **등록 성공** |
| **204 No Content** | 성공, 돌려줄 내용 없음 | **삭제 성공** |
| 400 Bad Request | 요청 내용이 잘못됨 | 빈 값, 중복 아이디, 허용 안 되는 권한 |
| 401 Unauthorized | 누구인지 모름 | 로그인 정보 없음 |
| 403 Forbidden | 권한 없음 | USER 가 관리자 API 호출 |
| 404 Not Found | 대상이 없음 | 없는 회원 번호 조회 |

`ResponseEntity` 로 상태 코드를 **직접 정해서** 응답한다.

```java
ResponseEntity.ok(body)                  // 200
ResponseEntity.created(uri).body(body)   // 201
ResponseEntity.noContent().build()       // 204
ResponseEntity.badRequest().body(error)  // 400
ResponseEntity.notFound().build()        // 404
```

## 14. 관리자 API — 조회 (단계 5)

`MemberService` 에 추가

```java
public Optional<Member> findById(Long id) {
    return memberRepository.findById(id);
}
```

`controller` 폴더에 `AdminApiController.java` 생성

```java
@RestController // 관리자 회원 관리 API (JSON)
@RequestMapping("/api/admin/members") // 주소는 하나, 할 일은 메서드로 구분
public class AdminApiController {
    @Autowired
    MemberService memberService;

    @GetMapping // 회원 목록 : GET /api/admin/members
    public List<MemberResponse> list() {
        List<Member> members = memberService.findAll();
        return members.stream().map(MemberResponse::from).toList(); // 엔티티 목록 → DTO 목록
    }

    @GetMapping("/{id}") // 회원 1명 : GET /api/admin/members/3
    public ResponseEntity<MemberResponse> get(@PathVariable Long id) {
        return memberService.findById(id)
                .map(member -> ResponseEntity.ok(MemberResponse.from(member))) // 있으면 200 OK
                .orElse(ResponseEntity.notFound().build());                    // 없으면 404
    }
}
```

`SecurityConfig` 관리자 줄 수정 — **새 주소를 만들면 접근 규칙도 바로 추가**(6주차 교훈)

```java
.requestMatchers("/admin/**",
                 "/api/admin/**").hasRole("ADMIN")
```

**실행 결과**

```
GET /api/admin/members       (admin)    : 200
GET /api/admin/members/1     (admin)    : 200  {"id":1,"username":"student1","name":"홍길동","role":"USER"}
GET /api/admin/members/9999  (admin)    : 404
GET /api/admin/members       (student1) : 403
```

> `/api/admin/**` 규칙이 없다면 student1 도 회원 목록을 **200** 으로 받아 간다.
> 권한 변경은 `@PreAuthorize` 가 403 으로 막는다 — **이중 잠금**(6주차).

## 15. 관리자 API — 등록 (단계 6)

```java
@PostMapping // 회원 등록 : POST /api/admin/members  (본문 JSON → MemberForm)
public ResponseEntity<MemberResponse> create(@RequestBody MemberForm form) {
    Member saved = memberService.signup(form); // 5주차 회원가입 로직 재사용 (BCrypt)
    return ResponseEntity
            .created(URI.create("/api/admin/members/" + saved.getId())) // 201 + Location
            .body(MemberResponse.from(saved));
}
```

`MemberService.signup()` 첫 줄에 **빈 값 검사**를 넣는다.
JSON 요청에는 HTML 의 `required` 검사가 없기 때문이다.

```java
private boolean isBlank(String value) { return value == null || value.isBlank(); }

if (isBlank(form.getUsername()) || isBlank(form.getPassword()) || isBlank(form.getName())) {
    throw new IllegalArgumentException("아이디, 비밀번호, 이름은 필수입니다.");
}
```

| 개념 | 설명 |
| ---- | ---- |
| `@RequestBody` | 요청 본문의 JSON 을 자바 객체로 변환 |
| 5주차와 같은 MemberForm | 5주차는 폼 데이터 → 스프링 자동 채움 / 오늘은 JSON → `@RequestBody` 필수 |

**실행 결과**

```
POST 정상 등록            : 201  {"id":5,"username":"postman2","name":"포스트맨2","role":"USER"}
     응답 헤더 Location   : /api/admin/members/7
POST 같은 아이디 재등록   : 400  {"error":"이미 사용 중인 아이디입니다."}
POST {"username":"x"} 만  : 400  {"error":"아이디, 비밀번호, 이름은 필수입니다."}
POST "role":"ADMIN" 추가  : 201  {"id":6,"username":"sneaky","name":"몰래","role":"USER"}
```

> `role` 을 몰래 넣어도 **USER** 다 — `MemberForm` 에 `role` 필드가 없기 때문이다(5주차 DTO 의 효과).
> DB 확인 : 비밀번호는 `$2a$10$...` 로 저장된다.

## 16. 관리자 API — 수정·삭제 (단계 7)

`model/dto` 에 `RoleRequest.java` 를 생성한다.

```java
// 권한 변경 요청 DTO : 본문 {"role": "ADMIN"} 을 받는다
public record RoleRequest(String role) {
}
```

`MemberService.changeRole()` 을 두 군데 수정 — **바뀐 회원을 돌려주도록**

```java
public Member changeRole(Long id, String newRole) {   // ① void → Member
    // ... 기존 코드 그대로 ...
    return memberRepository.save(member);             // ② 마지막 줄
}
```

`AdminApiController` 에 추가

```java
@PatchMapping("/{id}/role") // 권한 변경 : PATCH /api/admin/members/3/role {"role":"ADMIN"}
public MemberResponse changeRole(@PathVariable Long id, @RequestBody RoleRequest request) {
    Member member = memberService.changeRole(id, request.role());
    return MemberResponse.from(member); // 200 OK + 바뀐 회원
}

@DeleteMapping("/{id}") // 회원 삭제 : DELETE /api/admin/members/3
public ResponseEntity<Void> delete(@PathVariable Long id) {
    memberService.deleteMember(id);
    return ResponseEntity.noContent().build(); // 204 No Content (돌려줄 본문 없음)
}
```

> **보안 검사는 서비스에 이미 있다**(6주차) — 관리자만 실행(`@PreAuthorize`), 허용 권한 검사, 본인 보호.

| 6주차 서비스의 검사 | API 에서 나타나는 결과 |
| ------------------- | ---------------------- |
| `@PreAuthorize` (관리자만 실행) | student1 이 호출하면 **403** |
| 권한 목록 검사 (화이트리스트) | `"SUPER"` → **400** |
| 본인 보호 (자기 권한 변경·삭제 금지) | admin 이 자기 자신을 변경하면 → **400** |

### 수정·삭제 테스트 결과 (실측)

| # | 메서드 · 주소 | 계정 | Body | 기대 | 실제 |
| - | ------------- | ---- | ---- | ---- | ---- |
| 1 | PATCH `/api/admin/members/5/role` | admin | `{"role":"ADMIN"}` | 200 | **200** `{"id":5,...,"role":"MANAGER"}` |
| 2 | PATCH `/api/admin/members/5/role` | admin | `{"role":"SUPER"}` | 400 | **400** `{"error":"허용되지 않는 권한입니다 : SUPER"}` |
| 3 | PATCH `/api/admin/members/3/role` | admin | `{"role":"USER"}` | 400 (본인) | **400** `{"error":"자기 자신의 권한 변경·삭제는 할 수 없습니다."}` |
| 4 | DELETE `/api/admin/members/6` | student1 | 없음 | 403 | **403** |
| 5 | DELETE `/api/admin/members/6` | admin | 없음 | 204 | **204** |

> 화면이든 API 든 결국 **같은 서비스를 호출**하므로 같은 규칙이 적용된다.

## 17. 화면에서 API 사용하기 (단계 8)

기존 `AdminController.java` 에 추가한다.

```java
@GetMapping("/members-api") // 우리가 만든 JSON API 를 fetch 로 사용하는 회원 관리 화면
public String membersApi() {
    return "admin/members-api"; // 데이터는 화면이 API 로 가져온다
}
```

**제공 코드를 먼저 복사한다.** (7주차 제공코드)

| 파일 | 내용 |
| ---- | ---- |
| `admin/members-api.html` | **API 를 쓰는 화면** (새 파일) |
| `admin/members.html` | 상단에 **"API 버전으로 보기"** 링크가 추가된 6주차 화면 |

직접 고친 학생은 `members_링크_추가부분.html` 의 한 곳만 반영하면 된다.

```html
<a th:href="@{/}" class="small"><i class="bi-house me-1"></i>메인으로</a>
<!-- [7주차] 같은 기능을 JSON API(fetch)로 동작시키는 화면 -->
<a th:href="@{/admin/members-api}" class="small ms-3"><i class="bi-braces me-1"></i>API 버전으로 보기</a>
```

제공 화면은 **우리가 만든 API 주소를 그대로 호출**한다 — 자바 코드를 고칠 필요가 없다.

```javascript
const API = '/api/admin/members';
const ROLES = ['USER', 'MANAGER', 'ADMIN'];

const res = await fetch(url, options); // 로그인 세션 쿠키는 브라우저가 자동으로 보낸다
```

**실행 결과 — http://localhost:8080/admin/members-api**

![API 버전 회원 관리](docs/images/week7-members-api.png)

화면 오른쪽에 **요청과 응답 상태 코드**가 그대로 기록된다.

![HTTP 요청·응답 기록창](docs/images/week7-api-log.png)

```
GET   /api/admin/members         200   [ {…} … 총 4건 ]
PATCH /api/admin/members/4/role  200   {"id":4,"username":"postman1","name":"포스트맨","role":"MANAGER"}
POST  /api/admin/members         400   {"error":"아이디, 비밀번호, 이름은 필수입니다."}
GET   /api/admin/members/9999    404   (본문 없음)
```

- 등록 POST **201**, 변경 PATCH **200**, 삭제 DELETE **204**
- 빈 칸 등록 **400**, 9999번 조회 **404**
- **특징 : 페이지가 새로고침되지 않는다** (데이터만 갱신)

| 손님 | 신분 증명 방법 | 결과 |
| ---- | -------------- | ---- |
| 브라우저 (화면의 fetch) | admin 으로 로그인할 때 받은 **세션 쿠키**를 자동으로 함께 보냄 | 같은 API, 같은 결과 |
| Postman | 요청마다 **아이디·비밀번호(Basic 인증)** 를 직접 실어 보냄 | 같은 API, 같은 결과 |

> 같은 API, **인증 방법만 다르다.**

## 18. 전체 테스트 & 오류 해결

처음부터 다시 : `/api/hello` → `/api/me` → 관리자 API → student1 403 → 제공 화면

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| 415 Unsupported Media Type | Body 를 raw → **JSON** 으로 안 보냄 |
| 400 JSON parse error | 따옴표, 쉼표, 괄호 확인 |
| 405 Method Not Allowed | 메서드가 다름 (PUT ↔ PATCH), 주소가 다름 (`/{id}` ↔ `/{id}/role`) |
| Postman 에 로그인 HTML | 단계 4 보안 설정 누락 |
| 401 / 403 | Authorization 미설정·비밀번호 오류 / USER 로 관리자 API |
| 제공 화면에서 변경·삭제가 403 | `csrf.ignoringRequestMatchers("/api/**")` 누락 |
| JSON 에 password | 엔티티 그대로 반환 → `MemberResponse.from()` |

> 참고 : 개발 중에는 오류 JSON 에 `trace`(서버 내부 정보)가 같이 나온다 → 실서비스에서는 숨겨야 한다.

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| API | 프로그램끼리 **데이터(JSON)** 를 주고받는 약속 |
| SSR vs CSR | 서버가 HTML 완성 vs 서버는 JSON 만, 화면은 프론트가 |
| `@RestController` | `@Controller` + `@ResponseBody` → **객체 반환 시 JSON 자동 변환** |
| 엔티티 그대로 반환 | **getter 가 있는 값은 전부 나간다** → 비밀번호 유출 |
| 응답 DTO | 나가는 값만 고른다 (`MemberResponse`) |
| 요청 DTO | 들어오는 값만 받는다 (`MemberForm`) → role 조작 차단 |
| REST 주소 | **주소는 대상, 메서드는 할 일** |
| 상태 코드 | 201 등록, 204 삭제, 400 잘못된 요청, 401 누구세요, 403 권한없음, 404 없음 |
| 브라우저 vs 앱 | 세션 쿠키(302) vs Basic 인증(401) |
| Base64 | **암호화가 아니다** → HTTPS 필수 |
| 보안 검사 위치 | 서비스에 있으므로 **화면이든 API 든 같은 규칙** |

---

# 7주차 과제

## 문제 — REST API 개선하기

### ① 회원 검색 API

- `GET /api/admin/members?keyword=student`
- 아이디나 이름에 검색어가 들어간 회원만
- 힌트 : `@RequestParam(required = false)`, `findBy…Containing…Or…Containing`
- 확인 : 제공 화면 검색창

### ② 오류 처리 한 곳에 모으기

- 등록, 수정, 삭제마다 같은 `try-catch` 가 반복된다
- `@RestControllerAdvice` 로 한 곳에서 처리
- 지운 뒤에도 결과가 **똑같으면** 성공(상태 코드 등)

## 풀이 순서

### 1단계. 검색 메서드 추가 — MemberRepository

메서드 **이름만 규칙대로** 적으면 JPA 가 SQL 을 만들어 준다(4주차).

```java
// [7주차 연습문제 ①] 아이디 또는 이름에 검색어가 들어간 회원
// WHERE username LIKE %?% OR name LIKE %?%
List<Member> findByUsernameContainingOrNameContaining(String username, String name);
```

| 키워드 | 뜻 |
| ------ | -- |
| `Containing` | `LIKE %값%` (포함) |
| `Or` | 두 조건 중 하나 |

### 2단계. 검색 로직 — MemberService

검색어가 없으면 전체 목록을 돌려준다. **컨트롤러가 아니라 서비스에서 판단**한다.

```java
// [7주차 연습문제 ①] 아이디·이름 검색 (검색어가 없으면 전체)
public List<Member> search(String keyword) {
    if (isBlank(keyword)) {
        return findAll();
    }
    return memberRepository.findByUsernameContainingOrNameContaining(keyword, keyword);
}
```

### 3단계. 목록 API 에 검색어 받기 — AdminApiController

```java
@GetMapping // 회원 목록 : GET /api/admin/members (연습문제 ① : ?keyword=student)
public List<MemberResponse> list(@RequestParam(required = false) String keyword) {
    List<Member> members = memberService.search(keyword);
    return members.stream().map(MemberResponse::from).toList();
}
```

> `required = false` 를 빼면 `?keyword=` 없이 호출했을 때 **400** 이 난다.
> 주소 하나로 **전체 조회와 검색을 모두** 처리한다.

**실행 결과**

```
GET /api/admin/members?keyword=student
[{"id":1,"username":"student1","name":"홍길동","role":"USER"},
 {"id":2,"username":"student2","name":"kim","role":"USER"}]

GET /api/admin/members?keyword=관리     ← 이름으로도 검색된다
[{"id":3,"username":"admin","name":"관리자","role":"ADMIN"}]
```

### 4단계. 오류 처리 한 곳에 모으기 — ApiExceptionHandler

`controller` 폴더에 `ApiExceptionHandler.java` 를 만든다.

```java
// 등록·수정·삭제마다 반복되던 try-catch 를 여기 한 곳에서 처리한다.
@RestControllerAdvice(assignableTypes = {MemberApiController.class, AdminApiController.class})
public class ApiExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class) // 중복 아이디, 빈 값, 허용 안 되는 권한, 없는 회원 …
    public ResponseEntity<Map<String, String>> handleIllegalArgument(IllegalArgumentException e) {
        return ResponseEntity.badRequest().body(Map.of("error", e.getMessage())); // 400
    }
}
```

그러면 API 컨트롤러의 `try-catch` 를 **전부 지울 수 있다.**

```java
// 지우기 전
@PostMapping
public ResponseEntity<?> create(@RequestBody MemberForm form) {
    try {
        Member saved = memberService.signup(form);
        return ResponseEntity.created(...).body(MemberResponse.from(saved));
    } catch (IllegalArgumentException e) {
        return ResponseEntity.badRequest().body(Map.of("error", e.getMessage()));
    }
}

// 지운 뒤 — 성공하는 경우만 쓴다
@PostMapping
public ResponseEntity<MemberResponse> create(@RequestBody MemberForm form) {
    Member saved = memberService.signup(form);
    return ResponseEntity.created(...).body(MemberResponse.from(saved));
}
```

| 얻은 것 | 내용 |
| ------- | ---- |
| 중복 제거 | 같은 `try-catch` 3개 → 1곳 |
| 반환형이 명확해짐 | `ResponseEntity<?>` → `ResponseEntity<MemberResponse>` |
| 오류 형식 통일 | 모든 오류가 `{"error":"..."}` 로 똑같이 나간다 |

> `assignableTypes` 로 **API 컨트롤러 2개에만** 적용했다.
> 화면 컨트롤러(`AdminController`, `MemberController`)는 오류를 화면에 보여줘야 하므로 자체 `try-catch` 를 유지한다.

**지운 뒤에도 결과가 똑같은지 확인 (= 성공 조건)**

```
POST 같은 아이디 재등록    : 400  {"error":"이미 사용 중인 아이디입니다."}
POST 필수값 누락           : 400  {"error":"아이디, 비밀번호, 이름은 필수입니다."}
PATCH {"role":"SUPER"}     : 400  {"error":"허용되지 않는 권한입니다 : SUPER"}
PATCH 본인 권한 변경       : 400  {"error":"자기 자신의 권한 변경·삭제는 할 수 없습니다."}
DELETE 없는 회원           : 400  {"error":"회원이 존재하지 않습니다."}
```

상태 코드와 본문이 **try-catch 가 있을 때와 완전히 같다.**

## 결과 정리

### 완성된 API 목록

| 메서드 | 주소 | 권한 | 성공 | 실패 |
| ------ | ---- | ---- | ---- | ---- |
| GET | `/api/hello` | 누구나 | 200 | — |
| GET | `/api/me` | 로그인 | 200 | 401 |
| GET | `/api/admin/members` | ADMIN | 200 | 403 |
| GET | `/api/admin/members?keyword=` | ADMIN | 200 | 403 |
| GET | `/api/admin/members/{id}` | ADMIN | 200 | 404 |
| POST | `/api/admin/members` | ADMIN | **201** | 400 |
| PATCH | `/api/admin/members/{id}/role` | ADMIN | 200 | 400 |
| DELETE | `/api/admin/members/{id}` | ADMIN | **204** | 400 / 403 |

### 수정한 파일

| 구분 | 파일 | 핵심 |
| ---- | ---- | ---- |
| ① 검색 | `model/repository/MemberRepository.java` | `findByUsernameContainingOrNameContaining` |
| ① 검색 | `model/service/MemberService.java` | `search()` — 검색어 없으면 전체 |
| ① 검색 | `controller/AdminApiController.java` | `@RequestParam(required = false)` |
| ② 오류 통합 | `controller/ApiExceptionHandler.java` | `@RestControllerAdvice` (신규) |

이 과제로 확인한 것은 **메서드 이름만으로 검색 쿼리가 만들어진다는 점**,
그리고 **반복되는 예외 처리는 한 곳으로 모을 수 있고, 모은 뒤에도 응답은 그대로여야 한다는 점**이다.

---

# 9주차 수업 내용

9주차는 **게시판(CRUD)** 을 만들고, **본인이 쓴 글만 수정·삭제**할 수 있게 하는 것이 목표다.
기말 범위는 **오늘 만든 게시판을 기준으로 기능을 확장**한다.

| 주차 | 게시판에 더해지는 것 |
| ---- | -------------------- |
| **9주차 (오늘)** | 글쓰기·수정·삭제, 작성자, 본인 확인 |
| 10주차 | 페이징, 검색, 댓글 |
| 11주차 | 특강·스터디 모집글(정원) + 포스터 이미지 첨부 + 신청 바구니 |
| 12~14주차 | 실시간 알림, 선착순 신청, 메일·만료 |

## 1. 웹 트렌드 — 게시판

게시판은 거의 모든 웹 서비스에 있는 **필수 기능**이다. (공지사항, 자유게시판, Q&A, 리뷰, 커뮤니티)
기본 기능은 **CRUD** — Create(쓰기), Read(읽기), Update(수정), Delete(삭제) 이다.

게시판에 꼭 필요한 것

- **누가 썼는지** (작성자)
- **내 글만 고칠 수 있는지** (권한)
- **없는 글을 열면** 안내 화면이 나오는지 (404)

| 서비스 | 게시판 모습 | 특징 |
| ------ | ----------- | ---- |
| 에브리타임 | 학교별 자유게시판 | 익명·실명 선택, 신고 기능 |
| 네이버 카페 | 카페별 여러 게시판 | 등급별 쓰기 권한 |
| GitHub Issues | 저장소별 이슈 | 작성자·담당자, 상태(열림/닫힘) |
| **우리 포트폴리오** | 게시판 (오늘) | 작성자 연결, **본인 글만 수정·삭제** |

## 2. 게시판 보안

게시판의 대표적인 위협은 **무단 글 수정·삭제**다. 주소의 **번호만 바꿔서** 남의 글에 접근한다.
7주차에 본 **OWASP A01 접근 제어 실패**와 같은 유형이다.

> **화면에서 버튼만 숨기면?**
> - 6주차 : 관리자 메뉴만 숨겼더니 → 주소로 들어갔다
> - 9주차 : 수정 버튼만 숨기면 → **주소로 들어간다**
>
> → 서버가 반드시 **"이 글의 작성자가 맞나?"** 를 확인해야 한다.

지금까지 서버가 확인한 것을 주차별로 정리하면 다음과 같다.

| 주차 | 기준 | 질문 | 예 |
| ---- | ---- | ---- | -- |
| 5주차 | 로그인 | 누구세요? | 비로그인 → 로그인 화면 |
| 6주차 | 역할(ROLE) | 관리자인가요? | USER → 관리자 페이지 **403** |
| **9주차** | **주인(작성자)** | **이 글을 쓴 사람인가?** | 남의 글 수정 → **403** |

## 3. 오늘의 실습 순서

```
단계 1       단계 2        단계 3·4         단계 5           단계 6
제공 화면 →  글 엔티티  →  글쓰기·목록  →   수정·삭제    →   본인 확인
복사         (작성자 연결)  ·상세 보기       ⚠ 남의 글도      (서버가 글의
                                            고쳐진다!         주인을 확인)
```

⚠ = **일부러 만나는 문제** → 그 자리에서 원인을 알고 고친다.

## 4. 제공 화면과 컨트롤러의 약속

제공 코드를 먼저 복사한다. `pom.xml` 은 그대로 두고 **자바 코드만** 작성한다.

| 파일 | 역할 |
| ---- | ---- |
| `templates/board/list.html` | 게시판 목록 |
| `templates/board/detail.html` | 글 상세 |
| `templates/board/form.html` | 글쓰기 · 수정 **공용** 화면 |
| `templates/error/404.html` | 없는 글 화면 |
| `static/css/board.css` | 게시판 디자인 (관리자 화면과 같은 디자인) |
| `templates/index.html` | 메뉴에 **"게시판"** 추가 |

![메인 메뉴에 게시판 추가](docs/images/week9-nav.png)

화면은 컨트롤러가 **어떤 이름으로 값을 넘겨줄지** 기다리고 있다. 이 이름이 틀리면 화면이 비거나 오류가 난다.

| 화면 | 주소 | 컨트롤러가 넘겨줄 값 |
| ---- | ---- | -------------------- |
| `board/list.html` | `GET /board` | `posts` (글 목록) → "전체 N개" 도 이 목록의 크기 |
| `board/detail.html` | `GET /board/{id}` | `post` (글 1개) |
| `board/form.html` | `GET /board/write`, `/board/{id}/edit` | `postForm` (입력값), `postId` (수정일 때), `error` |

## 5. 게시판 = CRUD

게시판의 4가지 기능은 **JPA 리포지토리가 메서드 수준에서 이미 모두 제공**한다.

| 기능 | SQL | JPA (리포지토리) | 화면 주소 (오늘) | 7주차 REST 로 구현하면? |
| ---- | --- | ---------------- | ---------------- | ----------------------- |
| 쓰기 (Create) | `INSERT` | `save()` | `POST /board/write` | `POST /api/posts` |
| 목록 (Read) | `SELECT` | `findAll()` | `GET /board` | `GET /api/posts` |
| 상세 (Read) | `SELECT … WHERE id` | `findById()` | `GET /board/3` | `GET /api/posts/3` |
| 수정 (Update) | `UPDATE` | `save()` | `POST /board/3/edit` | `PATCH /api/posts/3` |
| 삭제 (Delete) | `DELETE` | `delete()` | `POST /board/3/delete` | `DELETE /api/posts/3` |

**왜 수정·삭제가 PATCH·DELETE 가 아니라 POST 인가?**

- 오늘은 API 가 아니라 기존 **`@Controller` 방식**(화면)으로 개발한다
- **HTML 폼은 GET·POST 만 보낼 수 있다** → PATCH·DELETE 불가
- 그래서 **주소 끝에 할 일을 붙인다** (`/edit`, `/delete`)

화면 주소 접근 규칙

- 목록·상세 : **누구나** (GET)
- 쓰기·수정·삭제 : **로그인한 사람** (폼 → POST)

## 6. 글 엔티티 — Post.java (단계 1)

`model/domain` 폴더에 `Post.java` 를 만든다. 4주차 `TestDB`, 5주차 `Member` 와 같은 방식이고,
**작성자 연결(`@ManyToOne`)만 새로 등장**한다.

```java
@Entity // 게시글 엔티티 : posts 테이블
@Table(name = "posts")
@Data // set/get/tostring 등 필수 메서드 자동 생성
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // 자동 증가 (1, 2, 3 ...)
    private Long id;

    @Column(nullable = false, length = 100) // 제목 : 필수, 100자까지
    private String title;

    @Column(nullable = false, columnDefinition = "TEXT") // 내용 : 긴 글도 저장
    private String content;

    @ManyToOne(fetch = FetchType.LAZY) // 작성자 : 회원 1명이 글 여러 개 (N : 1)
    @JoinColumn(name = "member_id", nullable = false) // 외래 키(FK) 컬럼 이름
    private Member author;

    @Column(nullable = false) // 작성 시간
    private LocalDateTime createdAt;

    private LocalDateTime updatedAt; // 수정 시간 (수정한 적 없으면 null)

    @Column(nullable = false) // 조회수 (연습문제에서 사용)
    private int viewCount = 0;
}
```

### 글과 작성자 — 왜 `@ManyToOne` 인가

**회원 1명이 글을 여러 개 쓴다** → 회원 1 : 글 N.
관계는 **어느 쪽에서 읽느냐**에 따라 이름이 반대가 된다. 우리는 **글(Post) 기준**으로 읽는다.

| 시점 | 읽는 법 | 어노테이션 | 붙는 위치 |
| ---- | ------- | ---------- | --------- |
| 회원에서 보면 | 회원 1명 → 글 여러 개 (1 : N) | `@OneToMany` | Member 클래스 |
| **글에서 보면** | **글 여러 개 → 회원 1명 (N : 1)** | **`@ManyToOne`** | **Post 클래스** |

작성자를 **아이디 글자만** 저장하면 어떻게 될까?

| 문제 | `String writer = "student1"` | `Member author` + `@ManyToOne` |
| ---- | ---------------------------- | ------------------------------ |
| 작성자 이름 보기 | 회원을 다시 찾아야 한다 | `post.author.name` 한 번에 |
| 회원 정보가 바뀌면 | 글 쪽 값과 어긋날 수 있다 | 항상 최신 회원 정보 |
| 없는 회원 이름 입력 | 막을 수 없다 | **DB 의 FK 가 막아 준다** |
| 회원 삭제 시 | 글만 남는다 (주인 없는 글) | FK 때문에 오류 → 처리 방법 필요 (10주차) |

- DB 에서는 **외래 키(FK)** 로 저장된다 : `posts.member_id` = `member.id`
- 자바에서는 **객체**로 다룬다 : `post.getAuthor().getName()` → 작성자 이름까지

### 서버 재시작 → 테이블 확인

터미널 로그에 테이블 생성과 외래 키 두 줄이 나온다.

```
Hibernate: create table posts (id bigint not null auto_increment, content TEXT not null,
           created_at datetime(6) not null, title varchar(100) not null, updated_at datetime(6),
           view_count integer not null, member_id bigint not null, primary key (id)) engine=InnoDB
Hibernate: alter table posts add constraint FK... foreign key (member_id) references member (id)
```

| 자바 필드 | DB 컬럼 | 타입 |
| --------- | ------- | ---- |
| `id` | `id` | bigint (자동 증가, PK) |
| `title` | `title` | varchar(100) |
| `content` | `content` | TEXT |
| `author` | **`member_id`** | bigint (**FK → member.id**) |
| `createdAt` / `updatedAt` | `created_at` / `updated_at` | datetime |
| `viewCount` | `view_count` | int |

- **외래 키(FK) = DB 가 지키는 약속** : `member_id` 는 **반드시 있는 회원 번호**여야 한다
- 그래서 **글 쓴 회원을 지울 때 문제가 생긴다** (10주차 해결)
- `@JoinColumn(name = "member_id")` : DB 에 생길 외래 키 **컬럼 이름**
- `fetch = FetchType.LAZY` : 연결된 회원 객체를 **바로 읽지 않고, 필요할 때 가져온다** (불필요한 조회 감소)

## 7. 글쓰기 준비 — PostForm, PostRepository (단계 2)

`model/dto` 에 `PostForm.java`, `model/repository` 에 `PostRepository.java` 를 만든다.

```java
@Data
public class PostForm { // 글쓰기·수정 화면 → 컨트롤러로 전달되는 데이터(DTO)
    private String title;   // 제목 (input name="title")
    private String content; // 내용 (textarea name="content")
    // 작성자는 받지 않는다 → 로그인한 사람으로 서버가 정한다
}
```

```java
@Repository // 게시글 리포지토리 : save, findAll, findById, delete 는 이미 있다
public interface PostRepository extends JpaRepository<Post, Long> {
}
```

**5주차 DTO 와 비교** — DTO 는 **받지 않는 값**으로 조작을 막는다.

| 구분 | MemberForm (5주차) | PostForm (9주차) |
| ---- | ------------------ | ---------------- |
| 받는 값 | 아이디, 비밀번호, 확인, 이름 | 제목, 내용 |
| 받지 않는 값 | `role` (권한) | **`author` (작성자)** |
| 막는 것 | 권한 조작 | **작성자 바꿔치기** (남의 이름으로 글쓰기) |

## 8. 글쓰기 서비스 — PostService (단계 2)

`model/service` 에 `PostService.java` 를 만든다. 글쓰기 순서는 **① 검사 → ② 작성자 찾기 → ③ 저장**이다.

```java
@Service // 게시판 서비스
public class PostService {
    @Autowired
    private PostRepository postRepository;
    @Autowired
    private MemberRepository memberRepository;

    public List<Post> findAll() { // 전체 목록 (최신 글이 위로)
        return postRepository.findAll(Sort.by(Sort.Direction.DESC, "id"));
    }

    public Post write(PostForm form, String username) { // 글쓰기 (작성자 = 로그인한 회원)
        validate(form);                                           // ① 검사
        Member author = memberRepository.findByUsername(username) // ② 작성자 찾기
                .orElseThrow(() -> new IllegalArgumentException("회원이 존재하지 않습니다."));
        Post post = new Post();
        post.setTitle(form.getTitle().trim());
        post.setContent(form.getContent());
        post.setAuthor(author); // 작성자는 화면이 아니라 서버가 정한다
        post.setCreatedAt(LocalDateTime.now());
        return postRepository.save(post); // ③ 저장 (INSERT)
    }

    private void validate(PostForm form) { // 빈 값 검사 (5주차 회원가입과 같은 방식)
        if (form.getTitle() == null || form.getTitle().isBlank()
                || form.getContent() == null || form.getContent().isBlank()) {
            throw new IllegalArgumentException("제목과 내용을 모두 입력하세요.");
        }
        if (form.getTitle().trim().length() > 100) {
            throw new IllegalArgumentException("제목은 100자까지 입력할 수 있습니다.");
        }
    }
}
```

- `Sort.by(Sort.Direction.DESC, "id")` : 번호 **큰 순서** = 최신 글이 위로
- `username` 은 화면이 아니라 **로그인 정보(`Principal`)** 에서 온다 → 작성자를 속일 수 없다

## 9. 게시판 컨트롤러 — BoardController (단계 2)

`controller` 에 `BoardController.java` 를 만든다.

```java
@Controller // 게시판 화면 컨트롤러
@RequestMapping("/board") // 모든 URL 앞에 /board
public class BoardController {
    @Autowired
    PostService postService;

    @GetMapping // 목록 : GET /board (누구나)
    public String list(Model model) {
        List<Post> posts = postService.findAll();
        model.addAttribute("posts", posts);
        return "board/list";
    }

    @GetMapping("/write") // 글쓰기 화면 : GET /board/write (로그인 필요)
    public String writeForm() {
        return "board/form";
    }

    @PostMapping("/write") // 글쓰기 처리 : POST /board/write
    public String write(PostForm postForm, Principal principal, Model model) {
        try {
            Post post = postService.write(postForm, principal.getName()); // 작성자 = 로그인한 사람
            return "redirect:/board/" + post.getId(); // 저장 후 상세 화면으로
        } catch (IllegalArgumentException e) { // 빈 제목·내용
            model.addAttribute("error", e.getMessage());
            return "board/form"; // 입력값 유지한 채 다시 글쓰기 화면
        }
    }
}
```

- `@RequestMapping("/board")` : 클래스에 붙이면 **모든 메서드 주소 앞에 `/board`** 가 붙는다
- 오류일 때 `board/form` 으로 돌아가도 입력값이 남는 이유 : 파라미터 `PostForm postForm` 이 **자동으로 모델에 `postForm` 이름으로 담기기** 때문

`SecurityConfig.java` 에 한 줄 추가 — **목록·상세는 누구나**

```java
.requestMatchers("/board", "/board/{id:\\d+}").permitAll() // [9주차] 게시판 목록·상세 : 누구나
```

> `{id:\d+}` = **숫자만** → `/board/write`, `/board/my` 는 포함되지 않는다 (로그인 필요).
> `/board/**` 로 넓게 열면 글쓰기 화면까지 누구에게나 열린다.

### 글쓰기 · 목록 테스트

| # | 계정 | 하는 일 | 기대 결과 | 확인 |
| - | ---- | ------- | --------- | ---- |
| 1 | 로그인 안 함 | 메인 → 게시판 메뉴 | 목록, **글쓰기 버튼 없음** | ✅ |
| 2 | 로그인 안 함 | 주소창 `/board/write` | **로그인 화면**으로 이동 | ✅ |
| 3 | student1 | 글쓰기 → 제목·내용 입력 → 등록 | 상세 화면으로 이동 | ✅ `/board/1` |
| 4 | student1 | 제목 비우고 등록 | "제목과 내용을 모두 입력하세요." | ✅ |
| 5 | admin | 글 하나 더 쓰기 | 목록 맨 위에 새 글, 작성자 = 관리자 | ✅ |

**로그인 전 목록** — 글쓰기 버튼이 없다

![게시판 목록 (로그인 전)](docs/images/week9-list-anon.png)

**student1 로그인 후 목록** — 글쓰기 버튼이 보이고, 내 글에는 "나" 표시

![게시판 목록 (로그인 후)](docs/images/week9-list-login.png)

목록의 작성자 칸은 `post.author.name` 이다. **글 → 작성자(Member) → 이름** 으로 바로 따라간다 (`@ManyToOne` 덕분).

**글쓰기 화면**과 **제목을 비우고 등록**했을 때

![글쓰기 화면](docs/images/week9-form.png)

![제목을 비우고 등록](docs/images/week9-empty-error.png)

## 10. 상세 보기 (단계 3)

`PostService` 에 추가 (import : `org.springframework.http.HttpStatus`, `org.springframework.web.server.ResponseStatusException`)

```java
public Post findById(Long id) { // 글 1개 (없으면 404 → templates/error/404.html)
    return postRepository.findById(id)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "글이 존재하지 않습니다."));
}
```

`BoardController` 에 추가

```java
@GetMapping("/{id}") // 상세 : GET /board/3 (누구나)
public String detail(@PathVariable Long id, Model model) {
    Post post = postService.findById(id);
    model.addAttribute("post", post);
    return "board/detail";
}
```

- `@PathVariable` : 주소 안의 `{id}` 값을 꺼낸다 (`/board/3` → `id = 3`)
- `ResponseStatusException(HttpStatus.NOT_FOUND)` → 스프링 부트가 **`templates/error/404.html`** 을 자동으로 보여 준다

| 화면 | 언제 | 만든 주차 |
| ---- | ---- | --------- |
| `error/403.html` | 권한 없음 | 6주차 |
| `error/404.html` | 없는 글 · 없는 주소 | **9주차** (7주차에 "같은 방식"이라고 했던 것) |

**상세 화면 (글쓴이)**

![상세 화면 (글쓴이)](docs/images/week9-detail-owner.png)

**없는 글 `/board/99999` → 404**

![없는 글 404](docs/images/week9-404.png)

## 11. 수정 · 삭제 (단계 4)

### 서비스 — JPA 의 변경 감지(Dirty Checking)

JPA 에는 **`update()` 같은 수정 전용 메서드가 없다.**
**조회한 엔티티의 값을 바꾸고 `save()`** 하면 DB 에 반영된다.

```java
public Post findForEdit(Long id) { // 수정 화면에 보여 줄 글
    Post post = findById(id);
    return post;
}

public Post edit(Long id, PostForm form) { // 글 수정
    Post post = findForEdit(id);
    validate(form);
    post.setTitle(form.getTitle().trim());
    post.setContent(form.getContent());
    post.setUpdatedAt(LocalDateTime.now()); // 수정 시간 기록
    return postRepository.save(post); // id 가 있으니 UPDATE
}

public void delete(Long id) { // 글 삭제
    Post post = findById(id);
    postRepository.delete(post); // DELETE
}
```

`save()` 는 4주차부터 쓰던 **같은 메서드**다. **id 가 있느냐 없느냐**로 INSERT / UPDATE 가 갈린다.

| 상황 | post 의 id | `save()` 가 하는 일 |
| ---- | ---------- | ------------------- |
| 글쓰기 (`write`) | 없음 (null) | **INSERT** |
| 수정 (`edit`) | 있음 (2) | **UPDATE** |

### 컨트롤러

```java
@GetMapping("/{id}/edit") // 수정 화면 : GET /board/3/edit
public String editForm(@PathVariable Long id, Model model) {
    Post post = postService.findForEdit(id);
    PostForm postForm = new PostForm(); // 기존 내용을 폼에 채워서 보여 준다
    postForm.setTitle(post.getTitle());
    postForm.setContent(post.getContent());
    model.addAttribute("postForm", postForm);
    model.addAttribute("postId", id); // 화면이 "수정" 모드로 바뀐다
    return "board/form";
}

@PostMapping("/{id}/edit") // 수정 처리 : POST /board/3/edit
public String edit(@PathVariable Long id, PostForm postForm, Model model) {
    try {
        postService.edit(id, postForm);
        return "redirect:/board/" + id;
    } catch (IllegalArgumentException e) {
        model.addAttribute("error", e.getMessage());
        model.addAttribute("postId", id);
        return "board/form";
    }
}

@PostMapping("/{id}/delete") // 삭제 처리 : POST /board/3/delete
public String delete(@PathVariable Long id) {
    postService.delete(id);
    return "redirect:/board?deleted"; // 목록 + "삭제되었습니다"
}
```

**글쓰기·수정 화면 하나로 쓰기 (`form.html`)** — 화면 하나를 **`postId` 유무**로 나눠 쓴다.

| 구분 | 글쓰기 | 수정 |
| ---- | ------ | ---- |
| `postId` | 없음 | 글 번호 |
| 폼 전송 주소 | `POST /board/write` | `POST /board/{id}/edit` |
| 입력칸 | 빈칸 | 기존 제목·내용 채움 |

```html
<!-- form.html : postId 가 있으면 수정, 없으면 글쓰기 -->
<form th:action="${postId != null} ? @{/board/{id}/edit(id=${postId})} : @{/board/write}" method="post">
```

> `action` 이 아니라 **`th:action`** 을 써야 CSRF 토큰이 자동으로 들어간다 (5주차). 안 그러면 저장 시 403.

### 수정 · 삭제 테스트 — ⚠ 문제 발견

| # | 계정 | 하는 일 | 기대 결과 |
| - | ---- | ------- | --------- |
| 1 | student1 | 내 글 → 수정 → 저장 | 상세에 "수정 시간" 표시 |
| 2 | student1 | 내 글 → 삭제 | 목록 + "글이 삭제되었습니다." |
| 3 | student3 | student1 의 글 열기 | 수정·삭제 버튼 없음 (**화면에서 숨김**) |
| 4 | student3 | 주소창에 `/board/2/edit` 입력 | **어? 수정 화면이 열린다** |
| 5 | student3 | 제목을 바꾸고 저장 | **남의 글이 바뀌었다!** |

6주차 관리자 페이지와 **똑같은 문제**다. **버튼은 숨겼지만, 서버는 확인하지 않았다.**
→ 서버는 무엇을 확인해야 할까?

## 12. 본인 확인 (단계 5)

서버가 확인할 것 : **"로그인한 사람 = 글쓴이?"** → 다르면 `AccessDeniedException` → **403 화면**

관리자는?

- **수정은 본인만** (관리자라도 대신 고치면 안 된다)
- **삭제는 본인 또는 관리자** (규칙 위반 글 정리)

**왜 URL 규칙(`SecurityConfig`)으로는 못 할까?**
`/board/2/edit` 의 주인이 누구인지는 **DB 를 봐야 안다.** 글마다 주인이 다르므로 **서비스 코드**에서 확인한다.

| 구분 | 6주차 관리자 페이지 | 9주차 게시글 |
| ---- | ------------------- | ------------ |
| 기준 | 역할 (`ROLE_ADMIN`) | **주인 (글쓴이)** |
| 확인 위치 | URL 규칙 + `@PreAuthorize` | **서비스 코드** (글마다 주인이 다름) |
| 화면 | 관리자 메뉴 숨김 | 수정·삭제 버튼 숨김 |
| 실패 시 | 403 | 403 |

`PostService` 를 수정한다.
(import : `org.springframework.security.access.AccessDeniedException`, `org.springframework.security.core.Authentication`, `org.springframework.security.core.context.SecurityContextHolder`)

```java
// ① findForEdit() 바꾸기
public Post findForEdit(Long id) { // 수정 화면에 보여 줄 글 (본인 글만)
    Post post = findById(id);
    checkWriter(post); // ★ 추가
    return post;
}

// ② delete() 바꾸기
public void delete(Long id) { // 글 삭제 (본인 또는 관리자)
    Post post = findById(id);
    if (!isAdmin()) checkWriter(post); // ★ 추가 : 관리자는 누구 글이든 삭제 가능
    postRepository.delete(post);
}

// ③ 클래스 아래쪽에 메서드 2개 추가
private void checkWriter(Post post) { // 로그인한 사람이 글쓴이인지 → 아니면 403
    String loginUsername = SecurityContextHolder.getContext().getAuthentication().getName();
    if (!post.getAuthor().getUsername().equals(loginUsername)) {
        throw new AccessDeniedException("본인이 쓴 글만 수정·삭제할 수 있습니다.");
    }
}

private boolean isAdmin() { // 로그인한 사람이 관리자(ROLE_ADMIN)인지
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    return auth.getAuthorities().stream().anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
}
```

- `edit()` 은 `findForEdit()` 를 부르므로 **수정 저장도 자동으로 본인 확인**이 된다
- `SecurityContextHolder` : 서비스처럼 `Principal` 을 받을 수 없는 곳에서 **로그인 정보를 꺼내는 방법** (6주차)
- `AccessDeniedException` → 스프링 시큐리티가 **403** 으로 바꾸고 `error/403.html` 을 보여 준다

### 본인 확인 테스트

| # | 계정 | 하는 일 | 기대 결과 | 확인 |
| - | ---- | ------- | --------- | ---- |
| 1 | student3 | 주소창 `/board/1/edit` (남의 글) | **403 접근 거부 화면** | ✅ |
| 2 | student1 | 내 글 수정 | 수정됨, "수정 시간" 표시 | ✅ |
| 3 | admin | student3 의 글 열기 | **관리자 삭제** 버튼 | ✅ |
| 4 | admin | 관리자 삭제 | 삭제됨 | ✅ |
| 5 | admin | student1 의 글 `/edit` 주소 입력 | **403** (수정은 본인만) | ✅ |

**student3 이 student1 의 글을 열었을 때** — 수정·삭제 버튼이 없다 (1차 : 화면)

![남의 글 상세](docs/images/week9-detail-other.png)

**그래도 주소창에 `/board/1/edit` 를 입력하면** — 서버가 막는다 (2차 : 서비스)

![남의 글 수정 시도 403](docs/images/week9-403-edit.png)

**내 글 수정 후** — "수정" 시간이 표시된다

![수정 후 상세](docs/images/week9-edit-done.png)

**내 글 삭제 후** — `redirect:/board?deleted`

![삭제 후 목록](docs/images/week9-deleted.png)

**admin 이 남의 글을 열었을 때** — 수정 버튼 없이 **관리자 삭제**만 보인다

![관리자 삭제 버튼](docs/images/week9-admin-delete.png)

> **화면(버튼 숨김) + 서비스(본인 확인) = 이중 확인.**
> 화면만 막으면 주소로 뚫리고, 서버만 막으면 사용자가 눌러 보고 나서야 403 을 만난다.

## 13. 전체 테스트 & 오류 해결

처음부터 다시 : 비로그인 목록 → 글쓰기 → 수정 → 남의 글 403 → 관리자 삭제

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| 게시판 목록이 로그인 화면으로 | `/board` **permitAll 누락** (단계 2) |
| 글쓰기 저장 시 403 | 폼에 `th:action` 대신 `action` 사용 → **CSRF** (5주차) |
| `/board/write` 가 누구에게나 열림 | `/board/**` 로 너무 넓게 허용 → **`{id:\d+}`** 사용 |
| 글 제목 클릭 시 404 화면 | 상세(단계 3) 미구현, 또는 없는 번호 |
| 남의 글이 수정됨 | **`checkWriter()` 누락** (단계 5) |
| 글 쓴 회원을 관리자가 삭제하면 500 | **외래 키**(단계 1) 때문 → 10주차에 해결. 지금은 그 회원의 글을 먼저 삭제 |

> 팁 : 오늘 쓴 **글은 깃에 올라가지 않는다.** 글은 **DB** 에 저장되고, 깃에는 **코드만** 올라간다.

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| 게시판 | CRUD = `save()` · `findAll()` / `findById()` · `save()` · `delete()` |
| HTML 폼 | GET·POST 만 가능 → 수정·삭제는 **POST + 주소 끝에 할 일** (`/edit`, `/delete`) |
| `@ManyToOne` | 글 N : 회원 1, 글 쪽에 붙인다, DB 에는 **FK (`member_id`)** |
| `FetchType.LAZY` | 연결된 객체는 **필요할 때** 가져온다 |
| `PostForm` | 작성자를 **받지 않는다** → 서버가 로그인 정보로 정한다 |
| `save()` | id 없으면 INSERT, 있으면 UPDATE (변경 감지) |
| `{id:\d+}` | 숫자만 → 목록·상세만 누구나, `/board/write` 는 로그인 필요 |
| 404 | `ResponseStatusException(NOT_FOUND)` → `error/404.html` |
| 본인 확인 | 서비스에서 **로그인한 사람 = 글쓴이?** → 아니면 `AccessDeniedException` (403) |
| 관리자 | 수정은 본인만, **삭제는 본인 또는 관리자** |
| 이중 확인 | 화면(버튼 숨김) + 서비스(본인 확인) |

---

# 9주차 과제

## 문제 — 게시판 개선하기 (조회수 & 내가 쓴 글 모아 보기)

### ① 조회수

- 상세 화면을 열 때마다 `viewCount` 1 증가
- 힌트 : `PostService` 에 `read(id)` → 컨트롤러 `detail()` 에서 사용
- 확인 : 목록·상세의 조회 숫자

### ② 내가 쓴 글 모아 보기

- `GET /board/my` → **로그인한 사람의 글만, 최신 글이 위로**
- 힌트 : 리포지토리에 **메서드 이름만** 추가
- 힌트 : 목록 화면 재사용, `listTitle` 로 제목 변경

| # | 하는 일 | 기대 결과 |
| - | ------- | --------- |
| ① | 같은 글 상세를 3번 열기 | 조회 3 |
| ② | student1 로그인 → 내가 쓴 글 | student1 의 글만, 제목 "내가 쓴 글" |
| ② | 로그인 안 하고 `/board/my` | 로그인 화면 |

## 풀이 순서

### 1단계. 조회수 증가 메서드 — PostService

상세 보기 전용 `read()` 를 만든다. **찾고 → 값을 1 올리고 → 저장**한다.
수정 때 배운 것처럼 id 가 있으니 `save()` 는 **UPDATE** 가 된다.

```java
public Post read(Long id) { // [9주차 연습문제 ①] 상세 보기 : 조회수 1 증가
    Post post = findById(id);
    post.setViewCount(post.getViewCount() + 1);
    return postRepository.save(post); // id 가 있으니 UPDATE
}
```

> `findById()` 를 그대로 두고 `read()` 를 **따로** 만든 이유 :
> `findById()` 는 수정·삭제에서도 쓰인다. 거기서 조회수가 오르면 안 되므로 **상세 화면에서만** `read()` 를 쓴다.

### 2단계. 상세 화면에서 read() 사용 — BoardController

`detail()` 에서 **한 줄만** 바꾼다.

```java
@GetMapping("/{id}") // 상세 : GET /board/3 (누구나)
public String detail(@PathVariable Long id, Model model) {
    Post post = postService.read(id); // findById → read : 조회수 1 증가
    model.addAttribute("post", post);
    return "board/detail";
}
```

**실행 결과** — 3번 글을 새로 3번 열었더니 조회가 4가 됐다.
글을 쓴 직후 `redirect:/board/3` 으로 **상세 화면이 한 번 열렸기 때문**에 1부터 시작한 것이다. (1 + 3 = 4)

![조회수](docs/images/week9-viewcount.png)

### 3단계. 내가 쓴 글 메서드 — PostRepository

**메서드 이름만** 규칙대로 쓰면 JPA 가 SQL 을 만든다 (4주차, 7주차 검색과 같은 원리).

```java
// [9주차 연습문제 ②] 내가 쓴 글 (최신 글이 위로)
List<Post> findByAuthor_UsernameOrderByIdDesc(String username);
```

| 이름 조각 | 뜻 | SQL 로 바꾸면 |
| --------- | -- | ------------- |
| `findBy` | 찾아라 | `SELECT … FROM posts` |
| `Author_Username` | 작성자(`author`)의 `username` 으로 | `JOIN member … WHERE m.username = ?` |
| `OrderByIdDesc` | 번호 큰 순서(최신 글)로 | `ORDER BY p.id DESC` |

> `_` (밑줄) 은 **객체 안으로 한 단계 들어간다**는 표시다. `author` → `username`.
> `@ManyToOne` 으로 연결해 두었기 때문에 가능한 이름이다.

`PostService` 에 감싸는 메서드를 추가한다.

```java
public List<Post> findMyPosts(String username) { // [9주차 연습문제 ②] 내가 쓴 글
    return postRepository.findByAuthor_UsernameOrderByIdDesc(username);
}
```

### 4단계. /board/my 주소 — BoardController

**목록 화면(`board/list`)을 그대로 재사용**하고, `listTitle` 만 추가로 넘긴다.

```java
@GetMapping("/my") // [9주차 연습문제 ②] 내가 쓴 글 : GET /board/my (로그인 필요)
public String myPosts(Principal principal, Model model) {
    List<Post> posts = postService.findMyPosts(principal.getName());
    model.addAttribute("posts", posts);
    model.addAttribute("listTitle", "내가 쓴 글"); // 목록 화면 재사용, 제목만 변경
    return "board/list";
}
```

목록 화면에서는 `listTitle` 이 **있으면 그 값, 없으면 "게시판"** 을 보여 준다.

```html
<h1><span th:text="${listTitle != null ? listTitle : '게시판'}">게시판</span></h1>
```

> `SecurityConfig` 는 **고치지 않아도 된다.**
> `/board/{id:\d+}` 는 숫자만 허용하므로 `/board/my` 는 `anyRequest().authenticated()` 에 걸려 **자동으로 로그인 필요**가 된다.

**실행 결과** — student1 로 로그인 → 내가 쓴 글

![내가 쓴 글](docs/images/week9-my-posts.png)

## 결과 정리

| # | 하는 일 | 기대 결과 | 확인 |
| - | ------- | --------- | ---- |
| ① | 같은 글 상세를 3번 열기 | 조회 숫자 3 증가 | ✅ |
| ② | student1 로그인 → 내가 쓴 글 | student1 의 글만, 제목 "내가 쓴 글" | ✅ |
| ② | 로그인 안 하고 `/board/my` | 로그인 화면 | ✅ |

### 게시판 주소 전체

| 메서드 | 주소 | 권한 | 하는 일 |
| ------ | ---- | ---- | ------- |
| GET | `/board` | 누구나 | 목록 |
| GET | `/board/{id}` | 누구나 | 상세 (+ 조회수 1 증가) |
| GET | `/board/my` | 로그인 | 내가 쓴 글 |
| GET · POST | `/board/write` | 로그인 | 글쓰기 화면 · 처리 |
| GET · POST | `/board/{id}/edit` | **본인만** | 수정 화면 · 처리 |
| POST | `/board/{id}/delete` | **본인 또는 관리자** | 삭제 |

### 추가 · 수정한 파일

| 구분 | 파일 | 핵심 |
| ---- | ---- | ---- |
| 수업 | `model/domain/Post.java` | `@ManyToOne` 작성자, `viewCount` |
| 수업 | `model/dto/PostForm.java` | 제목·내용만 받는다 |
| 수업 | `model/repository/PostRepository.java` | `JpaRepository<Post, Long>` |
| 수업 | `model/service/PostService.java` | CRUD + `checkWriter()` · `isAdmin()` |
| 수업 | `controller/BoardController.java` | `/board` 화면 컨트롤러 |
| 수업 | `config/SecurityConfig.java` | `/board`, `/board/{id:\d+}` permitAll |
| 수업 | `templates/board/*`, `error/404.html`, `css/board.css`, `index.html` | 게시판 화면 + 메뉴 |
| ① 조회수 | `PostService.read()`, `BoardController.detail()` | 상세에서만 1 증가 |
| ② 내가 쓴 글 | `PostRepository.findByAuthor_UsernameOrderByIdDesc` | 이름만으로 JOIN + 정렬 |
| ② 내가 쓴 글 | `BoardController.myPosts()` | 목록 화면 재사용 + `listTitle` |

이 과제로 확인한 것은 **조회수처럼 값만 바꾸는 것도 `save()` 의 UPDATE 로 처리된다는 점**,
그리고 **`@ManyToOne` 으로 연결해 두면 메서드 이름(`Author_Username`)만으로 작성자 기준 검색이 된다는 점**이다.

---

# 10주차 수업 내용

10주차는 **지난주 게시판에 기능 3개(페이징 · 검색 · 댓글)를 더하는 것**이 목표다.
기말 범위는 9주차 게시판을 기준으로 이렇게 기능을 넓혀 간다.

| 주차 | 게시판에 더해지는 것 |
| ---- | -------------------- |
| 9주차 | 글쓰기·수정·삭제, 작성자, 본인 확인 |
| **10주차 (오늘)** | **페이징, 검색, 댓글** |
| 11주차 | 특강·스터디 모집글(정원) + 포스터 이미지 첨부 + 신청 바구니 |
| 12~14주차 | 실시간 알림, 선착순 신청, 메일·만료 |

## 1. 웹 트렌드 — 페이징 · 검색 · 댓글

### 페이징

글이 1만 개라면? 한 번에 다 보내면 **화면도 느리고 서버도 힘들다.**
→ 필요한 만큼만 **나눠서** 보여 준다 = **페이징**

| 방식 | 예 | 장점 | 단점 |
| ---- | -- | ---- | ---- |
| **페이지 번호 (오늘)** | 네이버 검색 결과, 게시판 | 원하는 위치로 바로 이동 | 클릭이 필요 |
| 더보기 버튼 | 유튜브 댓글 | 간단, 흐름 유지 | 중간 위치로 이동 어려움 |
| 무한 스크롤 | 인스타그램, 쇼츠 | 끊김 없이 계속 보기 | 끝을 알기 어렵고 다시 찾기 어려움 |

### 검색

글이 많아질수록 사람들은 목록보다 **검색**으로 찾는다. 규모에 따라 방법이 다르고, **검색 결과에도 페이징이 필요하다.**

| 방법 | 쓰는 곳 | 장점 | 단점 |
| ---- | ------- | ---- | ---- |
| **`LIKE '%검색어%'` (오늘)** | 작은 게시판, 관리자 화면 | SQL 한 줄, 바로 사용 | 글이 아주 많으면 느림 |
| 전문 검색 (FULLTEXT) | 중간 규모 게시판 | 단어 단위로 빠르게 | 한글 설정이 필요 |
| 검색 엔진 (Elasticsearch) | 쇼핑몰, 포털, 대형 커뮤니티 | 빠르고 똑똑한 검색 | 서버를 따로 운영 |

### 댓글

글에 대한 대화가 일어나는 곳이다. 서비스마다 **누가 썼는지, 누가 지울 수 있는지, 글이 지워지면 댓글은?** 의 규칙이 있다.

| 서비스 | 댓글 모습 | 삭제 규칙 |
| ------ | --------- | --------- |
| 유튜브 | 좋아요 · 고정 댓글, 답글 | 본인, 채널 주인 |
| 에브리타임 | 익명 번호(익명1, 익명2), 대댓글 | 본인, 신고 누적 시 숨김 |
| 네이버 뉴스 | 작성자 일부 공개, 댓글 이력 | 본인, 운영 정책 |
| **우리 게시판 (오늘)** | 작성자 이름, 작성 시간 | **본인 또는 관리자** (9주차 규칙 그대로) |

## 2. 오늘의 실습 순서

```
단계 0          단계 1        단계 2         단계 3·4          단계 5·6
제공 화면 복사 → 페이징     →  검색       →  댓글 쓰기·삭제 →  삭제 정리
테스트 글 105개  ⚠ 글이 너무                               ⚠ 댓글 달린 글 삭제 500
                   많다                                     ⚠ 글 쓴 회원 삭제 500
```

## 3. 제공 화면과 컨트롤러의 약속 (단계 0)

`10주차_제공코드` 폴더의 파일을 **9주차 화면 위에 덮어쓴다.** 덮어써도 지금 상태 그대로 동작하고,
페이지 번호·댓글 영역은 **컨트롤러가 값을 넘겨줄 때** 나타난다.

| 파일 | 바뀐 것 |
| ---- | ------- |
| `templates/board/list.html` | 페이지 번호 + 검색창 |
| `templates/board/detail.html` | 댓글 영역 |
| `static/css/board.css` | 페이지 번호 · 검색 · 댓글 디자인 |
| `10주차_테스트글_105개.sql` | 실습용 글 (깃에는 올리지 않는다) |

| 화면 | 컨트롤러가 넘겨줄 값 | 그러면 화면에 | 언제 |
| ---- | -------------------- | ------------- | ---- |
| `board/list.html` | `posts` (글 목록) | 글 목록 표 | 9주차부터 |
| | **`page`** (페이지 정보) | 페이지 번호가 나타남 | 단계 1 |
| | **`keyword`** (검색어) | 검색창 유지 · 검색 결과 안내 | 단계 2 |
| `board/detail.html` | `post` (글 1개) | 글 내용 | 9주차부터 |
| | **`comments`** (댓글 목록) | 댓글 영역이 나타남 | 단계 3 |

### 글이 많아지면? — 테스트 글 105개

MySQL 확장에서 `10주차_테스트글_105개.sql` 을 실행한다.

- 관리자 이름으로 **"테스트 글 1 ~ 105"** 가 생긴다 (직접 쓴 글 3개와 합쳐 **108개**)
- **8번째 글마다** 내용에 "스프링 스터디 모집" (검색 실습용, 13개)

```sql
-- 재귀 CTE 로 1~105 숫자를 만들어 한 번에 INSERT
INSERT INTO posts (title, content, member_id, created_at, view_count)
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 105)
SELECT CONCAT('테스트 글 ', n),
       CONCAT('페이징 확인용 ', n, '번째 글입니다.', IF(n % 8 = 0, ' 이번 주 스프링 스터디 모집 공지', '')),
       @author, NOW() - INTERVAL (106 - n) MINUTE, 0
FROM seq;
```

목록을 새로고침하면 **글 100개 이상이 한 화면에 쭉** 나온다. ⚠ 왜 문제일까?

| 순서 | 지금 (9주차) | 바라는 모습 |
| ---- | ------------ | ----------- |
| DB 에서 꺼내기 | 전체 글 (`findAll`) | **10개만** |
| 화면에 그리기 | 105줄 이상 | 10줄 + 페이지 번호 |
| 글이 1만 개라면 | 1만 줄, 점점 느려짐 | 언제나 10줄 |

→ 보는 건 위쪽 10개뿐인데 나머지는 낭비다. **10개씩 나눠서 꺼내 보자.**

## 4. 페이징 개념 — Pageable 과 Page

스프링이 준비해 둔 페이징 도구 두 가지

- **`Pageable`** : 몇 번째 페이지, 몇 개씩, 어떤 순서로 (**요청**)
- **`Page`** : 이번 페이지의 글 + 페이지 정보 (**결과**)

`PageRequest.of(페이지, 개수, 정렬)` 로 만든다. **페이지 번호는 0 부터** (화면에는 1 부터).

| 주소 | page | SQL (최신순) | 보이는 글 |
| ---- | ---- | ------------ | --------- |
| `/board` | 0 | `LIMIT 10 OFFSET 0` | 1~10번째 |
| `/board?page=1` | 1 | `LIMIT 10 OFFSET 10` | 11~20번째 |
| `/board?page=2` | 2 | `LIMIT 10 OFFSET 20` | 21~30번째 |

> **OFFSET** = "앞에서 몇 개를 **건너뛸지**". OFFSET 은 `page × 10` 이다.

## 5. 페이징 적용 (단계 1)

### ① 서비스 — PostService

`findById()` 위에 추가한다. (import : `org.springframework.data.domain.Page`, `org.springframework.data.domain.PageRequest`)

```java
public static final int PAGE_SIZE = 10; // 한 페이지에 보여 줄 글 수

// [10주차] 단계 1 : 페이지 목록 (page 는 0 부터)
public Page<Post> findPage(int page) { // 반환 타입이 Page
    PageRequest pageable = PageRequest.of(Math.max(page, 0), PAGE_SIZE, Sort.by(Sort.Direction.DESC, "id"));
    return postRepository.findAll(pageable); // SELECT ... ORDER BY id DESC LIMIT 10 OFFSET page*10
}
```

| `PageRequest.of( ① , ② , ③ )` | 뜻 | 예 |
| ----------------------------- | -- | -- |
| ① `Math.max(page, 0)` | 몇 번째 페이지 (0부터) | `?page=-1` 같은 이상한 값 → 0 |
| ② `PAGE_SIZE` | 한 페이지에 몇 개 | 10 |
| ③ `Sort.by(DESC, "id")` | 정렬 순서 | id 큰 것부터 = 최신 글이 위로 |

> `findAll(pageable)` 은 **`JpaRepository` 에 이미 있다** → 리포지토리는 고치지 않는다.

### ② 컨트롤러 — BoardController 의 list()

(import : `org.springframework.data.domain.Page`, `org.springframework.web.bind.annotation.RequestParam`)

```java
@GetMapping // 목록 : GET /board?page=0 (누구나)
public String list(@RequestParam(defaultValue = "0") int page, Model model) {
    Page<Post> posts = postService.findPage(page);   // 페이지 단위로 10개씩
    model.addAttribute("posts", posts.getContent()); // 이번 페이지의 글 목록
    model.addAttribute("page", posts);               // 페이지 정보 → 화면에 번호가 생긴다
    return "board/list";
}
```

**`Page` 객체가 알려 주는 것** (화면이 `page` 로 꺼내 쓴다)

| Page 메서드 | 뜻 | 제공 화면에서 |
| ----------- | -- | ------------- |
| `getContent()` | 이번 페이지의 글 10개 | 표의 줄 (`posts`) |
| `getNumber()` | 현재 페이지 번호 (0부터) | 파란색으로 표시 |
| `getTotalPages()` / `getTotalElements()` | 전체 페이지 수 / 전체 글 수 | "1 / 11 페이지", "전체 108개" |
| `isFirst()` / `isLast()` | 첫 · 마지막 페이지인가 | 이전 · 다음 버튼 막기 |

### 페이징 테스트

| # | 주소 | 기대 결과 | 확인 |
| - | ---- | --------- | ---- |
| 1 | `/board` | 글 10개 + 페이지 번호, "1 / 11 페이지" | ✅ 10개, 전체 108개 |
| 2 | 페이지 번호 2 클릭 | 다음 글 10개, 주소 `/board?page=1` | ✅ |
| 3 | 마지막 페이지 | 남은 글만 (예 : 8개) | ✅ 8개 |
| 4 | `/board?page=-1` | 첫 페이지 (오류 없음) | ✅ |
| 5 | `/board?page=999` | 빈 목록 (오류 없음) | ✅ |

> **화면은 1페이지, 주소는 `page=0`** — 사람은 1부터, 컴퓨터는 0부터 센다.

**첫 페이지 — 10개 + 페이지 번호 ("1 / 11 페이지")**

![페이징 1페이지](docs/images/week10-page1.png)

**2 를 클릭 → 주소 `/board?page=1`**

![페이징 2페이지](docs/images/week10-page2.png)

### 코드 돋보기 : 페이징이 보내는 SQL

페이지 1장을 그릴 때 SQL 은 **2번** 나간다. (실제 터미널 로그)

```
select p1_0.id, ..., p1_0.view_count from posts p1_0 order by p1_0.id desc limit ?,?   ← ① 글 10개
select count(p1_0.id) from posts p1_0                                                 ← ② 전체 글 수
```

- ② 는 **"1 / 11 페이지", "전체 108개"** 를 위해 필요하다 (마지막 페이지처럼 개수를 이미 알면 생략)
- 첫 페이지(OFFSET 0)는 `limit ?` 하나만 쓰기도 한다
- **OFFSET 의 약점** : `OFFSET 10000` = 1만 개를 세고 버린 뒤 10개 → **뒤 페이지일수록 느려진다**
  - 큰 서비스 : "마지막으로 본 id 다음부터" (`WHERE id < 마지막id`) = **키셋 페이징(keyset pagination)**

| 구분 | **Page (오늘)** | Slice |
| ---- | --------------- | ----- |
| count SQL | 있음 | 없음 |
| 알 수 있는 것 | 전체 개수, 전체 페이지 수 | 다음 페이지가 있는지만 |
| 어울리는 화면 | **페이지 번호** | 더보기, 무한 스크롤 |

## 6. 검색 개념 — JPQL

"스터디" 가 들어간 글을 찾으려면?

- SQL : `WHERE title LIKE '%스터디%' OR content LIKE '%스터디%'`
- `%` = 0개 이상의 아무 문자 → 앞뒤에 무엇이 와도 된다

메서드 이름으로 만들면 `findByTitleContainingOrContentContaining(...)` — **너무 길어 읽기 어렵다.**
그래서 **JPQL** 로 쿼리를 직접 쓴다 (`@Query`). SQL 과 거의 같지만 **엔티티와 필드 이름**으로 쓰고,
JPA 가 MySQL 용 SQL 로 바꿔서 보낸다 (PostgreSQL 등에도 호환).

| 방법 | 쓰는 모습 | 대상 | 특징 |
| ---- | --------- | ---- | ---- |
| SQL | `SELECT * FROM posts WHERE title LIKE ...` | 테이블 · 컬럼 | DB 에서 직접 실행 |
| 메서드 이름 (5 · 9주차) | `findByTitleContaining(...)` | 필드 | 조건이 길면 읽기 어려움 |
| **JPQL (오늘)** | `SELECT p FROM Post p WHERE p.title LIKE ...` | **엔티티 · 필드** | 조건이 길어도 한눈에 |

## 7. 검색 적용 (단계 2)

### ① 리포지토리 — PostRepository

(import : `Page`, `Pageable`, `org.springframework.data.jpa.repository.Query`, `org.springframework.data.repository.query.Param`)

```java
// [10주차] 단계 2 : 제목 또는 내용에 검색어가 들어간 글 (JPQL)
@Query("SELECT p FROM Post p WHERE p.title LIKE %:keyword% OR p.content LIKE %:keyword%")
Page<Post> search(@Param("keyword") String keyword, Pageable pageable);
```

| 조각 | 뜻 |
| ---- | -- |
| `Post p` | 엔티티 `Post` 를 p 라고 부른다 (테이블 이름 `posts` 가 아님) |
| `:keyword` | 값이 들어갈 자리 — `@Param("keyword")` 와 **이름이 같아야** 한다 |
| `%:keyword%` | 자리 앞뒤에 % → "검색어가 **들어간**" |
| `Pageable pageable` | **맨 뒤에 두면** ORDER BY · LIMIT · count 를 스프링이 붙여 준다 |

> 인터페이스라서 구현 코드가 없다. 실행할 때 **스프링이 프록시 구현체**를 만들어 준다.

### ② 서비스 — findPage() 에 keyword 추가

```java
// [10주차] 단계 2 : 페이지 목록 + 검색 (검색어가 없으면 전체)
public Page<Post> findPage(String keyword, int page) {
    PageRequest pageable = PageRequest.of(Math.max(page, 0), PAGE_SIZE, Sort.by(Sort.Direction.DESC, "id"));
    if (keyword == null || keyword.isBlank()) { // 앞이 true면 뒤를 실행하지 않음
        return postRepository.findAll(pageable);
    }
    return postRepository.search(keyword.trim(), pageable); // 검색 결과도 10개씩
}
```

| keyword | 실행 | 결과 |
| ------- | ---- | ---- |
| `null` (주소에 없음) | `findAll(pageable)` | 전체 글 |
| `""`, `"   "` (빈칸 검색) | `findAll(pageable)` | 전체 글 (`isBlank()` = 비었거나 공백뿐) |
| `" 스터디 "` | `search("스터디", pageable)` | `trim()` 으로 앞뒤 공백 제거 후 검색 |

> **같은 `pageable` 을 넘긴다** → 검색 결과도 10개씩, 최신순.
> 매개변수를 바꿨으므로 컨트롤러에서 컴파일 오류가 난다 → 계속 수정한다.

### ③ 컨트롤러 — list() 에 keyword 추가

```java
@GetMapping // 목록 : GET /board?page=0&keyword=스프링 (누구나)
public String list(@RequestParam(defaultValue = "0") int page,
                   @RequestParam(required = false) String keyword, Model model) {
    Page<Post> posts = postService.findPage(keyword, page);
    model.addAttribute("posts", posts.getContent());
    model.addAttribute("page", posts);
    model.addAttribute("keyword", keyword); // 검색창에 검색어 유지, 페이지 링크에도 붙인다
    return "board/list";
}
```

**`@RequestParam` 의 세 가지 모습**

| 쓰는 모습 | 주소에 값이 없으면 | 어디에 |
| --------- | ------------------ | ------ |
| `@RequestParam(defaultValue = "0") int page` | `"0"` 을 대신 넣는다 | 페이지 번호 (**int 는 null 이 될 수 없음**) |
| `@RequestParam(required = false) String keyword` | `null` (오류 아님) | 검색어 (없어도 되는 값) |
| `@RequestParam String keyword` (아무것도 안 씀) | **400 오류** | 꼭 필요한 값 (기본이 `required = true`) |

> **keyword 를 왜 다시 넘기나?** HTTP 는 **무상태(stateless)** — 앞 요청의 검색어를 기억하지 않는다.
> 그래서 검색창에 입력한 단어를 유지하고, 페이지 링크에도 붙인다.

### 검색 테스트

| # | 검색어 | 기대 결과 | 확인 |
| - | ------ | --------- | ---- |
| 1 | 스터디 | 13개 이상 (테스트 글 13 + 직접 쓴 글), 2페이지 | ✅ 14개 |
| 2 | (1번 결과에서) 2 클릭 | 검색 결과의 2페이지 (`keyword=` 유지) | ✅ 4개, `?page=1&keyword=스터디` |
| 3 | 파이썬 | "검색 결과가 없습니다." | ✅ |
| 4 | (빈칸) | 전체 목록 | ✅ 전체 108개 |
| 5 | `' OR 1=1 --` | 결과 0개 (SQL 로 실행되지 않는다) | ✅ 0개 |

> **검색어가 페이지 링크에 붙는 이유** : 2페이지 주소 = `/board?page=1&keyword=스터디`.
> 검색어가 빠지면 → **전체 글의 2페이지**로 바뀌어 버린다.

**"스터디" 검색 결과**

![스터디 검색](docs/images/week10-search.png)

**"파이썬" — 결과 없음**

![검색 결과 없음](docs/images/week10-search-none.png)

### 코드 돋보기 : 파라미터 바인딩 — 5번 `' OR 1=1 --` 은 왜 0개일까?

검색어를 SQL 에 **이어 붙이면** SQL 인젝션이 된다.

```java
// 하면 안 되는 코드
String sql = "SELECT * FROM posts WHERE title LIKE '%" + keyword + "%'";
// keyword = ' OR 1=1 -- 이면
// SELECT * FROM posts WHERE title LIKE '%' OR 1=1 -- %'   → 1=1 은 항상 참 → 모든 글
```

`@Query` 의 `:keyword` 는 **자리(`?`)만** 만든다. 실제 터미널 로그 :

```
select ... from posts p1_0 where p1_0.title like replace(?,'\\','\\\\') or p1_0.content like replace(?,'\\','\\\\') ...
```

검색어는 SQL 문장이 아니라 **값으로 따로 전달**된다 → 따옴표도 그냥 글자다.
DB 입장에서 `' OR 1=1 --` 는 그냥 **11글자짜리 문자열 값**이다.

| 구분 | 문자열 이어 붙이기 | **파라미터 바인딩 (오늘)** |
| ---- | ------------------ | -------------------------- |
| SQL 모양 | 검색어에 따라 바뀜 | 항상 같음 (`like ?`) |
| `' OR 1=1 --` | SQL 문법으로 실행 → 전체 글 노출 | 그냥 글자 → 0개 |
| 따옴표 처리 | 개발자가 직접 | DB 드라이버가 알아서 |

![SQL 인젝션 시도 → 0개](docs/images/week10-search-injection.png)

## 8. 글과 댓글

댓글은 **어느 글에, 누가** 썼는지 알아야 한다. 댓글 기준으로 **둘 다 N : 1** 이다.

- 글 1 : 댓글 N → `@ManyToOne Post post`
- 회원 1 : 댓글 N → `@ManyToOne Member author`
- `comments` 테이블(N쪽)에 **외래 키 2개** : `post_id → posts.id`, `member_id → member.id`
- 주소도 "글 아래의 댓글" 모양 : `POST /board/3/comments` = 3번 글에 댓글 쓰기

| 구분 | 글 (Post, 9주차) | 댓글 (Comment, 오늘) |
| ---- | ---------------- | -------------------- |
| 외래 키 | `member_id` (작성자) | **`post_id` (어느 글) + `member_id` (작성자)** |
| 화면 | 목록 · 상세 · 글쓰기 화면 따로 | **글 상세 화면 안에** |
| 쓰기 주소 | `POST /board/write` | `POST /board/3/comments` |
| 삭제 규칙 | 본인 또는 관리자 | 본인 또는 관리자 (같음) |

## 9. 댓글 엔티티 — Comment.java (단계 3)

`model/domain` 에 `Comment.java` 를 만든다.

```java
@Entity // 댓글 엔티티 : comments 테이블
@Table(name = "comments")
@Data
public class Comment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, length = 500) // 댓글 내용 : 필수, 500자까지
    private String content;
    @ManyToOne(fetch = FetchType.LAZY) // 어느 글의 댓글인지 (글 1 : 댓글 N)
    @JoinColumn(name = "post_id", nullable = false) // 외래 키 → posts.id
    private Post post;
    @ManyToOne(fetch = FetchType.LAZY) // 댓글 작성자 (9주차 글 작성자와 같은 방법)
    @JoinColumn(name = "member_id", nullable = false) // 외래 키 → member.id
    private Member author;
    @Column(nullable = false) // 작성 시간
    private LocalDateTime createdAt;
}
```

| 어노테이션 | 뜻 | 9주차 Post |
| ---------- | -- | ---------- |
| `@Entity` + `@Table(name = "comments")` | 이 클래스 = comments 테이블 | posts |
| `@Id` + `@GeneratedValue(IDENTITY)` | 번호 자동 증가 (1, 2, 3 ...) | 같음 |
| `@Column(nullable = false, length = 500)` | 필수, 최대 500자 → `varchar(500) not null` | 제목 100자 |

**재시작 → 터미널에서 테이블 생성 확인 (실제 로그)**

```
create table comments (id bigint not null auto_increment, content varchar(500) not null,
       created_at datetime(6) not null, member_id bigint not null, post_id bigint not null, primary key (id))
alter table comments add constraint ... foreign key (member_id) references member (id)   ← 누가
alter table comments add constraint ... foreign key (post_id) references posts (id)      ← 어느 글
```

### 코드 돋보기 : 지연 로딩 (LAZY)

`@ManyToOne(fetch = FetchType.LAZY)` → 댓글을 꺼낼 때 **글 · 작성자는 아직 꺼내지 않는다.**
그 전까지 **빈 껍데기 프록시**가 자리를 지키고, **쓰는 순간** SQL 이 나간다.

```
select ... from posts where id=?                 ← 글
select ... from comments where post_id=?         ← 댓글 목록
select ... from member where id=?                ← 이름을 쓸 때
```

| 구분 | **지연 로딩 LAZY (오늘)** | 즉시 로딩 EAGER |
| ---- | ------------------------- | --------------- |
| 언제 꺼내나 | 쓸 때 | 댓글과 함께 바로 |
| 기본값 | `@OneToMany` | **`@ManyToOne`** → 그래서 직접 LAZY 로 바꾼다 |
| 장점 / 단점 | 안 쓰는 데이터는 안 꺼냄 / 쓸 때마다 SQL (→ N+1) | 코드가 단순 / 안 쓰는 글 · 회원까지 매번 조회 |

## 10. 댓글 리포지토리 · 서비스 · 컨트롤러 (단계 3)

### CommentRepository

```java
@Repository // 댓글 리포지토리
public interface CommentRepository extends JpaRepository<Comment, Long> {
    List<Comment> findByPostOrderByIdAsc(Post post); // 이 글의 댓글 (오래된 순)
}
```

| 이름 조각 | 뜻 | SQL (실제 로그) |
| --------- | -- | --------------- |
| `findBy` | 찾는다 | `select ... from comments` |
| `Post` | post 필드가 같은 (**객체를 넘기면 id 로 비교**) | `where post_id=?` |
| `OrderByIdAsc` | id 오름차순 = **오래된 댓글이 위** | `order by id` |

### CommentService

필드 3개 — `commentRepository`(댓글 저장·조회·삭제), `memberRepository`(작성자 찾기),
**`postService`(9주차, 글 찾기 — 없으면 404 처리까지 재사용)**

```java
@Service // 댓글 서비스
public class CommentService {
    @Autowired
    private CommentRepository commentRepository;
    @Autowired
    private MemberRepository memberRepository;
    @Autowired
    private PostService postService; // 글 찾기는 9주차 PostService 를 그대로 쓴다

    public List<Comment> findByPost(Post post) { // 이 글의 댓글 목록
        return commentRepository.findByPostOrderByIdAsc(post);
    }

    public Comment write(Long postId, String content, String username) { // 댓글 쓰기
        if (content == null || content.isBlank() || content.length() > 500) {   // ① 검사
            throw new IllegalArgumentException("댓글은 1~500자로 입력하세요.");
        }
        Post post = postService.findById(postId); // 없는 글이면 404            // ② 찾기
        Member author = memberRepository.findByUsername(username)
                .orElseThrow(() -> new IllegalArgumentException("회원이 존재하지 않습니다."));
        Comment comment = new Comment();
        comment.setContent(content.trim());
        comment.setPost(post);     // 어느 글의 댓글인지
        comment.setAuthor(author); // 작성자는 서버가 정한다
        comment.setCreatedAt(LocalDateTime.now());
        return commentRepository.save(comment); // INSERT                        // ③ 저장
    }
}
```

> 작성자는 화면에서 받지 않는다 (남의 이름 쓰기 방지). 로그인 정보에서 꺼낸 **username 문자열**로 받는다.

### CommentController

```java
@Controller // 댓글 컨트롤러 : 처리 후 글 상세 화면으로 돌아간다
@RequestMapping("/board/{postId}/comments") // 댓글은 글 아래에 있다 → 주소도 글 아래
public class CommentController {
    @Autowired
    CommentService commentService;

    @PostMapping // 댓글 쓰기 : POST /board/3/comments (로그인 필요)
    public String write(@PathVariable Long postId,
                        @RequestParam(defaultValue = "") String content,
                        Principal principal) {
        try {
            commentService.write(postId, content, principal.getName());
            return "redirect:/board/" + postId + "#comments"; // 댓글 위치로
        } catch (IllegalArgumentException e) { // 빈 댓글, 500자 초과
            return "redirect:/board/" + postId + "?commentError#comments";
        }
    }
}
```

| 클래스 위 `@RequestMapping` | + 메서드 위 | = 최종 주소 | 언제 |
| --------------------------- | ----------- | ----------- | ---- |
| `/board/{postId}/comments` | `@PostMapping` | `POST /board/3/comments` (댓글 쓰기) | 단계 3 |
| `/board/{postId}/comments` | `@PostMapping("/{id}/delete")` | `POST /board/3/comments/7/delete` (삭제) | 단계 4 |

| 값을 받는 방법 | 언제 | 오늘의 예 |
| -------------- | ---- | --------- |
| DTO (5 · 9주차) | 값이 여러 개 | `PostForm postForm` (제목 + 내용) |
| **`@RequestParam`** | 값이 1~2개 | `@RequestParam String content` (댓글 내용) |
| `@PathVariable` (6 · 7주차) | 주소 안의 값 | `/board/{postId}/comments` 의 postId |

### 상세 화면에 댓글 넘기기 — BoardController

```java
@Autowired // ① 필드 추가 (postService 아래)
CommentService commentService;

@GetMapping("/{id}") // 상세 : GET /board/3 (누구나)
public String detail(@PathVariable Long id, Model model) {
    Post post = postService.read(id); // (9주차 연습문제 : 조회수 증가)
    model.addAttribute("post", post);
    model.addAttribute("comments", commentService.findByPost(post)); // ② 댓글 목록 → 화면에 댓글 영역
    return "board/detail";
}
```

> `comments` 를 넘기는 순간 → 제공 화면(`detail.html`)에 **댓글 영역이 나타난다** (3장의 약속).

### 코드 돋보기 : POST 다음엔 redirect (PRG 패턴)

댓글 등록 후 `return "board/detail"` 로 화면을 바로 돌려주면? **F5 → "양식 다시 제출" → 댓글 2번 등록.**
그래서 **POST → Redirect → GET** (PRG). 새로고침해도 **조회만** 다시 한다.

| 구분 | `return "board/form"` (9주차 수정 실패) | `return "redirect:/board/3"` (댓글) |
| ---- | --------------------------------------- | ----------------------------------- |
| 브라우저 요청 | 1번 | 2번 (POST → 302 → GET) |
| 새로고침하면 | POST 다시 (중복 위험) | **GET 만 다시** |
| model 값 | 화면에 그대로 전달 | 사라진다 → **주소 파라미터로** (`?commentError`) |
| 쓰는 때 | 입력값을 살려 다시 보여 줄 때 | 처리가 끝난 뒤 |

- `#comments` = 페이지 안의 위치 (서버로 가지 않는다) → 댓글 위치로 스크롤
- HTML 폼은 GET · POST 만 → 삭제도 `POST .../delete`

### 댓글 테스트

| # | 계정 | 하는 일 | 기대 결과 | 확인 |
| - | ---- | ------- | --------- | ---- |
| 1 | 로그인 안 함 | 글 상세 열기 | 댓글 영역 + "로그인하면 댓글을 쓸 수 있습니다." | ✅ |
| 2 | student3 | student1 의 글에 댓글 | 댓글 위치로 이동, 작성자 = 김학생 | ✅ `/board/1#comments` |
| 3 | student1 | 같은 글에 답글 | 오래된 댓글이 위로 | ✅ |
| 4 | student1 | 빈칸으로 등록 | "댓글은 1~500자로 입력하세요." | ✅ |
| 5 | admin | 같은 글에 댓글 | 작성자 = 관리자, 댓글 수 3 | ✅ |
| 6 | admin | 등록 직후 F5 | 댓글이 늘지 않는다 (PRG) | ✅ 3 → 3 |

**로그인 안 함 — 댓글 영역 + 안내 문구**

![댓글 로그인 안내](docs/images/week10-comment-anon.png)

**빈 댓글 → 안내 문구**

![빈 댓글 오류](docs/images/week10-comment-error.png)

## 11. 댓글 삭제 (단계 4)

### ① 서비스 — CommentService 에 추가

(import : `HttpStatus`, `ResponseStatusException`, `AccessDeniedException`, `Authentication`, `SecurityContextHolder`)

```java
public void delete(Long id) { // 댓글 삭제 (본인 또는 관리자)
    Comment comment = commentRepository.findById(id)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "댓글이 존재하지 않습니다."));
    if (!isAdmin()) checkWriter(comment);
    commentRepository.delete(comment); // DELETE
}

private void checkWriter(Comment comment) { // 로그인한 사람이 댓글 작성자인지 → 아니면 403
    String loginUsername = SecurityContextHolder.getContext().getAuthentication().getName();
    if (!comment.getAuthor().getUsername().equals(loginUsername)) {
        throw new AccessDeniedException("본인이 쓴 댓글만 삭제할 수 있습니다.");
    }
}

private boolean isAdmin() { // 로그인한 사람이 관리자인지
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    return auth.getAuthorities().stream().anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
}
```

| 상황 | 결과 | 어떻게 |
| ---- | ---- | ------ |
| 없는 댓글 | 404 | `ResponseStatusException` |
| 관리자 | 검사 건너뜀 | `isAdmin()` — 역할 목록 중 `ROLE_ADMIN` 이 **하나라도 있으면**(`anyMatch`) true |
| 남의 댓글 | 403 | `AccessDeniedException` |

### ② 컨트롤러 — CommentController 에 추가

```java
@PostMapping("/{id}/delete") // 댓글 삭제 : POST /board/3/comments/7/delete
public String delete(@PathVariable Long postId, @PathVariable Long id) {
    commentService.delete(id);
    return "redirect:/board/" + postId + "?commentDeleted#comments";
}
```

| 구분 | 글 삭제 (9주차) | 댓글 삭제 (오늘) |
| ---- | --------------- | ---------------- |
| 확인 | `checkWriter(post)` | `checkWriter(comment)` |
| 관리자 | 누구 글이든 삭제 | 누구 댓글이든 삭제 |
| 글 주인이 남의 댓글을? | - | **삭제 불가** (댓글 주인이 아님) |

### 댓글 삭제 테스트 — ⚠ 문제 발견

| # | 계정 | 하는 일 | 기대 결과 |
| - | ---- | ------- | --------- |
| 1 | student3 | 내 댓글 보기 | 삭제 버튼 |
| 2 | student1 | 내 글의 student3 댓글 | 삭제 버튼 없음 |
| 3 | admin | 같은 글 보기 | 관리자 삭제 버튼 |
| 4 | student3 | 내 댓글 삭제 | "댓글이 삭제되었습니다." |
| 5 | student1 | 댓글 달린 내 글 삭제 | **어? 500 오류!** |

**student3 — 내 댓글에만 삭제 버튼**

![내 댓글 삭제 버튼](docs/images/week10-comment-mine.png)

**admin — 모든 댓글에 관리자 삭제**

![관리자 댓글 삭제](docs/images/week10-comment-admin.png)

**student3 이 내 댓글 삭제 후**

![댓글 삭제 후](docs/images/week10-comment-deleted.png)

5번의 오류 메시지 : `Cannot delete or update a parent row: a foreign key constraint fails …`

- `comments` 의 `post_id` 가 **이 글을 가리키고 있다**
- 9주차에 미뤄 둔 **"글 쓴 회원 삭제 500"** 과 같은 원인이다

## 12. 연관 데이터 삭제

외래 키 = "이 댓글은 **있는** 글 것". 가리키는 데이터가 있으면 → **DB 가 삭제를 거부**한다 (**참조 무결성**).

| 방법 | 설명 | 장점 | 단점 |
| ---- | ---- | ---- | ---- |
| 삭제 막기 | 연결된 데이터가 있으면 "삭제할 수 없음" | 간단, 데이터 보존 | 지우고 싶어도 못 지움 |
| 함께 삭제 (cascade) | 글을 지울 때 댓글도 같이 | 깔끔 | 같이 지워진 것은 되돌릴 수 없음 |
| 삭제 표시 | 지우지 않고 "삭제된 글입니다" 로 | 실제 서비스 방식 | 조회마다 걸러야 해서 복잡 |

**무엇을 지우느냐에 따라 다르게 고른다.**

| 지우는 것 | 연결된 것 | 오늘의 선택 | 이유 |
| --------- | --------- | ----------- | ---- |
| 글 | 댓글 | **함께 삭제** | 글이 없으면 댓글은 의미가 없다 |
| 회원 | 글 · 댓글 | **삭제 막기** | 남이 볼 글, 남이 단 댓글이 사라지면 안 된다 |

### 코드 돋보기 : 주인과 cascade

글 ↔ 댓글을 **양쪽에서** 연결한다 (양방향).

- `Comment.post` : **외래 키를 가진 쪽 = 주인** → DB 에 저장
- `Post.comments` : 읽기만 → `mappedBy = "post"`
- 댓글 저장은 지금처럼 **주인 쪽에서** (`comment.setPost(post)`)
- `@Data` 를 양쪽에 쓰면 `toString` 이 끝없이 호출된다 → 한쪽에 `@ToString.Exclude`

| "함께 삭제" 를 거는 방법 | 어디에 | 동작 |
| ------------------------ | ------ | ---- |
| **`cascade = CascadeType.REMOVE` (오늘)** | 엔티티 (자바) | 글을 지우면 JPA 가 댓글 DELETE 를 **먼저** 보냄 (로그에 보임) |
| `cascade = CascadeType.ALL` | 엔티티 | 저장 · 삭제 등 모두 함께 |
| `orphanRemoval = true` | 엔티티 | 글의 목록에서 빠진 댓글도 삭제 |
| `ON DELETE CASCADE` | DB 외래 키 | DB 가 직접 지움 (JPA 는 모름) |

## 13. 글 삭제 정리 (단계 5)

`Post.java` 에 추가한다. (import : `java.util.ArrayList`, `java.util.List`, `lombok.EqualsAndHashCode`, `lombok.ToString`)

```java
// 글 1개 → 댓글 여러 개 (1 : N). 글을 지우면 댓글도 함께 지운다
@OneToMany(mappedBy = "post", cascade = CascadeType.REMOVE) // 외래 키는 Comment.post 가 관리
@ToString.Exclude @EqualsAndHashCode.Exclude // 글 → 댓글 → 글 … 무한 반복 방지
private List<Comment> comments = new ArrayList<>();
```

그다음 `list.html` 의 댓글 수 **주석을 푼다** (`<!--/*` 줄과 `*/-->` 줄 삭제). **반드시 위 코드 다음에** —
순서가 바뀌면 `Property or field 'comments' cannot be found` 로 목록이 500 이 된다.

```html
<span th:if="${post.comments.size() > 0}" class="comment-count" th:text="|[${post.comments.size()}]|">[3]</span>
```

| 구분 | `@ManyToOne` (단계 3) | `@OneToMany` (오늘) |
| ---- | --------------------- | ------------------- |
| 위치 | `Comment.post` | `Post.comments` |
| 외래 키 | 있음 (`post_id`) = **주인** | 없음 → `mappedBy` |
| 쓰는 곳 | 댓글 저장 | 함께 삭제, 목록의 댓글 수 |

### 글 삭제 테스트

| # | 계정 | 하는 일 | 기대 결과 | 확인 |
| - | ---- | ------- | --------- | ---- |
| 1 | 로그인 안 함 | 게시판 목록 | 댓글 달린 글 옆 [댓글 수] | ✅ |
| 2 | student1 | 댓글 달린 내 글 삭제 | "글이 삭제되었습니다." | ✅ |
| 3 | - | DB 확인 | 그 글의 댓글도 없음 | ✅ `count(*) = 0` |
| 4 | writer10 (새로 가입) | 아무 글에 댓글 1개 | 댓글 등록 | ✅ |
| 5 | admin | 회원 관리에서 writer10 삭제 | **어? 이번엔 500 오류!** | (단계 6 에서 해결) |

**제목 옆 댓글 수**

![댓글 수](docs/images/week10-comment-count.png)

2번을 할 때 터미널 로그 — **댓글을 먼저** 지우고 글을 지운다.

```
Hibernate: delete from comments where id=?   ← 댓글 먼저 (cascade)
Hibernate: delete from comments where id=?
Hibernate: delete from posts where id=?      ← 그다음 글
```

→ 회원은 함께 지우면 안 된다. **500 대신 안내 메시지로 막아 보자.**

## 14. 회원 삭제 정리 (단계 6)

### ① 리포지토리 — PostRepository, CommentRepository 에 각각 추가

```java
boolean existsByAuthor(Member author); // 이 회원이 쓴 글이 있는지   (PostRepository)
boolean existsByAuthor(Member author); // 이 회원이 쓴 댓글이 있는지 (CommentRepository)
```

| 메서드 | 돌려주는 값 | SQL 이 하는 일 | 이럴 때 |
| ------ | ----------- | -------------- | ------- |
| `findByAuthor(member)` | `List<Post>` | 해당 글을 모두 꺼낸다 | 목록이 필요할 때 |
| `countByAuthor(member)` | `long` | 개수를 끝까지 센다 | 개수가 필요할 때 |
| **`existsByAuthor(member)`** | `boolean` | **1개만 찾으면 멈춘다** (`limit 1`) | "있나 없나" 만 궁금할 때 |

실제 로그 : `select p1_0.id from posts p1_0 where p1_0.member_id=? limit ?`

### ② 서비스 — MemberService

```java
@Autowired // ① 필드 추가 (passwordEncoder 아래)
private PostRepository postRepository;
@Autowired
private CommentRepository commentRepository;

public void deleteMember(Long id) { // 회원 삭제
    Member member = memberRepository.findById(id)
            .orElseThrow(() -> new IllegalArgumentException("회원이 존재하지 않습니다."));
    checkNotSelf(member); // 6주차 연습문제 ① : 관리자 본인 보호
    if (postRepository.existsByAuthor(member) || commentRepository.existsByAuthor(member)) {  // ② 추가
        throw new IllegalArgumentException("작성한 글이나 댓글이 있는 회원은 삭제할 수 없습니다.");
    }
    memberRepository.delete(member); // DELETE
}
```

> **검사 → 통과해야 삭제** : DB 가 거부하기 전에 서비스가 먼저 확인한다.

### 회원 삭제 테스트 — writer10 다시 삭제

| 호출하는 곳 | 수정 전 | 수정 후 | 확인 |
| ----------- | ------- | ------- | ---- |
| 회원 관리 화면 (6주차) | 500 오류 화면 | **빨간 안내 메시지** | ✅ |
| 관리자 API (7주차) | 500 | **400 + `{"error"}`** | ✅ |
| 글 · 댓글 없는 회원 | 삭제됨 | 삭제됨 (그대로) | — |

```
DELETE /api/admin/members/4  (admin)
400  {"error":"작성한 글이나 댓글이 있는 회원은 삭제할 수 없습니다."}
```

![회원 삭제 막기](docs/images/week10-member-delete-block.png)

**왜 500 → 400 이 되었나?** 같은 서비스를 쓰므로 **화면과 API 가 한 번에** 해결된다.

| 구분 | 수정 전 | 수정 후 |
| ---- | ------- | ------- |
| 누가 먼저 거부? | DB (외래 키) | **서비스** (`existsByAuthor`) |
| 예외 | DB 오류 → 스프링이 모르는 오류 | `IllegalArgumentException` |
| 상태 코드 | 500 = 서버 잘못 | **400 = 요청 잘못** (7주차 예외 처리) |

## 15. 코드 돋보기 : N+1 문제

목록 1페이지를 열 때 **글마다 "댓글 수"** 를 그리면?

| 무엇을 | SQL | 횟수 |
| ------ | --- | ---- |
| 글 10개 | `select ... from posts limit ?,?` | 1 |
| 전체 개수 | `select count(...) from posts` | 1 |
| **글마다 댓글 수** | `select ... from comments where post_id=?` | **10** |
| 작성자 이름 | `select ... from member where id=?` | 1 (모두 admin) |

- 글 N개 → 댓글 SQL N번 더 = **N+1**
- 원인 : **LAZY** 인 `comments` 를 화면이 글마다 `size()` 로 불러서
- 한 페이지 100줄이면 100번

| 해결 방법 (이름만) | 생각 |
| ------------------ | ---- |
| fetch join | 글과 댓글을 한 번에 |
| `@BatchSize` | `post_id IN (...)` 으로 묶어서 |
| 댓글 수 컬럼 | 숫자를 저장해 두고 그대로 |

## 16. 전체 테스트 & 오류 해결

처음부터 다시 : 페이지 이동 → 검색 → 댓글 쓰기 · 삭제 → 댓글 달린 글 삭제 → 회원 삭제

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| 페이지 번호가 안 보임 | 컨트롤러에서 `page` 를 안 넘김 (단계 1) |
| 2페이지를 누르면 같은 글 | page 는 0 부터 — `PageRequest.of(page, ...)` 확인 |
| 검색 2페이지에서 전체 글이 나옴 | 컨트롤러에서 `keyword` 를 안 넘김 (단계 2) |
| 서버가 안 켜짐 : `Could not resolve root entity 'posts'` | **JPQL 은 엔티티 이름** (`posts` 가 아니라 `Post`) |
| 댓글 영역이 안 보임 | `detail()` 에서 `comments` 를 안 넘김 (단계 3) |
| 댓글 등록 시 403 | 폼에 `th:action` 대신 `action` → CSRF (5주차) |
| 댓글 달린 글 삭제 시 500 | `cascade = CascadeType.REMOVE` 누락 (단계 5) |
| 목록 500 : `Property or field 'comments' cannot be found` | `@OneToMany` 를 넣기 전에 list.html 주석을 풀었다 (단계 5 순서) |
| 회원 삭제 시 500 | `existsByAuthor` 검사 누락 (단계 6) |

> 팁 : **테스트 글 SQL 은 깃에 올리지 않아도 된다.** 제공 파일로 누구나 다시 만들 수 있다.

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| 페이징 | `Pageable`(요청) → `Page`(결과), `PageRequest.of(페이지, 개수, 정렬)`, **0 부터** |
| 페이징 SQL | `limit ?,?` + `count` 2번, OFFSET 은 뒤 페이지일수록 느림 |
| Page vs Slice | count 있음(페이지 번호) vs 없음(더보기·무한 스크롤) |
| JPQL | `@Query` 로 **엔티티·필드 이름**으로 쿼리, `:keyword` + `@Param` |
| `@RequestParam` | `defaultValue`(int), `required = false`(없어도 됨), 기본은 필수(400) |
| 무상태(HTTP) | 검색어를 페이지 링크에 **다시 붙여야** 검색이 이어진다 |
| 파라미터 바인딩 | 검색어는 값으로 따로 전달 → **SQL 인젝션 방지** |
| 댓글 | 외래 키 2개(`post_id`, `member_id`), 주소도 `/board/{postId}/comments` |
| LAZY | 쓸 때 꺼낸다, `@ManyToOne` 기본은 EAGER → 직접 LAZY |
| PRG | POST → Redirect → GET, 새로고침해도 중복 등록 없음 |
| 참조 무결성 | 가리키는 데이터가 있으면 DB 가 삭제 거부 |
| 글 → 댓글 | **함께 삭제** : `@OneToMany(mappedBy, cascade = REMOVE)` |
| 회원 → 글·댓글 | **삭제 막기** : `existsByAuthor` → 500 이 아니라 400 |
| N+1 | LAZY 컬렉션을 글마다 부르면 SQL N번 더 |

---

# 10주차 과제

## 문제 — 게시판 개선하기 (내가 쓴 글 페이징 & 작성자로 검색)

### ① 내가 쓴 글 페이징

- 9주차 연습문제 **"내가 쓴 글"** 에도 페이징
- `GET /board/my?page=0` → 내 글 10개씩 + 페이지 번호
- 힌트 : 리포지토리 `findByAuthor_Username(String username, Pageable pageable)`
- 힌트 : 컨트롤러가 `page`, **`pageUrl`(`/board/my`)** 을 넘기면 페이지 링크가 바뀐다

| # | 하는 일 | 기대 결과 |
| - | ------- | --------- |
| 1 | admin 로그인 → 내가 쓴 글 | 10개씩, 링크가 `/board/my?page=1` |
| 2 | 로그인 안 하고 `/board/my` | 로그인 화면 |

### ② 작성자로 검색

- 검색 범위 선택 : **제목+내용 / 작성자**
- 힌트 : JPQL `p.author.name LIKE %:name%` (글 → 작성자 → 이름)
- 힌트 : 컨트롤러가 **`type`** 을 넘기면 화면에 선택 상자가 나타난다

| # | 하는 일 | 기대 결과 |
| - | ------- | --------- |
| 1 | 작성자 선택 + "홍길" 검색 | 홍길동의 글만 |
| 2 | 작성자 검색 결과 2페이지 | 주소에 `type=writer` 유지 |

## 풀이 순서

### 1단계. 내가 쓴 글을 Page 로 — PostRepository

9주차에 만든 `List` 메서드를 **Pageable 을 받는 메서드로 바꾼다.**
**메서드 이름 조회도 마지막에 `Pageable` 만 더하면 `Page` 가 된다.**

```java
// 9주차 (전)
List<Post> findByAuthor_UsernameOrderByIdDesc(String username);

// 10주차 연습문제 ① (후) — 정렬은 Pageable 이 맡으므로 OrderByIdDesc 를 뺀다
Page<Post> findByAuthor_Username(String username, Pageable pageable);
```

| 바뀐 것 | 이유 |
| ------- | ---- |
| 반환형 `List` → **`Page`** | 페이지 정보(전체 개수, 페이지 수)까지 받기 위해 |
| `OrderByIdDesc` 삭제 | 정렬은 `PageRequest.of(..., Sort.by(DESC, "id"))` 가 한다 |
| 매개변수 `Pageable` 추가 | `LIMIT · OFFSET · count` 를 스프링이 붙여 준다 |

실제 로그 : `... where a1_0.username=? order by p1_0.id desc limit ?` + `select count(p1_0.id) ... where a1_0.username=?`

### 2단계. 서비스 — findMyPage()

`findPage()` 와 같은 `PageRequest` 를 만들어 넘긴다.

```java
// [9주차 연습문제 ② → 10주차 연습문제 ①] 내가 쓴 글 : 10개씩, 최신 글이 위로
public Page<Post> findMyPage(String username, int page) {
    PageRequest pageable = PageRequest.of(Math.max(page, 0), PAGE_SIZE, Sort.by(Sort.Direction.DESC, "id"));
    return postRepository.findByAuthor_Username(username, pageable);
}
```

### 3단계. 컨트롤러 — /board/my 에 page, pageUrl 넘기기

```java
@GetMapping("/my") // 내가 쓴 글 : GET /board/my?page=0 (로그인 필요)
public String myPosts(@RequestParam(defaultValue = "0") int page, Principal principal, Model model) {
    Page<Post> posts = postService.findMyPage(principal.getName(), page);
    model.addAttribute("posts", posts.getContent());
    model.addAttribute("page", posts);
    model.addAttribute("pageUrl", "/board/my"); // 페이지 링크를 /board/my?page=… 로 바꾼다
    model.addAttribute("listTitle", "내가 쓴 글"); // 목록 화면 재사용, 제목만 변경
    return "board/list";
}
```

제공 화면은 `pageUrl` 이 없으면 `/board`, 있으면 그 주소로 페이지 링크를 만든다.

```html
<nav th:with="url=${pageUrl ?: '/board'}, ...">
    <a class="page-link" th:href="@{${url}(page=${i},keyword=${keyword},type=${type})}" th:text="${i + 1}">1</a>
```

> `?:` (엘비스 연산자) = 앞의 값이 **null 이면** 뒤의 값.
> `pageUrl` 을 안 넘기면 내가 쓴 글 2페이지를 눌렀을 때 **전체 글의 2페이지**로 가 버린다.

**실행 결과** — admin 로그인 → 내가 쓴 글 : 전체 105개, "1 / 11 페이지", 2 의 링크가 `/board/my?page=1`

![내가 쓴 글 페이징](docs/images/week10-my-page.png)

### 4단계. 작성자 검색 JPQL — PostRepository

```java
// [10주차 연습문제 ②] 작성자 이름으로 검색 (글 → 작성자 → 이름, posts JOIN member)
@Query("SELECT p FROM Post p WHERE p.author.name LIKE %:name%")
Page<Post> searchByWriter(@Param("name") String name, Pageable pageable);
```

`p.author.name` 처럼 **점(.)으로 객체를 따라가면** JPA 가 알아서 JOIN 을 붙인다. 실제 로그 :

```
select ... from posts p1_0 join member a1_0 on a1_0.id=p1_0.member_id
       where a1_0.name like replace(?,'\\','\\\\') order by p1_0.id desc limit ?
```

| 검색 범위 | JPQL 조건 | SQL 로 바꾸면 |
| --------- | --------- | ------------- |
| 제목+내용 (단계 2) | `p.title LIKE ... OR p.content LIKE ...` | posts 테이블만 |
| **작성자 (연습 ②)** | `p.author.name LIKE ...` | **posts JOIN member (자동)** |

### 5단계. 서비스 — findPage() 에 type 추가

```java
// [10주차] 단계 1·2 : 페이지 목록 + 검색 (검색어가 없으면 전체)
// [10주차 연습문제 ②] type = "writer" 면 작성자 이름으로 검색
public Page<Post> findPage(String type, String keyword, int page) {
    PageRequest pageable = PageRequest.of(Math.max(page, 0), PAGE_SIZE, Sort.by(Sort.Direction.DESC, "id"));
    if (keyword == null || keyword.isBlank()) {
        return postRepository.findAll(pageable);
    }
    if ("writer".equals(type)) {
        return postRepository.searchByWriter(keyword.trim(), pageable);
    }
    return postRepository.search(keyword.trim(), pageable); // 검색 결과도 10개씩
}
```

> `"writer".equals(type)` 처럼 **상수를 앞에** 쓰면 `type` 이 null 이어도 `NullPointerException` 이 나지 않는다.

### 6단계. 컨트롤러 — type 받고 넘기기

```java
@GetMapping // 목록 : GET /board?page=0&keyword=스프링&type=all (누구나)
public String list(@RequestParam(defaultValue = "0") int page,
                   @RequestParam(required = false) String keyword,
                   @RequestParam(defaultValue = "all") String type, Model model) {
    Page<Post> posts = postService.findPage(type, keyword, page);
    model.addAttribute("posts", posts.getContent()); // 이번 페이지의 글 목록
    model.addAttribute("page", posts);               // 페이지 정보 → 화면에 번호가 생긴다
    model.addAttribute("keyword", keyword); // 검색창에 검색어 유지, 페이지 링크에도 붙인다
    model.addAttribute("type", type);       // [10주차 연습문제 ②] 검색 범위 선택 상자
    return "board/list";
}
```

- `type` 을 넘기는 순간 제공 화면에 **"제목+내용 / 작성자" 선택 상자**가 나타난다 (`th:if="${type != null}"`)
- 페이지 링크에도 `type=${type}` 이 붙어서 **2페이지에서도 작성자 검색이 유지**된다

**실행 결과** — 작성자 + "홍길" 검색 → 홍길동의 글만

![작성자로 검색](docs/images/week10-search-writer.png)

작성자 + "관리" 검색(105개) → 2 클릭 → 주소 `/board?page=1&keyword=관리&type=writer` (type 유지)

## 결과 정리

| # | 하는 일 | 기대 결과 | 확인 |
| - | ------- | --------- | ---- |
| ① | admin 로그인 → 내가 쓴 글 | 10개씩, 링크가 `/board/my?page=1` | ✅ 전체 105개, 1 / 11 페이지 |
| ① | 로그인 안 하고 `/board/my` | 로그인 화면 | ✅ |
| ② | 작성자 선택 + "홍길" 검색 | 홍길동의 글만 | ✅ |
| ② | 작성자 검색 결과 2페이지 | 주소에 `type=writer` 유지 | ✅ |

### 게시판 주소 전체 (10주차 기준)

| 메서드 | 주소 | 권한 | 하는 일 |
| ------ | ---- | ---- | ------- |
| GET | `/board?page=&keyword=&type=` | 누구나 | 목록 + 페이징 + 검색 |
| GET | `/board/{id}` | 누구나 | 상세 + 댓글 목록 |
| GET | `/board/my?page=` | 로그인 | 내가 쓴 글 (페이징) |
| GET · POST | `/board/write` | 로그인 | 글쓰기 |
| GET · POST | `/board/{id}/edit` | 본인만 | 수정 |
| POST | `/board/{id}/delete` | 본인 또는 관리자 | 삭제 (댓글도 함께) |
| POST | `/board/{postId}/comments` | 로그인 | 댓글 쓰기 |
| POST | `/board/{postId}/comments/{id}/delete` | 본인 또는 관리자 | 댓글 삭제 |

### 추가 · 수정한 파일

| 구분 | 파일 | 핵심 |
| ---- | ---- | ---- |
| 단계 0 | `templates/board/list.html`, `detail.html`, `static/css/board.css` | 제공 화면 (페이지 번호 · 검색 · 댓글) |
| 단계 1·2 | `model/service/PostService.java` | `PAGE_SIZE`, `findPage()` |
| 단계 1·2 | `controller/BoardController.java` | `page`, `keyword` 넘기기 |
| 단계 2 | `model/repository/PostRepository.java` | `@Query search()` |
| 단계 3·4 | `model/domain/Comment.java` (신규) | 외래 키 2개 |
| 단계 3·4 | `model/repository/CommentRepository.java` (신규) | `findByPostOrderByIdAsc` |
| 단계 3·4 | `model/service/CommentService.java` (신규) | 쓰기 · 삭제 · 본인 확인 |
| 단계 3·4 | `controller/CommentController.java` (신규) | `/board/{postId}/comments` |
| 단계 5 | `model/domain/Post.java` | `@OneToMany(cascade = REMOVE)` |
| 단계 6 | `MemberService.java`, `PostRepository`, `CommentRepository` | `existsByAuthor` 로 회원 삭제 막기 |
| ① | `PostRepository.findByAuthor_Username(…, Pageable)`, `PostService.findMyPage()`, `BoardController.myPosts()` | 내가 쓴 글 페이징 + `pageUrl` |
| ② | `PostRepository.searchByWriter()`, `PostService.findPage(type, …)`, `BoardController.list()` | 작성자 검색 + `type` |

이 과제로 확인한 것은 **메서드 이름 조회든 JPQL 이든 마지막에 `Pageable` 만 더하면 페이징이 된다는 점**,
그리고 **`p.author.name` 처럼 객체를 따라가면 JOIN 을 직접 쓰지 않아도 된다는 점**이다.

---

# 11주차 수업 내용

11주차는 **지난주 게시판을 "특강·스터디 모집글" 로 키우는 것**이 목표다.
모집글에 **포스터 이미지**를 올리고, 마음에 드는 모집글을 **신청 바구니**에 담았다가 **한 번에 신청 확정**한다.
이때 "일부만 신청되는" 문제를 직접 만나고, **트랜잭션(`@Transactional`)** 으로 해결한다.

| 주차 | 신청기에 더해지는 것 |
| ---- | -------------------- |
| 9 · 10주차 | 게시판 CRUD, 페이징, 검색, 댓글 |
| **11주차 (오늘)** | **모집글 + 포스터 + 신청 바구니 + 신청 확정** |
| 12주차 | 남은 자리 실시간 알림 (WebSocket) |
| 13주차 | 마지막 1자리 동시 신청 (동시성, 선착순) |
| 14주차 | 확정 메일, 오래된 바구니 비우기 (스케줄링) |

## 1. 웹 트렌드 — 파일 업로드 · 장바구니 · 트랜잭션

### 파일 업로드

글자뿐 아니라 **이미지 · 파일**도 올린다. (프로필 사진, 중고 거래 사진, 과제 제출, 포스터)
대신 파일은 글자보다 **크고 위험하다.**

- 큰 파일 → 저장 비용(공간 · 시간)을 잡아먹는다
- 다양한 악성 파일 → 해킹에 악용
- 그래서 추가 설정이 필요하다 : **크기 제한 · 형식 검사 · 이름 바꾸기**

| 저장 위치 | 예 | 장점 | 단점 |
| --------- | -- | ---- | ---- |
| **서버 폴더 (오늘)** | 작은 사이트, 학교 과제 | 바로 구현 | 서버를 여러 대로 늘리면 파일이 흩어짐 |
| DB 에 통째로 (BLOB) | 작은 첨부 파일 | 글과 함께 백업 | DB 가 무거워진다 |
| 클라우드 저장소 (Amazon S3) | 인스타그램, 쇼핑몰 | 용량 걱정 없음, 빠른 전송(CDN) | 비용, 설정 |

### 장바구니 · 수강신청

쇼핑몰 장바구니, 대학 **수강신청 장바구니**와 같은 기능이다.

- 로그인 전 : 브라우저 · 세션에 보관
- 로그인 후 : DB 에 보관 → 휴대폰 · PC 어디서나 같은 장바구니
- **담을 때는 자리가 있었는데, 확정할 때는?** → 그사이 다른 사람이 신청했을 수 있다 → **확정 순간 다시 확인**

| 보관 위치 | 언제 사라지나 | 다른 기기에서 | 쓰는 곳 |
| --------- | ------------- | ------------- | ------- |
| 쿠키 · 브라우저 저장소 | 사용자가 지울 때 | 안 보임 | 비로그인 장바구니 |
| **세션 (오늘)** | 로그아웃 · 30분 동안 요청 없을 때 | 안 보임 | 잠깐 담아 두는 바구니 |
| DB | 사용자가 뺄 때 | 보임 | 대형 쇼핑몰, 수강신청 |

### 트랜잭션

대표적인 예는 **계좌 이체 = 출금 + 입금** 이다. 출금만 되고 입금이 실패하면? → **돈이 사라진다.**
그래서 **둘 다 성공하거나, 둘 다 없던 일로** 해야 한다. 이 **"한 묶음"** 을 **트랜잭션**이라고 한다.

| 서비스 | 한 묶음으로 처리할 작업 | 하나라도 실패하면 |
| ------ | ----------------------- | ----------------- |
| 은행 이체 | 내 계좌 출금 + 상대 계좌 입금 | 출금도 취소 |
| 쇼핑몰 결제 | 주문 저장 + 재고 차감 + 포인트 사용 | 주문 전체 취소 |
| 공연 예매 | 좌석 2장 확보 + 결제 | 1장만 잡히지 않는다 |
| **우리 신청기 (오늘)** | **바구니의 모집글 3개 신청** | **3개 모두 취소** |

> 오늘의 묶음 : **신청 확정** = (신청 내역 저장 + 남은 자리 줄이기) × 바구니의 모집글 수

## 2. 오늘의 실습 순서

```
단계 0        단계 1          단계 2            단계 3           단계 4             단계 5
제공 코드 → 모집글       →  포스터 업로드  →  신청 바구니  →  신청 확정       →  @Transactional
복사         (정원,           ⚠ 사진이          (세션)           ⚠ 일부만            로 해결
             남은 자리)        안 올라간다                         신청된다
```

⚠ = **일부러 만나는 문제** → 그 자리에서 원인을 알고 고친다. 마무리는 **전체 테스트 → GIT**.

## 3. 제공 코드와 컨트롤러의 약속 (단계 0)

`11주차_제공코드` 폴더의 파일을 복사한다.

| 파일 | 하는 일 |
| ---- | ------- |
| `model/service/FileStore.java` | 업로드 파일 저장 (확장자 · 내용 검사, UUID 이름) |
| `templates/cart.html` | 신청 바구니 + 내 신청 내역 |
| `templates/error/413.html` | 파일이 너무 클 때 화면 |
| `static/css/board.css` | 모집 표시 · 포스터 · 바구니 디자인 |
| `templates/board/` 화면 3개 | 목록 · 상세 · 글쓰기 (**단계 1 에서 덮어쓴다**) |
| `테스트이미지/`, `11주차_신청테스트.sql` | 실습용 (깃에는 올리지 않는다) |

> `templates/board/` 화면 3개는 **Post 에 정원 필드가 생긴 다음에** 덮어써야 한다.
> 먼저 덮어쓰면 화면이 `post.recruit` 를 찾지 못해 목록이 500 이 된다.

| 화면 | 주소 | 컨트롤러가 넘겨줄 값 | 언제 |
| ---- | ---- | -------------------- | ---- |
| `board/list` · `detail` | `GET /board`, `/board/{id}` | Post 의 `capacity`, `appliedCount`, `posterFile` | 단계 1 |
| `board/form` | `POST /board/write` | PostForm 의 `capacity`, `poster` | 단계 1 · 2 |
| `cart.html` | `GET /cart` | **`cartPosts`** (담은 모집글) | 단계 3 |
| | | **`enrollments`** (내 신청 내역), `message` / `error` | 단계 4 |

> 제공 화면은 컨트롤러가 값을 넘겨줄 때만 그 영역을 보여 준다 (예 : `enrollments` 가 없으면 "내 신청 내역" 카드가 안 보인다).
> 그래서 단계마다 덮어쓰지 않아도, 컨트롤러를 완성해 가면 화면이 하나씩 살아난다.

## 4. 게시글 → 모집글

**새 테이블을 만들지 않고 `Post` 를 확장**한다.

- **정원이 있으면 모집글, 없으면(null) 일반 글**
- 목록 · 검색 · 댓글을 **그대로** 쓴다
- **남은 자리는 저장하지 않고 계산**해서 보여 준다 : `남은 자리 = 정원 - 신청 인원`

| 칸 (같은 posts 테이블) | 일반 글 | 모집글 | 타입 |
| ---------------------- | ------- | ------ | ---- |
| title, content, author … | 있음 | 있음 | (9주차) |
| `capacity` 정원 | **null** | 5 | `Integer` (null 가능) |
| `applied_count` 신청 인원 | 0 | 0 → 신청마다 +1 | `int` (기본 0) |
| `poster_file` 포스터 | null | `3f84…c2.png` | `String` (**파일 이름만**) |

## 5. 모집글 (단계 1)

### ① 엔티티 — Post.java

기존 `Post.java` 의 맨 아래(댓글 목록 다음)에 추가한다.

```java
private List<Comment> comments = new ArrayList<>();
// [11주차] 단계 1 : 모집글 (정원이 있으면 모집글, null 이면 일반 글)
private Integer capacity; // 정원 (모집 인원)
@Column(nullable = false) // 신청한 인원 (신청 확정마다 1 증가)
private int appliedCount = 0;
private String posterFile; // 포스터 이미지 : uploads/ 에 저장된 파일 이름 (단계 2)
public boolean isRecruit() { return capacity != null; }                         // 모집글인가
public boolean isFull() { return isRecruit() && appliedCount >= capacity; }     // 마감인가
public int getRemaining() { return isRecruit() ? capacity - appliedCount : 0; } // 남은 자리
```

> **정원은 왜 `Integer`, 신청 인원은 왜 `int` 인가?** `int` 는 null 이 될 수 없다.
> 정원은 "없음(= 일반 글)" 을 표현해야 하므로 `Integer`, 신청 인원은 항상 숫자이므로 `int`.

**Thymeleaf(정확히는 SpEL)의 규칙** — 화면에 쓴 이름 앞에 `get` 이나 `is` 를 붙인 메서드를 찾아 호출한다.
그래서 **필드 · DB 칸이 없어도** 메서드만 있으면 화면에서 쓸 수 있다.

| 화면에 쓰는 이름 | 호출되는 메서드 | 필드 | DB 칸 | 값을 만드는 방법 |
| ---------------- | --------------- | ---- | ----- | ---------------- |
| `${post.recruit}` | `isRecruit()` | X | X | `capacity != null` (먼저 비교) |
| `${post.full}` | `isFull()` | X | X | `appliedCount >= capacity` |
| `${post.remaining}` | `getRemaining()` | X | X | `capacity − appliedCount` |

> `isFull()` 에서 `isRecruit() &&` 를 **먼저** 검사하는 이유 : 일반 글은 `capacity` 가 null 이라
> `appliedCount >= capacity` 를 바로 계산하면 `NullPointerException` 이 난다. `&&` 는 앞이 false 면 뒤를 실행하지 않는다.

### ② 화면 덮어쓰기 · 재시작

제공 `templates/board/` 화면 3개(list · detail · form)를 덮어쓰고 재시작 → 터미널에서 **칸 추가**를 확인한다.

```
Hibernate: alter table posts add column applied_count integer not null
Hibernate: alter table posts add column capacity integer
Hibernate: alter table posts add column poster_file varchar(255)
```

- 기존 글 108개 → `capacity = null` (일반 글), `applied_count = 0` (MySQL 이 숫자 칸의 빈 값을 0 으로 채운다)
- 글쓰기 화면 아래에 **"특강·스터디 모집" 칸**이 생긴다 → 아직 `PostForm` 에 `capacity` 가 없어서 **저장은 안 된다**
- 참고 : `ddl-auto=update` 는 개발용 설정이다 (운영 서버에서는 켜지 않는다)

| 화면 | 바뀐 곳 |
| ---- | ------- |
| 목록 | 제목 앞 **모집 0/5** · **마감** |
| 상세 | 포스터, 정원 · 신청 · 남은 자리, 진행 막대, **바구니 담기** |
| 글쓰기 | 모집 인원 칸, 포스터 파일 칸 |

→ 모집 인원을 넣어도 일반 글로 저장된다. **연결하자.**

### ③ 폼 · 서비스 — PostForm, PostService

`PostForm.java` 에 추가한다.

```java
// [11주차] 단계 1 : 모집 인원 (input name="capacity", 비우면 null = 일반 글)
private Integer capacity;
```

`PostService.java` 두 곳에 추가한다.

```java
// ① write() 안 : 작성 시간 다음 줄
post.setCreatedAt(LocalDateTime.now());
post.setCapacity(form.getCapacity()); // [11주차] 단계 1 : 정원 (비우면 null = 일반 글)

// ② validate() 맨 위
private void validate(PostForm form) {
    // [11주차] 단계 1 : 모집 인원은 1~100명
    if (form.getCapacity() != null && (form.getCapacity() < 1 || form.getCapacity() > 100)) {
        throw new IllegalArgumentException("모집 인원은 1~100명으로 입력하세요.");
    }
    ...
```

> 화면의 `<input type="number" min="1" max="100">` 은 **안내일 뿐**이다 (개발자 도구로 지울 수 있다).
> 진짜 검사는 서버(서비스)가 한다 — 9주차 "화면 = 1차 안내, 진짜 검사는 서비스" 와 같은 원칙.

**글쓰기 화면 — 특강·스터디 모집 칸**

![글쓰기 모집 칸](docs/images/week11-form.png)

### 모집글 테스트

| # | 계정 | 하는 일 | 기대 결과 | 확인 |
| - | ---- | ------- | --------- | ---- |
| 1 | admin | 모집 인원 5 로 글쓰기 | 정원 5 · 신청 0 · 남은 자리 5 | ✅ |
| 2 | - | 게시판 목록 | 제목 앞 **모집 0/5** | ✅ |
| 3 | admin | 모집 인원을 비우고 글쓰기 | 일반 글 | ✅ 배지 없음 |
| 4 | admin | 모집 인원 0 또는 101 | "모집 인원은 1~100명으로 입력하세요." | ✅ 서버가 막는다 |
| 5 | - | 검색 · 페이지 · 댓글 | 그대로 동작 | ✅ |

> 상세의 **바구니 담기** 버튼은 아직 404 → 단계 3 에서 만든다.

→ 모집글에 **포스터 이미지**를 붙이자.

## 6. 파일 업로드 개념 — multipart 와 MultipartFile

- 지금까지 form 은 **글자만** 전송했다
- 파일 업로드는 form 에 **`enctype="multipart/form-data"`** → 글자와 파일을 **조각(part)** 으로 나눠 함께 보낸다
  - 제공 `form.html` 에 이미 있다 (**없으면 파일 이름만** 간다)
- 파일 조각은 **`MultipartFile`** 로 받는다 → `PostForm` 에 `MultipartFile poster` 를 두면 **이름(`name="poster"`)으로 자동 연결**

| MultipartFile 메서드 | 뜻 | 예 |
| -------------------- | -- | -- |
| `isEmpty()` | 파일을 안 골랐나 | 포스터 없는 글 → true |
| `getOriginalFilename()` | 사용자 PC 의 파일 이름 | **믿으면 안 됨** |
| `getContentType()` | 브라우저가 붙인 종류 | `image/png` (**바꿀 수 있음**) |
| `getSize()` · `getInputStream()` | 크기 · 파일 내용 | 29862 바이트 |

## 7. 포스터 업로드 (단계 2)

### ① 폼 · 서비스 — PostForm, PostService

`PostForm.java` 에 추가한다. (import : `org.springframework.web.multipart.MultipartFile`)

```java
// [11주차] 단계 2 : 포스터 이미지 (input type="file" name="poster")
private MultipartFile poster;
```

`PostService.java` 두 곳에 추가한다.

```java
// ① 필드 (memberRepository 아래)
@Autowired // [11주차] 단계 2 : 업로드 파일 저장소 (제공 코드)
private FileStore fileStore;

// ② write() 안 : 정원 다음 줄
post.setCapacity(form.getCapacity());
post.setPosterFile(fileStore.save(form.getPoster())); // [11주차] 단계 2 : 포스터 저장 → 파일 이름 (없으면 null)
```

> **DB 에는 파일 이름만** 저장한다. 파일 자체는 `프로젝트 폴더/uploads/` 에 있다.

### ② 제공 코드 FileStore 살펴보기

`save(MultipartFile)` 의 4단계 — **업로드 보안의 기본 (OWASP 권고)**

```java
String ext = StringUtils.getFilenameExtension(file.getOriginalFilename());
if (ext == null || !ALLOWED.contains(ext.toLowerCase()))          // ① 허용한 확장자만
    throw new IllegalArgumentException("이미지 파일(jpg, png, gif, webp)만 ...");
if (!isImage(in.readNBytes(12)))                                  // ② 파일 앞부분으로 진짜 이미지인지
    throw new IllegalArgumentException("이미지 파일이 아닙니다.");
String storedName = UUID.randomUUID() + "." + ext.toLowerCase();  // ③ 이름은 서버가 새로
Files.copy(in, root.resolve(storedName));                         // ④ uploads/ 에 저장
return storedName;                                                // → DB 에는 이름만
```

| 원칙 | 지키지 않으면 | FileStore |
| ---- | ------------- | --------- |
| ① 확장자 허용 목록 | `.jsp` · `.html` 을 올려 서버 · 브라우저에서 실행 | jpg · png · gif · webp 만 |
| ② 내용 확인 | 이름만 `.png` 인 스크립트 (확장자 · Content-Type 은 바꿀 수 있다) | 첫 바이트 (PNG = `89 50 4E 47`) |
| ③ 이름은 서버가 | 같은 이름 덮어쓰기, `../../` 로 다른 폴더에 쓰기 | UUID (예 : `3f84…c2.png`) |
| ④ 별도 폴더 | 웹 폴더(static)에 두면 바로 노출 · 실행 위험 | `프로젝트/uploads/` |

> **매직 넘버(magic number)** = 파일 종류마다 정해진 첫 몇 바이트. JPG `FF D8 FF`, PNG `89 50 4E 47`, GIF `47 49 46 38`.
> 이름은 마음대로 바꿀 수 있어도 **내용은 속일 수 없다.**

### ③ 이미지 보여 주기 — WebConfig, SecurityConfig

`config` 폴더에 `WebConfig.java` 를 만든다.

```java
@Configuration // [11주차] 단계 2 : 업로드한 파일을 주소로 보여 주는 설정
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/uploads/**")      // 주소 : /uploads/파일이름
                .addResourceLocations("file:uploads/"); // 실제 위치 상대 경로 : 프로젝트 폴더/uploads/
    }
}
```

| 코드 | 뜻 |
| ---- | -- |
| `addResourceHandler("/uploads/**")` | 이 **주소**로 요청이 오면 |
| `addResourceLocations("file:uploads/")` | 이 **폴더**에서 파일을 찾아 보내 준다 (`file:` = 컴퓨터의 폴더, `classpath:` 가 아님) |

기존 `SecurityConfig.java` 의 게시판 줄 아래에 추가한다.

```java
.requestMatchers("/board", "/board/{id:\\d+}").permitAll()
.requestMatchers("/uploads/**").permitAll() // [11주차] 포스터 이미지 : 누구나 (올리기는 글쓰기라서 로그인)
```

### 포스터 테스트

| # | 하는 일 | 기대 결과 | 확인 |
| - | ------- | --------- | ---- |
| 1 | 모집글 + `포스터_스프링스터디.png` | 상세에 포스터, `uploads/` 에 UUID 이름 파일 | ✅ `uploads/1eccecc3-…-ea2ec7e97e7.png` |
| 2 | 로그아웃 후 같은 상세 | 포스터가 보인다 | ✅ `/uploads/…png` → 200 `image/png` |
| 3 | `가짜이미지.png` | "이미지 파일이 아닙니다." | ✅ |
| 4 | 휴대폰 사진 (`큰사진_3MB.jpg`) | **413 파일이 너무 큽니다** | ✅ 413 (아직 기본 1MB) |

**로그아웃 상태에서 본 상세 — 포스터 + 모집 정보**

![포스터 상세](docs/images/week11-detail-poster.png)

**가짜 이미지 → 내용 검사에서 거부**

![가짜 이미지](docs/images/week11-fake-image.png)

**왜 static 이 아니라 uploads 일까?**

| 구분 | static 폴더 | **uploads/ (오늘)** |
| ---- | ----------- | ------------------- |
| 실행 중에 저장하면 | 재시작 전엔 안 보일 수 있음 | 바로 보인다 |
| 배포(jar) 하면 | jar 안이라 쓸 수 없다 | 서버 폴더에 그대로 |
| GitHub | 사용자 사진이 소스와 섞임 | `.gitignore` 로 제외 |

→ 크기 제한을 우리 서비스에 맞게 바꾸자 (**기본 1MB**).

### ④ 업로드 크기 설정 — application.properties

맨 아래에 추가한다.

```properties
# [11주차] 단계 2 : 파일 업로드 크기 (기본값 : 파일 1MB, 요청 전체 10MB)
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=10MB
```

| 설정 | 뜻 | 기본값 | 오늘 |
| ---- | -- | ------ | ---- |
| `max-file-size` | 파일 한 개의 최대 크기 | 1MB | **5MB** |
| `max-request-size` | 요청 전체 (글자 + 파일) | 10MB | 10MB |

- 재시작 → 휴대폰 사진(3MB) 다시 올리기 → **성공** ✅
- 5MB 넘는 파일(`큰사진_7MB.jpg`)은 여전히 **413** ✅
- 제공 `form.html` 은 **고르는 순간** 먼저 막는다 (자바스크립트 `file.size` → 알림창 "포스터는 5MB 까지 올릴 수 있습니다." + 선택 취소)

> ⚠ 크기 제한 **`-1`(무제한) 은 금지** — 수 GB 파일로 디스크 · 메모리를 채우는 **DoS 공격**에 노출될 수 있다.

```javascript
// form.html : 1차 안내 — 5MB 넘는 파일은 보내기 전에 막는다 (진짜 검사는 서버 설정 + FileStore)
poster.addEventListener('change', () => {
    const file = poster.files[0];
    if (file && file.size > 5 * 1024 * 1024) {
        alert('포스터는 5MB 까지 올릴 수 있습니다.');
        poster.value = '';
    }
});
```

**자바스크립트를 우회해서(개발자 도구로 이벤트 제거) 7MB 를 보내면 — 서버가 413 (`templates/error/413.html`)**

![413 화면](docs/images/week11-413.png)

### 코드 돋보기 : 업로드 요청의 실제 모습

크롬이 실제로 보낸 요청 (줄임)

```
POST /board/write HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKit…Sk6h   ← 구분선
Content-Length: 30990

------WebKit…Sk6h
Content-Disposition: form-data; name="_csrf"                  ← CSRF 토큰
S-ntCddhfWNMqcaBicu6aHOl…
------WebKit…Sk6h
Content-Disposition: form-data; name="title"                  ← 글자 조각
스프링 부트 스터디원 모집
   … content, capacity(5) 조각 …
------WebKit…Sk6h
Content-Disposition: form-data; name="poster"; filename="포스터_스프링스터디.png"
Content-Type: image/png                                       ← 파일 조각
\x89PNG\r\n\x1a\n … (29,862 바이트)
------WebKit…Sk6h--                                           ← 끝
```

- **boundary(구분선)** 사이에 조각이 하나씩, 첫 조각이 **CSRF 토큰**
- `filename` · `Content-Type` 은 **보내는 쪽이 적는 글자** → FileStore 가 파일 내용(`89 50 4E 47`)을 직접 확인한다

**크기 제한은 겹으로**

| 어디서 | 무엇으로 | 넘으면 |
| ------ | -------- | ------ |
| ① 브라우저 | form.html 자바스크립트 (`file.size`) | 알림 — **우회 가능, 안내용** |
| ② 스프링 : 파일 1개 | `max-file-size=5MB` | 413 (7MB 사진) |
| ③ 스프링 : 요청 전체 | `max-request-size=10MB` | 413 (합계 10MB 초과) |

## 8. 바구니는 어디에? — 세션

- **세션** (5주차 로그인에서 이미 쓰고 있다)
  - **서버 메모리**에 사용자마다 보관함 1개
  - 브라우저는 **번호표(`JSESSIONID`)** 만 가진다
  - `session.setAttribute("cart", …)` / `session.getAttribute("cart")`
- **바구니에는 모집글 번호만** 담는다 → 남은 자리는 **볼 때마다 DB 에서 새로**

| 데이터 | 저장 위치 | 이유 |
| ------ | --------- | ---- |
| 로그인 정보 | 세션 (5주차) | 로그인한 동안만 |
| **신청 바구니 (오늘)** | **세션** | 확정 전 임시 목록 |
| **신청 내역 (오늘)** | **DB (enrollments)** | 오래 남고, 정원 계산에 쓴다 |
| 남은 자리 | DB 에서 계산 | 다른 사람 신청으로 계속 바뀐다 |

## 9. 신청 바구니 (단계 3)

### ① 서비스 — PostService

`findById()` 위에 추가한다. (import : `java.util.Collection`)

```java
// [11주차] 단계 3 : 바구니에 담긴 글들 (번호 목록으로 한 번에)
public List<Post> findAllById(Collection<Long> ids) {
    return postRepository.findAllById(ids); // SELECT ... WHERE id IN (?, ?, ?)
}
```

| 코드 | 뜻 | 9 · 10주차와 비교 |
| ---- | -- | ----------------- |
| `findAllById(ids)` | `JpaRepository` 에 이미 있다 → 감싸기만 | `findById(id)` 는 1개, 이것은 **여러 개** |
| `Collection<Long>` | Set · List 무엇이든 받는다 | 바구니는 **Set** |
| `HttpSession session` | 컨트롤러 매개변수에 쓰면 **지금 사용자의 세션** | `Principal`(로그인 사용자)과 같은 방식 |

### ② 컨트롤러 — CartController

`controller` 폴더에 `CartController.java` 를 만든다.

```java
@Controller // [11주차] 단계 3 : 신청 바구니 (세션에 모집글 번호를 담아 둔다)
@RequestMapping("/cart")
public class CartController {
    @Autowired
    PostService postService;

    @GetMapping // 바구니 화면 : GET /cart (로그인 필요)
    public String cart(HttpSession session, Model model) {
        model.addAttribute("cartPosts", postService.findAllById(getCart(session))); // 담은 모집글
        return "cart"; // templates/cart.html
    }

    @PostMapping("/{postId}") // 담기 : POST /cart/3
    public String add(@PathVariable Long postId, HttpSession session) {
        Post post = postService.findById(postId); // 없는 글이면 404
        if (!post.isRecruit()) {
            return "redirect:/board/" + postId; // 일반 글은 담지 않는다
        }
        getCart(session).add(postId); // Set : 같은 글을 두 번 담아도 1개
        return "redirect:/cart";
    }

    @PostMapping("/{postId}/remove") // 빼기 : POST /cart/3/remove
    public String remove(@PathVariable Long postId, HttpSession session) {
        getCart(session).remove(postId);
        return "redirect:/cart";
    }

    // 세션에서 바구니 꺼내기 (처음이면 빈 바구니를 만들어 넣는다)
    @SuppressWarnings("unchecked")
    private Set<Long> getCart(HttpSession session) {
        Set<Long> cart = (Set<Long>) session.getAttribute("cart");
        if (cart == null) {
            cart = new LinkedHashSet<>(); // 담은 순서를 지키는 Set
            session.setAttribute("cart", cart);
        }
        return cart;
    }
}
```

| 주소 | 하는 일 | 끝나면 |
| ---- | ------- | ------ |
| `POST /cart/{postId}` | 번호를 Set 에 추가 (일반 글은 거절) | redirect → `/cart` (PRG, 10주차) |
| `POST /cart/{postId}/remove` | 번호를 Set 에서 삭제 | redirect → `/cart` |

> 담기는 **상태를 바꾸는 요청이라 GET 이 아니라 POST** 다 (CSRF 보호 대상).

| 코드 | 뜻 |
| ---- | -- |
| `session.getAttribute("cart")` | 보관함에서 "cart" 꺼내기 → `Object` 로 나온다 |
| `(Set<Long>)` + `@SuppressWarnings` | Set 으로 바꾼다 (경고 숨기기) |
| `session.setAttribute("cart", cart)` | 처음이면 빈 바구니를 넣어 둔다 |
| `LinkedHashSet` | **중복 없음 + 담은 순서 기억** (단계 4 에서 중요) |

> **Set 을 고치기만 해도 반영되는 이유** : 서버 메모리의 세션이 **같은 객체**를 가리키고 있기 때문이다.
> 그래서 `add()` 다음에 `setAttribute()` 를 다시 부르지 않아도 된다.

### 바구니 테스트

| # | 계정 | 하는 일 | 기대 결과 | 확인 |
| - | ---- | ------- | --------- | ---- |
| 1 | student1 | 모집글 상세 → 바구니에 담기 | 바구니 화면에 1개 | ✅ |
| 2 | student1 | 2개 더 담기, 같은 글 한 번 더 | **3개 (중복 없음)**, 목록 배지 3 | ✅ |
| 3 | student1 | 빼기 | 2개 | ✅ |
| 4 | student3 (시크릿 창) | 바구니 열기 | **빈 바구니** (세션이 다름) | ✅ |
| 5 | student1 | 로그아웃 → 로그인 → 바구니 | **빈 바구니** | ✅ |
| 6 | 로그인 안 함 | `/cart` | 로그인 화면 | ✅ |
| - | student1 | 일반 글 담기 (`POST /cart/2`) | 상세로 돌아감, 바구니 그대로 | ✅ |

> **모두 신청 확정** 버튼은 아직 **400** → 단계 4. `/cart/confirm` 의 `confirm` 을 `{postId}` 번호로 읽으려다 실패한다.

**목록 위 바구니 배지 + 모집 표시**

![목록 배지](docs/images/week11-list.png)

**담은 모집글 3개 (같은 글을 두 번 담아도 1개)**

![신청 바구니](docs/images/week11-cart.png)

### 코드 돋보기 : 세션의 실제

개발자 도구 → Application → Cookies

```
브라우저 쿠키   JSESSIONID = D3AD800A…   HttpOnly   만료 : 세션(브라우저 닫으면)
        ↓ 요청마다 자동으로 함께 감
서버 메모리     세션 D3AD800A… → SPRING_SECURITY_CONTEXT   ← 5주차 로그인 정보
                               cart = [214, 215, 216]     ← 오늘 담은 모집글 번호
```

**세션 vs DB 바구니** (실무에서 고르는 기준)

| 구분 | **세션 바구니 (오늘)** | DB 바구니 |
| ---- | ---------------------- | --------- |
| 보관 | 서버 메모리 | 테이블 (`cart_items`) |
| 사라지는 때 | 로그아웃, 30분 동안 요청 없음, **서버 재시작** | 사용자가 뺄 때 |
| 휴대폰 · PC | 따로 | 같은 바구니 |
| 서버 여러 대 | 서버마다 세션이 달라 공유 장치 필요 (Redis 세션 등) | 문제없음 |
| 어울리는 곳 | 짧게 쓰는 임시 목록 | 쇼핑몰 장바구니, 수강신청 |

## 10. 신청 확정의 흐름

모집글 하나마다 할 일 (**실제 DB 에 2번 기록**)

| 순서 | 할 일 | 실패하면 |
| ---- | ----- | -------- |
| ① 검사 | 이미 신청? 마감? (SELECT) | "이미 신청한 …" · "정원이 마감 …" |
| ② 저장 | 신청 내역 INSERT | - |
| ③ 차감 | 신청 인원 + 1 UPDATE | - |

| 테이블 | 무엇 | 외래 키 | 주차 |
| ------ | ---- | ------- | ---- |
| posts | 글 · 모집글 | `member_id` | 9주차 |
| comments | 댓글 | `post_id`, `member_id` | 10주차 |
| **enrollments** | **신청 내역** | **`post_id`, `member_id`** | **11주차** |

- 바구니에 3개(A, B, C)면 → 테이블 2개(enrollments, posts)에 **쓰기 6번**
- **이 6번이 한 묶음이어야 한다.** 5번째에서 실패했는데 앞의 4번이 DB 에 남아 있으면 → **일부만 신청됨**

## 11. 신청 확정 (단계 4)

### ① 신청 엔티티 — Enrollment.java

`domain` 폴더에 만든다.

```java
@Entity // [11주차] 단계 4 : 신청 내역 (회원 1명이 모집글 1개에 신청) : enrollments 테이블
@Table(name = "enrollments")
@Data
public class Enrollment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @ManyToOne(fetch = FetchType.LAZY) // 신청한 회원 (N : 1)
    @JoinColumn(name = "member_id", nullable = false)
    private Member member;
    @ManyToOne(fetch = FetchType.LAZY) // 신청한 모집글 (N : 1)
    @JoinColumn(name = "post_id", nullable = false)
    private Post post;
    @Column(nullable = false) // 신청 시간
    private LocalDateTime createdAt;
}
```

> **`@ManyToOne`** : 신청 내역 **여러 개(Many)** 가 회원 **한 명(One)** 에게 속한다. 한 학생이 여러 모집글에 신청할 수 있다.
> 모양은 10주차 댓글(`Comment`)과 같다 — 외래 키 2개.

재시작 → 터미널 로그

```
create table enrollments (id bigint not null auto_increment, created_at datetime(6) not null,
       member_id bigint not null, post_id bigint not null, primary key (id))
alter table enrollments add constraint ... foreign key (member_id) references member (id)
alter table enrollments add constraint ... foreign key (post_id) references posts (id)
```

### ② 신청 리포지토리 — EnrollmentRepository.java

```java
@Repository // [11주차] 단계 4 : 신청 내역 리포지토리
public interface EnrollmentRepository extends JpaRepository<Enrollment, Long> {
    // 이미 신청했는지 : SELECT ... WHERE member_id = ? AND post_id = ?
    boolean existsByMemberAndPost(Member member, Post post);
    // 내 신청 내역 (최근 신청이 위로) : member → username 으로 찾기
    List<Enrollment> findByMember_UsernameOrderByIdDesc(String username);
}
```

| 메서드 | 만들어지는 SQL | 비슷한 것 |
| ------ | -------------- | --------- |
| `existsByMemberAndPost` | `... WHERE member_id=? AND post_id=?` (있으면 true) | 10주차 `existsByAuthor` |
| `findByMember_UsernameOrderByIdDesc` | `... JOIN member ... WHERE username=? ORDER BY id DESC` | 10주차 `findByAuthor_Username` |

### ③ 신청 서비스 — EnrollmentService.java

**리포지토리 3개**를 함께 쓴다 — 여러 테이블을 한 번에 다루는 일은 **서비스**가 맡는다.

```java
@Service // [11주차] 단계 4 : 신청 서비스
public class EnrollmentService {
    @Autowired
    private EnrollmentRepository enrollmentRepository;
    @Autowired
    private PostRepository postRepository;
    @Autowired
    private MemberRepository memberRepository;

    // 내 신청 내역
    public List<Enrollment> findMine(String username) {
        return enrollmentRepository.findByMember_UsernameOrderByIdDesc(username);
    }

    // 단계 4 : 바구니의 모집글을 한 번에 신청 확정
    public int confirm(String username, Collection<Long> postIds) {
        if (postIds.isEmpty()) {
            throw new IllegalStateException("바구니가 비어 있습니다.");
        }
        Member member = memberRepository.findByUsername(username)
                .orElseThrow(() -> new IllegalStateException("회원이 존재하지 않습니다."));
        for (Long postId : postIds) {
            Post post = postRepository.findById(postId)
                    .orElseThrow(() -> new IllegalStateException("삭제된 모집글이 바구니에 있습니다."));
            if (enrollmentRepository.existsByMemberAndPost(member, post)) {          // ① 검사
                throw new IllegalStateException("이미 신청한 모집글입니다 : " + post.getTitle());
            }
            if (post.isFull()) { // 담을 때는 자리가 있었지만, 그사이 마감됐을 수 있다
                throw new IllegalStateException("정원이 마감되었습니다 : " + post.getTitle());
            }
            Enrollment enrollment = new Enrollment();
            enrollment.setMember(member);
            enrollment.setPost(post);
            enrollment.setCreatedAt(LocalDateTime.now());
            enrollmentRepository.save(enrollment);     // ② INSERT 신청 내역
            post.setAppliedCount(post.getAppliedCount() + 1);
            postRepository.save(post);                 // ③ UPDATE 신청 인원 + 1 (남은 자리 - 1)
        }
        return postIds.size();
    }
}
```

> **세 번째 모집글에서 예외로 멈추면, 앞의 두 개는 어떻게 될까?** → 오늘의 문제
> 코드는 A 검사 → A 저장 → B 검사 → B 저장 → C 검사 순서… C 의 검사에서 멈추면 **A 와 B 는 이미 저장됨.**

### ④ 신청 컨트롤러 — CartController 에 추가

(import : `java.security.Principal`, `RedirectAttributes`, `EnrollmentService`)

```java
@Autowired // ① 필드 (postService 아래)
EnrollmentService enrollmentService; // 단계 4

@GetMapping // ② cart() : Principal 추가 + 내 신청 내역
public String cart(HttpSession session, Principal principal, Model model) {
    model.addAttribute("cartPosts", postService.findAllById(getCart(session))); // 담은 모집글
    model.addAttribute("enrollments", enrollmentService.findMine(principal.getName())); // 단계 4 : 내 신청 내역
    return "cart";
}

@PostMapping("/confirm") // ③ 맨 아래 : 신청 확정 : POST /cart/confirm
public String confirm(HttpSession session, Principal principal, RedirectAttributes redirect) {
    Set<Long> cart = getCart(session);
    try {
        int count = enrollmentService.confirm(principal.getName(), cart);
        cart.clear(); // 성공하면 바구니를 비운다
        redirect.addFlashAttribute("message", count + "개 모집글 신청이 확정되었습니다.");
    } catch (IllegalStateException e) {
        redirect.addFlashAttribute("error", e.getMessage()); // 실패 이유 (바구니는 그대로)
    }
    return "redirect:/cart";
}
```

| redirect 후 값 전달 | 쓴 곳 | 특징 |
| ------------------- | ----- | ---- |
| 주소 파라미터 `?commentError` | 10주차 댓글 | 주소에 보인다, 짧은 표시용 |
| **flash `addFlashAttribute`** | **오늘** | **다음 화면에 딱 한 번**, 새로고침하면 사라짐 |

> `/confirm` 이 `/{postId}` 와 같은 클래스에 있어도 괜찮다 — 스프링은 **글자가 딱 맞는 주소를 먼저** 고른다.

### 신청 테스트 — ⚠ 일부만 신청된다

재시작 → MySQL 확장에서 `11주차_신청테스트.sql` 실행 (A · B 정원 5, C 정원 1)

```sql
-- ① 테스트 모집글 3개 : 관리자(admin) 이름으로 A · B (정원 5), C (정원 1)
INSERT INTO posts (title, content, member_id, created_at, view_count, capacity, applied_count)
SELECT t.title, t.content, m.id, NOW(), 0, t.capacity, 0
FROM member m
JOIN (
    SELECT '[테스트] 모집글 A - 자바 기초 스터디' AS title, '매주 화요일 저녁, 자바 기초 문법을 함께 공부합니다.' AS content, 5 AS capacity
    UNION ALL SELECT '[테스트] 모집글 B - 알고리즘 스터디', '백준 문제를 하루 2개씩 풀고 서로 리뷰합니다.', 5
    UNION ALL SELECT '[테스트] 모집글 C - 현직자 면접 특강 (정원 1명)', '현직 개발자와 1:1 모의 면접. 단 1명만 모집합니다.', 1
) t
WHERE m.username = 'admin';

-- ② 초기화 (단계 5 에서 다시 테스트할 때) : 모든 신청 내역을 지우고 신청 인원을 0 으로
--    아래 두 줄의 주석(--)을 지우고 실행한다.
-- DELETE FROM enrollments WHERE id > 0;
-- UPDATE posts SET applied_count = 0 WHERE id > 0;
```

> `SELECT … FROM member JOIN (…) t` : 관리자의 id 를 몰라도 `username = 'admin'` 으로 찾아서 3줄을 한 번에 넣는다.

| # | 계정 | 하는 일 | 기대 결과 | 확인 |
| - | ---- | ------- | --------- | ---- |
| 1 | student1 | A 담기 → 모두 신청 확정 | "1개 … 확정", A 1/5 | ✅ |
| 2 | student1 | A 다시 담기 → 확정 | "이미 신청 : A" | ✅ |
| 3 | student1 | A 빼기 → B, C 순서로 담기 | 바구니 2개 | ✅ |
| 4 | student3 (시크릿) | C 담기 → 확정 | C 마감 (1/1) | ✅ |
| 5 | student1 | 모두 신청 확정 | "정원이 마감되었습니다 : C" | ✅ |
| 6 | student1 | 내 신청 내역 · B 상세 | **B 는 신청됨 (1/5)** | ⚠ 실패라고 했는데 B 가 들어가 있다 |

**5 ~ 6 : 마감 안내가 떴는데 내 신청 내역에 B 가 있다**

![일부만 신청](docs/images/week11-confirm-partial.png)

**C 를 빼려고 다시 확정하면 → "이미 신청 : B" → 영영 확정할 수 없다**

![영영 확정 불가](docs/images/week11-confirm-stuck.png)

→ **왜 B 는 취소되지 않았을까?**

## 12. 코드 돋보기 : save() 마다 커밋

- 리포지토리의 `save()` 는 **혼자서 트랜잭션을 시작하고 바로 커밋**한다
- 스프링 데이터 JPA 의 CRUD 메서드(`save`, `findById` …)는 **각자 `@Transactional`** 이 붙어 있다

단계 4 실제 로그 (`logging.level.org.springframework.orm.jpa.JpaTransactionManager=DEBUG`, 줄임)

```
Creating new transaction with name [...SimpleJpaRepository.save]       ← ① B 신청 저장
insert into enrollments (created_at,member_id,post_id) values (?,?,?)
Committing JPA transaction on EntityManager                            ← 확정! (되돌릴 수 없음)
Creating new transaction with name [...SimpleJpaRepository.save]       ← ② B 인원 + 1
Committing JPA transaction on EntityManager                            ← 확정!
update posts set applied_count=?, ... where id=?
Creating new transaction with name [...SimpleJpaRepository.findById]   ← ③ C 조회 → 마감 → 예외
```

| 순서 | 작업 | 트랜잭션 | 결과 |
| ---- | ---- | -------- | ---- |
| 1 | B 신청 INSERT | ① 시작 → 커밋 | DB 에 남음 |
| 2 | B 인원 UPDATE | ② 시작 → 커밋 | DB 에 남음 |
| 3 | C 조회 → 마감 → 예외 | ③ (읽기만) | **앞의 커밋은 그대로** |

## 13. 트랜잭션(transaction)

**여러 작업을 하나처럼 묶는다.**

- 끝까지 성공 → **커밋** (모두 확정)
- 중간에 실패 → **롤백** (모두 없던 일)
- 스프링에서는 **`@Transactional` 한 줄** : 메서드 시작 = 트랜잭션 시작, 정상 끝 = 커밋, **예외 = 롤백**

**ACID — 신청 확정으로 보면**

| 약속 | 뜻 | 신청 확정에서 |
| ---- | -- | ------------- |
| **A**tomicity 원자성 | 모두 되거나, 하나도 안 되거나 | **B · C 모두 or 모두 취소 (오늘)** |
| **C**onsistency 일관성 | 규칙이 깨지지 않는다 | 신청 내역 수 = 신청 인원 |
| **I**solation 격리성 | 동시에 해도 끼어들지 않는다 | 마지막 자리 동시 신청 → 13주차 |
| **D**urability 지속성 | 커밋한 것은 사라지지 않는다 | 서버가 꺼져도 남는다 |

## 14. @Transactional 적용 (단계 5)

`EnrollmentService.java` 의 `confirm()` 위에 **한 줄** 추가한다. (import : `org.springframework.transaction.annotation.Transactional`)

```java
// 단계 4 : 바구니의 모집글을 한 번에 신청 확정
@Transactional // 단계 5 : 하나라도 실패하면 모두 취소 (롤백)
public int confirm(String username, Collection<Long> postIds) {
```

`신청테스트.sql` ② 초기화 → 재시작 → 신청 테스트 3~5번 다시

| 확인 (같은 시나리오 : B, C 확정 중 C 마감) | 단계 4 (없음) | **단계 5 (@Transactional)** |
| ------------------------------------------ | ------------- | --------------------------- |
| 화면 안내 | "정원 마감 : C" | 같음 |
| B 신청 내역 | 저장됨 | **없음** |
| B 신청 인원 | 1/5 | **0/5** |
| 바구니 | B, C | B, C (**C 빼고 다시 확정 → 성공**) |

실측 (단계 5) : 확정 실패 직후 DB — `[B] 0/5`, `enrollments` 에 B 신청 **0건** ✅

**마감 안내 + 내 신청 내역에 B 가 없다 (A 만)**

![롤백](docs/images/week11-confirm-rollback.png)

**C 를 빼고 다시 확정 → 성공, 바구니 비움**

![확정 성공](docs/images/week11-confirm-ok.png)

### 코드 돋보기 : 롤백의 실제

단계 5 실제 로그 (줄임)

```
Creating new transaction with name [...EnrollmentService.confirm]
Participating in existing transaction     ← findById(B) : 바깥 트랜잭션에 "참여"
Participating in existing transaction     ← save(B 신청)
insert into enrollments (created_at,member_id,post_id) values (?,?,?)   ← 나가지만 아직 확정 아님
Participating in existing transaction     ← save(B 인원) : UPDATE 는 아직 안 나감
Participating in existing transaction     ← findById(C)
Initiating transaction rollback           ← C 마감 예외 → 롤백
Rolling back JPA transaction on EntityManager   ← B 의 INSERT 도 취소
```

| 로그 | 단계 4 | 단계 5 |
| ---- | ------ | ------ |
| 트랜잭션 이름 | `SimpleJpaRepository.save` (여러 번) | **`EnrollmentService.confirm` (1번)** |
| `save()` 할 때 | Creating new … → Committing | **Participating in existing** |
| 예외가 나면 | 이미 커밋됨 | **Rolling back** |
| `UPDATE posts` | `save()` 즉시 | 커밋 직전에 (롤백이면 안 나감) |

> **Participating(참여)** = `save()` 에 붙은 `@Transactional` 이 "이미 바깥 트랜잭션이 있네?" 하고 **새로 만들지 않고 들어간다**
> (기본 전파 방식 `PROPAGATION_REQUIRED`).

## 15. 코드 돋보기 : 프록시와 함정

스프링은 `EnrollmentService` 앞에 **대리 객체(프록시)** 를 세운다 (10주차 LAZY 의 프록시와 같은 생각).

```
CartController → [프록시 : 트랜잭션 시작] → EnrollmentService.confirm() → [프록시 : 커밋 or 롤백]
```

**실무에서 자주 겪는 함정 4가지**

| 함정 | 예 | 결과 | 해결 |
| ---- | -- | ---- | ---- |
| ① 체크 예외 | `throw new IOException()` | **커밋된다** (기본은 `RuntimeException` · `Error` 만 롤백) | `RuntimeException` 또는 `rollbackFor` |
| ② 예외를 삼킨다 | `confirm()` 안에서 try-catch 후 무시 | 예외가 프록시까지 안 가서 커밋 | **서비스 밖(컨트롤러)에서** 잡는다 |
| ③ 같은 클래스 안 호출 | `this.confirm()` | 프록시를 안 거쳐 **트랜잭션 없음** | 다른 빈에서 호출 |
| ④ 파일은 롤백 안 됨 | DB 실패 후 이미 저장한 포스터 | `uploads` 에 쓰레기 파일 | DB 성공 후 저장 · 실패 시 삭제 |

> 오늘 `confirm()` 이 `IllegalStateException`(**RuntimeException**) 을 던지고, try-catch 를 **컨트롤러**에 둔 이유가 ① ② 다.

## 16. 코드 돋보기 : 변경 감지 (Dirty Checking)

트랜잭션 안에서 꺼낸 엔티티는 **JPA 가 지켜본다** → 값을 바꾸기만 해도 커밋할 때 UPDATE 가 자동으로 나간다.

```java
post.setAppliedCount(post.getAppliedCount() + 1);
postRepository.save(post); // ← @Transactional 안에서는 없어도 UPDATE 가 나간다
```

| 구분 | 트랜잭션 밖 (단계 4) | 트랜잭션 안 (단계 5) |
| ---- | -------------------- | -------------------- |
| `findById()` 로 꺼낸 Post | 꺼내자마자 관리 끝 | **커밋까지 관리** |
| `setAppliedCount()` 만 | DB 그대로 | **커밋 때 UPDATE** |
| `save()` 를 쓰면 | 그때 바로 UPDATE (커밋) | 이미 관리 중 → 커밋 때 한 번 |

- 오늘은 읽기 쉽게 `save()` 를 남겨 둔다 → **연습 ① 신청 취소에서 빼 본다**
- 9주차 조회수 `read()` 도 같은 원리로 줄일 수 있다

## 17. 전체 테스트 & 오류 해결

처음부터 다시 : 모집글 + 포스터 → 바구니 담기 · 빼기 → 확정 성공 → 정원 마감 롤백

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| 목록 500 : `Property or field 'recruit' cannot be found` | Post 를 고치기 전에 board 화면을 덮어썼다 (단계 1 순서) |
| 모집 인원을 넣어도 일반 글 | `PostForm` 에 `capacity` 없음 또는 `setCapacity` 누락 |
| 포스터를 골랐는데 저장 안 됨 | form 에 `enctype="multipart/form-data"` 누락 (제공 화면 확인) |
| 포스터가 엑스박스 | `WebConfig` 누락, 또는 시큐리티 `/uploads/**` 누락 |
| 3MB 사진이 413 | `max-file-size` 설정 누락 (기본 1MB) |
| 바구니 담기 404 | `@RequestMapping("/cart")` · `@PostMapping("/{postId}")` 확인 |
| 모두 신청 확정이 400 | `@PostMapping("/confirm")` 누락 → `/{postId}` 가 "confirm" 을 번호로 읽다 실패 |
| 실패했는데 일부만 신청됨 | `@Transactional` 누락 (단계 5) → 신청테스트.sql ② 초기화 후 다시 |

## 18. GIT 업로드 — 올린 사진은 올리지 않는다

`.gitignore` 에 `uploads/` 를 추가한다. 사용자가 올린 사진은 **소스 코드가 아니다.**

```
### [11주차] 업로드한 사진은 깃에 올리지 않는다 ###
uploads/
```

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| 모집글 | 새 테이블 없이 `Post` 확장, **정원 null = 일반 글**, 남은 자리는 **계산** |
| SpEL 규칙 | `${post.recruit}` → `isRecruit()`, 필드 · DB 칸이 없어도 메서드만 있으면 된다 |
| 파일 업로드 | `enctype="multipart/form-data"` + `MultipartFile` (이름으로 자동 연결) |
| 업로드 보안 4원칙 | ① 확장자 허용 목록 ② 내용(매직 넘버) 확인 ③ 이름은 서버가(UUID) ④ 별도 폴더 |
| 파일 보여 주기 | `WebConfig` `/uploads/**` → `file:uploads/`, DB 에는 **이름만** |
| 크기 제한 | `max-file-size`(기본 1MB) · `max-request-size`(10MB), 넘으면 **413**, `-1` 금지 |
| 세션 | 서버 메모리 보관함, 브라우저는 `JSESSIONID` 만, 바구니에는 **번호만** |
| `LinkedHashSet` | 중복 없음 + 담은 순서 |
| flash | `addFlashAttribute` → redirect 다음 화면에 딱 한 번 |
| `save()` 마다 커밋 | 리포지토리 메서드는 각자 트랜잭션 → 묶지 않으면 **일부만 저장** |
| 트랜잭션 | 성공 → 커밋, 예외 → 롤백, **`@Transactional` 한 줄** |
| ACID | 원자성 · 일관성 · 격리성 · 지속성 |
| 프록시 | 체크 예외 · 예외 삼키기 · 같은 클래스 호출 · 파일은 롤백 안 됨 |
| 변경 감지 | 트랜잭션 안에서는 `set` 만 해도 커밋 때 UPDATE |

---

# 11주차 과제

## 문제 — 신청기 개선하기 (신청 취소 & 신청자가 있는 모집글 삭제 정리)

### ① 신청 취소

- 내 신청 내역의 **취소** 버튼 → **신청 내역 삭제 + 신청 인원 - 1**
- 제공 `cart.html` 의 연습 ① 주석을 풀면 버튼이 보인다 : `POST /cart/enrollments/{id}/cancel`
- 조건
  - **본인 신청만** 취소 (남의 것은 403)
  - 두 작업을 **한 트랜잭션**으로
  - **`save()` 없이 변경 감지**로 인원 줄이기
- 힌트 : `enrollment.getPost()` → `setAppliedCount(... - 1)`

| # | 하는 일 | 기대 결과 |
| - | ------- | --------- |
| 1 | student1 : B 신청 취소 | "신청이 취소되었습니다.", B 0/5 |
| 2 | 남의 신청 번호로 취소 요청 | 403 |
| 3 | 마감된 C 를 student3 이 취소 | C 가 다시 모집 중 |

### ② 삭제 정리

신청자가 있는 모집글을 삭제하면? → **500** (10주차 "댓글 달린 글 삭제" 와 같은 외래 키 문제)

- 신청자가 있는 모집글 삭제 → **막기** (`?deleteError`)
- 신청 내역이 있는 회원 삭제 → **막기**
- 글을 지우면 **포스터 파일도 삭제** (`fileStore.delete`)

**왜 cascade 가 아니라 막기일까?**

| 연관 데이터 | 선택 | 이유 |
| ----------- | ---- | ---- |
| 글 → 댓글 (10주차) | 함께 삭제 | 글이 없으면 댓글도 의미 없음 |
| **모집글 → 신청 내역** | **막기** | 신청한 사람이 있는데 몰래 사라지면 안 된다 |
| **회원 → 신청 내역** | **막기** | 신청 인원 계산이 어긋난다 |

| # | 하는 일 | 기대 결과 |
| - | ------- | --------- |
| 1 | 신청자 있는 모집글 삭제 | 안내 메시지 |
| 2 | 신청자 없는 포스터 글 삭제 | 파일도 사라짐 |
| 3 | 신청 내역 있는 회원 삭제 | 안내 메시지 (API 400) |

## 풀이 순서

### 1단계. 신청 취소 서비스 — EnrollmentService

(import : `HttpStatus`, `AccessDeniedException`, `ResponseStatusException`)

```java
// [11주차 연습문제 ①] 신청 취소 : 신청 내역 삭제 + 신청 인원 - 1 (한 트랜잭션)
@Transactional
public Post cancel(Long enrollmentId, String username) {
    Enrollment enrollment = enrollmentRepository.findById(enrollmentId)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "신청 내역이 존재하지 않습니다."));
    if (!enrollment.getMember().getUsername().equals(username)) { // 본인 신청만 → 남의 것은 403
        throw new AccessDeniedException("본인의 신청만 취소할 수 있습니다.");
    }
    Post post = enrollment.getPost();
    enrollmentRepository.delete(enrollment);           // ① DELETE 신청 내역
    post.setAppliedCount(post.getAppliedCount() - 1);  // ② save() 없이 변경 감지 → 커밋 때 UPDATE
    return post;
}
```

| 조건 | 어떻게 |
| ---- | ------ |
| 본인 신청만 (남의 것은 403) | 9주차 `checkWriter()` 와 같은 방법 — **`AccessDeniedException`** → 403 화면 |
| 없는 신청 번호 | `ResponseStatusException(NOT_FOUND)` → 404 화면 |
| 두 작업을 한 트랜잭션으로 | **`@Transactional`** — 삭제 후 인원 감소가 실패하면 삭제도 롤백 |
| `save()` 없이 인원 줄이기 | `enrollment.getPost()` 로 꺼낸 Post 는 **트랜잭션 안에서 관리 중** → `set` 만 하면 커밋 때 UPDATE |

> `enrollment.getPost()` 는 **LAZY 프록시**다. 트랜잭션 안이라서 `getAppliedCount()` 를 부르는 순간 SELECT 가 나가고,
> 그 뒤로는 JPA 가 지켜보는 엔티티가 된다.

실제 로그 — `save()` 를 안 썼는데도 **커밋 때** UPDATE 가 나간다

```
Creating new transaction with name [com.example.demo.model.service.EnrollmentService.cancel]
Participating in existing transaction         ← findById(신청)
Participating in existing transaction         ← delete(신청)
Committing JPA transaction on EntityManager   ← 커밋 순간에
update posts set applied_count=?, ... where id=?     ← 변경 감지 (save 없음)
delete from enrollments where id=?
```

### 2단계. 신청 취소 주소 — CartController

```java
@PostMapping("/enrollments/{id}/cancel") // [11주차 연습문제 ①] 신청 취소 : POST /cart/enrollments/7/cancel
public String cancel(@PathVariable Long id, Principal principal, RedirectAttributes redirect) {
    enrollmentService.cancel(id, principal.getName()); // 남의 신청이면 403, 없는 신청이면 404
    redirect.addFlashAttribute("message", "신청이 취소되었습니다.");
    return "redirect:/cart";
}
```

`cart.html` 의 연습 ① 주석(`<!--/*` 줄과 `*/-->` 줄)을 지워 **취소 버튼**을 보이게 한다.

```html
<form th:action="@{/cart/enrollments/{id}/cancel(id=${enrollment.id})}" method="post" class="m-0"
      onsubmit="return confirm('신청을 취소하시겠습니까?');">
    <button type="submit" class="btn btn-link btn-sm text-danger p-0"><i class="bi-x-circle me-1"></i>취소</button>
</form>
```

**실행 결과** — student1 이 B 신청 취소 → "신청이 취소되었습니다.", 내 신청 내역에 A 만

![신청 취소](docs/images/week11-cancel.png)

### 3단계. 신청자가 있는지 확인하는 메서드 — EnrollmentRepository

```java
boolean existsByPost(Post post);       // [11주차 연습문제 ②] 이 모집글에 신청자가 있는지
boolean existsByMember(Member member); // [11주차 연습문제 ②] 이 회원의 신청 내역이 있는지
```

10주차 회원 삭제 정리의 `existsByAuthor` 와 같은 방법 — **1개만 찾으면 멈춘다** (`limit 1`).

### 4단계. 모집글 삭제 막기 + 포스터 파일 삭제 — PostService, BoardController

```java
@Autowired // [11주차 연습문제 ②] 신청자가 있는 모집글인지 확인
private EnrollmentRepository enrollmentRepository;

public void delete(Long id) { // 글 삭제 (본인 또는 관리자)
    Post post = findById(id);
    if (!isAdmin()) checkWriter(post); // 관리자는 누구 글이든 삭제 가능
    // [11주차 연습문제 ②] 신청자가 있는 모집글은 삭제를 막는다 (댓글처럼 함께 지우지 않는다)
    if (enrollmentRepository.existsByPost(post)) {
        throw new IllegalStateException("신청자가 있는 모집글은 삭제할 수 없습니다.");
    }
    postRepository.delete(post); // DELETE
    fileStore.delete(post.getPosterFile()); // [11주차 연습문제 ②] DB 삭제가 끝난 뒤 포스터 파일도 삭제
}
```

> **순서가 중요하다** : 파일은 롤백이 안 된다(함정 ④). 파일을 먼저 지우고 DB 삭제가 실패하면 **글은 남았는데 포스터만 사라진다.**
> 그래서 **DB 삭제가 끝난 다음** 파일을 지운다.

`fileStore.delete()` 는 **제공 FileStore 에 이미 있다.** `../` 로 uploads 밖의 파일을 지우지 못하게 경로를 확인한다.

```java
// 저장된 파일 삭제 (글을 지울 때)
public void delete(String storedName) {
    if (storedName == null) return;
    try {
        Path target = root.resolve(storedName).normalize();
        if (target.startsWith(root)) {
            Files.deleteIfExists(target);
        }
    } catch (IOException e) {
        // 파일 삭제 실패는 글 삭제를 막지 않는다
    }
}
```

컨트롤러는 예외를 잡아 **상세 화면 + `?deleteError`** 로 돌려보낸다.

```java
@PostMapping("/{id}/delete") // 삭제 처리 : POST /board/3/delete
public String delete(@PathVariable Long id) {
    try {
        postService.delete(id);
    } catch (IllegalStateException e) { // [11주차 연습문제 ②] 신청자가 있는 모집글
        return "redirect:/board/" + id + "?deleteError"; // 상세 화면 + 안내 메시지
    }
    return "redirect:/board?deleted"; // 목록 + "삭제되었습니다"
}
```

```html
<!-- detail.html : [11주차 연습문제 ②] 신청자가 있는 모집글을 삭제하려고 할 때 -->
<div th:if="${param.deleteError}" class="alert alert-danger py-2">… 신청자가 있는 모집글은 삭제할 수 없습니다.</div>
```

**실행 결과** — admin 이 신청자 있는 모집글 A 삭제 → 안내 메시지 (글은 그대로)

![모집글 삭제 막기](docs/images/week11-post-delete-block.png)

### 5단계. 회원 삭제 막기 — MemberService

10주차 단계 6 의 검사 아래에 추가한다. 화면(6주차)과 API(7주차)가 **같은 서비스**를 쓰므로 한 번에 해결된다.

```java
@Autowired // [11주차 연습문제 ②] 신청 내역이 있는 회원인지 확인
private EnrollmentRepository enrollmentRepository;

// deleteMember() 안 : 글 · 댓글 검사 다음
// [11주차 연습문제 ②] 신청 내역이 있는 회원도 막는다 (지우면 신청 인원 계산이 어긋난다)
if (enrollmentRepository.existsByMember(member)) {
    throw new IllegalArgumentException("신청 내역이 있는 회원은 삭제할 수 없습니다.");
}
```

```
DELETE /api/admin/members/2  (admin)
400  {"error":"신청 내역이 있는 회원은 삭제할 수 없습니다."}
```

![회원 삭제 막기](docs/images/week11-member-delete-block.png)

## 결과 정리

| # | 하는 일 | 기대 결과 | 확인 |
| - | ------- | --------- | ---- |
| ① | student1 : B 신청 취소 | "신청이 취소되었습니다.", B 0/5 | ✅ |
| ① | 남의 신청 번호로 취소 요청 | 403 | ✅ 403 (없는 번호는 404) |
| ① | 마감된 C 를 student3 이 취소 | C 가 다시 모집 중 | ✅ C 0/1, 바구니 담기 버튼 다시 보임 |
| ② | 신청자 있는 모집글 삭제 | 안내 메시지 | ✅ `/board/1?deleteError` |
| ② | 신청자 없는 포스터 글 삭제 | 파일도 사라짐 | ✅ `uploads/` 에서 파일 삭제 |
| ② | 신청 내역 있는 회원 삭제 | 안내 메시지 (API 400) | ✅ 화면 빨간 안내, API 400 |

### 신청기 주소 전체 (11주차 기준)

| 메서드 | 주소 | 권한 | 하는 일 |
| ------ | ---- | ---- | ------- |
| GET | `/board?page=&keyword=&type=` | 누구나 | 목록 + 모집 표시 |
| GET | `/board/{id}` | 누구나 | 상세 + 모집 정보 · 포스터 · 댓글 |
| GET · POST | `/board/write` | 로그인 | 글쓰기 (모집 인원 · 포스터) |
| POST | `/board/{id}/delete` | 본인 또는 관리자 | 삭제 (신청자 있으면 막기, 포스터 파일도 삭제) |
| GET | `/uploads/{파일이름}` | 누구나 | 포스터 이미지 |
| GET | `/cart` | 로그인 | 신청 바구니 + 내 신청 내역 |
| POST | `/cart/{postId}` | 로그인 | 바구니 담기 |
| POST | `/cart/{postId}/remove` | 로그인 | 바구니 빼기 |
| POST | `/cart/confirm` | 로그인 | 모두 신청 확정 (`@Transactional`) |
| POST | `/cart/enrollments/{id}/cancel` | 본인만 | 신청 취소 |

### 추가 · 수정한 파일

| 구분 | 파일 | 핵심 |
| ---- | ---- | ---- |
| 단계 0 | `FileStore.java`, `cart.html`, `error/413.html`, `css/board.css`, `board/*.html` | 제공 코드 그대로 (`cart.html` 은 연습 ① 주석만 풀었다) |
| 단계 1 | `model/domain/Post.java` | `capacity`, `appliedCount`, `posterFile`, `isRecruit()` · `isFull()` · `getRemaining()` |
| 단계 1 · 2 | `model/dto/PostForm.java` | `Integer capacity`, `MultipartFile poster` |
| 단계 1 · 2 · 3 | `model/service/PostService.java` | 정원 검사, 포스터 저장, `findAllById()` |
| 단계 2 | `config/WebConfig.java` (신규) | `/uploads/**` → `file:uploads/` |
| 단계 2 | `config/SecurityConfig.java` | `/uploads/**` permitAll |
| 단계 2 | `application.properties` | `max-file-size=5MB`, `max-request-size=10MB` |
| 단계 3 · 4 | `controller/CartController.java` (신규) | 세션 바구니, 담기 · 빼기 · 확정 |
| 단계 4 | `model/domain/Enrollment.java` (신규) | 외래 키 2개 (`member_id`, `post_id`) |
| 단계 4 | `model/repository/EnrollmentRepository.java` (신규) | `existsByMemberAndPost`, `findByMember_UsernameOrderByIdDesc` |
| 단계 4 · 5 | `model/service/EnrollmentService.java` (신규) | `confirm()` + **`@Transactional`** |
| GIT | `.gitignore` | `uploads/` |
| ① | `EnrollmentService.cancel()`, `CartController.cancel()`, `cart.html` | 본인 확인 + 변경 감지로 인원 - 1 |
| ② | `EnrollmentRepository.existsByPost/existsByMember`, `PostService.delete()`, `BoardController.delete()`, `detail.html` | 신청자 있는 글 막기 + 포스터 파일 삭제 |
| ② | `MemberService.deleteMember()` | 신청 내역 있는 회원 막기 (API 400) |

이 과제로 확인한 것은 **`@Transactional` 안에서 꺼낸 엔티티는 `save()` 없이 값만 바꿔도 커밋 때 UPDATE 된다는 점(변경 감지)**,
그리고 **연관 데이터는 "함께 삭제할지, 막을지" 를 데이터의 의미로 정해야 한다는 점** — 그리고 **파일은 DB 처럼 롤백되지 않으니 지우는 순서까지 챙겨야 한다는 점**이다.

---

# 12주차 수업 내용

12주차는 **지난주 신청기에 "새로고침 없이 바뀌는 화면"을 더하는 것**이 목표다.
누가 신청하면 **열어 둔 모든 화면의 남은 자리가 바로 줄고**, 모집글을 쓴 사람에게는 **"OO님이 신청했습니다" 알림**이 뜬다.
이때 "롤백됐는데 화면은 줄어드는" **유령 메시지**를 직접 만나고, **커밋 뒤에 보내기(이벤트)** 로 해결한다.

| 주차 | 신청기에 더해지는 것 |
| ---- | -------------------- |
| 11주차 | 모집글 + 포스터 + 신청 바구니 + 신청 확정 (트랜잭션) |
| **12주차 (오늘)** | **남은 자리 실시간 + 신청 알림 (WebSocket)** |
| 13주차 | 마지막 1자리 동시 신청 (동시성, 선착순) |
| 14주차 | 확정 메일, 오래된 바구니 비우기 (스케줄링) |

## 1. 웹 트렌드 — 실시간 웹 · 알림

### 실시간 웹

**새로고침 없이 바뀌는 화면**이다. (티켓팅 · 수강신청의 남은 좌석, 배달 · 택시의 주문 상태, 채팅 · 협업 문서)
공통점은 **서버가 먼저 브라우저에 알려 준다**는 것이다. 지금까지의 웹은 **브라우저가 물어봐야 서버가 답했다.**

| 서비스 | 실시간으로 바뀌는 것 | 늦게 보이면 |
| ------ | -------------------- | ----------- |
| 티켓팅 · 수강신청 | 남은 좌석 | 없는 자리를 눌러 실패 |
| 배달 앱 | 주문 접수 → 조리 → 배달 | 계속 새로고침 |
| 메신저 · 협업 문서 | 새 메시지, 다른 사람의 커서 | 대화가 끊긴다 |
| **우리 신청기 (오늘)** | **남은 자리, 신청 · 댓글 알림** | **마감된 모집글을 바구니에 담는다** |

### 실시간을 만드는 방법 4가지

| 방법 | 동작 | 장점 | 단점 |
| ---- | ---- | ---- | ---- |
| 폴링(Polling) | 3초마다 "바뀐 거 있어요?" | 쉽다 (기존 HTTP) | 대부분 헛걸음, 늦다 |
| 롱 폴링 | 바뀔 때까지 서버가 답을 미룬다 | 폴링보다 빠름 | 연결을 계속 다시 맺음 |
| SSE (Server-Sent Events) | 서버 → 브라우저 한 방향 흐름 | 간단, 자동 재연결 | 브라우저 → 서버는 따로 |
| **WebSocket (오늘)** | **한 번 연결 → 양방향 계속** | **빠르고 가볍다** | 연결 관리 · 서버 확장 고민 |

- **자주 바뀌고, 많은 사람이 봐야 하면** → WebSocket
- **한쪽(서버 → 브라우저)만 필요하면** → SSE 도 좋은 선택 (최근 LLM 답변 스트리밍이 SSE)

### 알림

알림에는 두 얼굴이 있다. 실제 서비스는 **둘 다** 쓴다 (접속 중이면 화면에 띄우고, 아니면 알림함 · 앱 푸시 · 메일).

| 방법 | 언제 받나 | 예 |
| ---- | --------- | -- |
| **화면 알림 (WebSocket, 오늘)** | 사이트를 보고 있을 때 | "OO님이 신청했습니다" 토스트 |
| 알림함 (DB) | 다음에 접속했을 때 | 종 모양 목록, 읽음 표시 |
| 앱 푸시 · 메일 | 사이트 밖에서도 | 14주차 확정 메일 |

## 2. 오늘의 실습 순서

```
단계 0        단계 1            단계 2              단계 3                단계 4
제공 코드 → WebSocket 켜기 → 남은 자리 보내기 → 커밋 뒤에 보내기   → 모집글 쓴 사람에게
복사         (의존성, /ws)     ⚠ 롤백돼도           (이벤트 + 리스너)      개인 알림
                              화면은 줄었다
```

| 파일 | 오늘 | 학생 코드 |
| ---- | ---- | --------- |
| `pom.xml` · `SecurityConfig` | WebSocket 의존성, `/ws` 열기 | 2곳 |
| `SeatMessage` · `Notification` | 보낼 메시지 (record) | 새 파일 2개 (짧음) |
| `RealtimeNotifier` | 커밋 뒤에 보내는 곳 | 새 파일 1개 |
| `EnrollmentService` | 메시지 대신 이벤트 발행 | 몇 줄 |

> 코드는 짧고, **"언제 보내느냐"** 가 오늘의 핵심이다. 마무리는 **전체 테스트 → GIT → 연습문제**.

## 3. 제공 코드와 메시지 약속 (단계 0)

`12주차_제공코드` 폴더의 파일을 복사한다.

| 파일 | 하는 일 |
| ---- | ------- |
| `static/js/stomp.umd.min.js` | STOMP 클라이언트 (`@stomp/stompjs` 7.0.0) |
| `static/js/realtime.js` | 연결 · 구독 · 화면 고치기 |
| `templates/board/list` · `detail`, `cart.html` | 실시간 표시 자리 (연결 상태 · 종 · `data-seat-post`) |
| `static/css/board.css` | 연결 상태 · 종 · 알림 · 숫자 강조(노랗게 반짝) |
| `config/WebSocketConfig.java` | **단계 1 에서 의존성을 넣은 다음에** 복사 |

> `WebSocketConfig` 를 먼저 복사하면 `@EnableWebSocketMessageBroker` 를 못 찾아 **서버가 켜지지 않는다.**

| 화면 표시 | 주소 (구독) | 메시지 | 언제 |
| --------- | ----------- | ------ | ---- |
| 오른쪽 위 "● 실시간 연결됨" | `/ws` 연결 | - | 단계 1 |
| 남은 자리 · 신청 인원 · 진행 막대 · 마감 (`data-seat-post`) | `/topic/seats` | `{postId, appliedCount, capacity, remaining}` | 단계 2 |
| 오른쪽 아래 알림 + 종 배지 | `/user/queue/notifications` | `{to, text, postId}` | 단계 4 |

제공 화면은 숫자 자리에 **표시**만 해 두었다. 메시지가 오면 `realtime.js` 가 같은 `postId` 의 자리를 찾아 글자를 바꾼다.

```html
<!-- detail.html : [12주차] data-seat-post : 실시간 남은 자리 메시지가 오면 data-field 들이 바뀐다 -->
<div th:if="${post.recruit}" class="recruit-box ..." th:attr="data-seat-post=${post.id}">
    <span class="recruit-badge" data-field="badge" ...>모집 중</span>
    신청 <strong data-field="applied" ...>0</strong>명 · 남은 자리 <strong data-field="remaining" ...>5</strong>
    <div class="progress-bar" data-field="bar" ...></div>
```

```js
// realtime.js (제공, 줄임) : 연결 → 구독 → 메시지가 오면 화면 고치기
client.onConnect = function () {
    setStatus('● 실시간 연결됨', true);
    client.subscribe('/topic/seats', frame => updateSeats(JSON.parse(frame.body)));       // 누구나
    if (bell) {                                                                            // 로그인했을 때만 종이 있다
        client.subscribe('/user/queue/notifications', frame => showNotification(JSON.parse(frame.body)));
    }
};
```

> 알림 글자는 `innerHTML` 이 아니라 **`createTextNode`** 로 넣는다 → 모집글 제목에 `<script>` 가 있어도 글자로만 보인다 (XSS 방지).

### 새로고침해야 보인다 — 지금 신청기의 문제

두 브라우저를 나란히 (일반 창 : admin, 시크릿 창 : student1), 둘 다 같은 모집글 상세를 열어 둔다.
student1 이 바구니에 담고 신청 확정 → admin 화면의 남은 자리는? → **그대로. 새로고침해야 줄어든다.**

| 상황 | 지금 | 바라는 모습 |
| ---- | ---- | ----------- |
| 다른 사람이 신청 | 새로고침해야 보인다 | **바로 줄어든다** |
| 마감됐는데 모르고 담기 | 확정 때 "정원 마감" | **미리 마감 표시** |
| 내 모집글에 신청 | 모른다 | **알림** |

→ **서버가 먼저 말할 수 있는 연결을 만들자.**

## 4. WebSocket 과 STOMP

### WebSocket

- 처음 한 번은 **HTTP 로 부탁** : "WebSocket 으로 바꿔 주세요" (`Upgrade: websocket`)
- 서버가 **`101 Switching Protocols`** → 그때부터 **연결을 계속 유지**
- 그 연결로 **양쪽 아무나 언제든** 보낸다
- 2011년 표준 (RFC 6455), 모든 최신 브라우저

| 구분 | HTTP (지금까지) | WebSocket (오늘) |
| ---- | --------------- | ---------------- |
| 누가 먼저 | 항상 브라우저 | **서버도 먼저 보낸다** |
| 연결 | 요청마다 (응답 후 끝) | **한 번 연결해서 유지** |
| 주소 | `http://` | `ws://` (보안 `wss://`) |
| 상태 코드 | 200, 302, 404 … | 연결할 때 **101 한 번** |

### STOMP

WebSocket 은 **글자를 주고받는 통로일 뿐**이다. "누구에게 · 어떤 주제로" 는 정해 주지 않는다.
**STOMP** 는 그 위에서 쓰는 약속이다. 스프링이 기본 지원한다 (`@EnableWebSocketMessageBroker`).

- **구독(SUBSCRIBE)** : "이 주소의 소식을 받을게요"
- **발행(SEND / MESSAGE)** : "이 주소로 보냅니다"
- **브로커**가 구독한 사람들에게 나눠 준다

| 주소 | 받는 사람 | 오늘 |
| ---- | --------- | ---- |
| `/topic/seats` | 구독한 **모든 사람** | 남은 자리 |
| `/user/queue/notifications` | **그 사람만** (로그인 아이디) | 신청 · 댓글 알림 |
| `/app/...` | 서버 (`@MessageMapping`) | 쓰지 않음 (채팅용) |

## 5. WebSocket 켜기 (단계 1)

### ① 의존성 — pom.xml

시큐리티 의존성 아래에 추가하고 **저장 → Maven 다시 불러오기**.

```xml
<!-- [12주차] WebSocket + STOMP : 실시간 알림 -->
<dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-websocket</artifactId>
</dependency>
```

그다음 제공 `config/WebSocketConfig.java` 를 복사하고 **무엇을 정하는지 읽는다.**

```java
@Configuration // [12주차 제공] WebSocket + STOMP 설정
@EnableWebSocketMessageBroker // STOMP 메시지 중개(브로커) 기능을 켠다
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override // ① 연결 주소 : ws://localhost:8080/ws
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws"); // 허용 출처를 따로 정하지 않으면 "같은 사이트"에서만 연결된다 (setAllowedOrigins("*") 금지)
    }

    @Override // ② 주소 규칙
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic", "/queue");    // 서버 → 브라우저 : /topic = 여러 명, /queue = 한 사람
        registry.setApplicationDestinationPrefixes("/app"); // 브라우저 → 서버 (@MessageMapping, 오늘은 쓰지 않음)
        registry.setUserDestinationPrefix("/user");         // 특정 사용자에게 : /user/queue/...
    }
}
```

| 설정 | 뜻 |
| ---- | -- |
| `addEndpoint("/ws")` | ① 연결 주소 (같은 사이트에서만) |
| `enableSimpleBroker("/topic", "/queue")` | ② 서버 → 브라우저 : 여러 명 / 한 사람 |
| `setApplicationDestinationPrefixes("/app")` | ③ 브라우저 → 서버 (오늘은 안 씀) |
| `setUserDestinationPrefix("/user")` | ④ 특정 사용자에게 |

### ② 시큐리티 — SecurityConfig

포스터 줄 아래에 추가한다. `/ws` 는 "그 밖의 주소"라서 열지 않으면 **로그인 안 한 화면은 연결할 수 없다** (남은 자리는 비로그인도 봐야 한다).

```java
.requestMatchers("/uploads/**").permitAll() // [11주차] 포스터 이미지 : 누구나 (올리기는 글쓰기라서 로그인)
.requestMatchers("/ws").permitAll() // [12주차] 실시간 연결 : 누구나
// (남은 자리는 비로그인도 본다, 개인 알림은 로그인한 사람만 받는다)
```

### 연결 확인

재시작 → 게시판 새로고침 → 오른쪽 위 **"● 실시간 연결됨"** (로그인 안 한 화면이라 종은 없다)

![실시간 연결됨](docs/images/week12-connected.png)

| 확인 | 어디서 | 기대 결과 | 확인 |
| ---- | ------ | --------- | ---- |
| 연결 상태 | 화면 오른쪽 위 | ● 실시간 연결됨 (초록) | ✅ |
| 연결 요청 | 개발자 도구 → Network → ws | `/ws` 101 Switching Protocols | ✅ |
| 주고받는 글자 | `/ws` → Messages | CONNECT → CONNECTED → SUBSCRIBE | ✅ 아래 기록 |
| 로그인 안 함 | 게시판 목록 | 연결됨 (종은 없음) | ✅ |

실제로 브라우저가 주고받은 STOMP 프레임 (첫 줄만)

```
>> CONNECT          ← 브라우저 : STOMP 로 말할게요
<< CONNECTED        ← 서버 : 좋아요
>> SUBSCRIBE        ← /topic/seats 구독
<< MESSAGE          ← (누가 신청하면) {"postId":1,"appliedCount":1,"capacity":5,"remaining":4}
```

> 로그인한 사람의 연결에는 **세션 쿠키(JSESSIONID)가 함께 간다** → 서버는 **누가 연결했는지 안다** (단계 4 에서 사용).
> 서버 로그 : `Processing CONNECT user=student1 session=…` / 로그인 안 하면 `Processing CONNECT session=…` (user 없음)

### 코드 돋보기 : 연결 요청

`curl` 로 직접 연결 요청을 보내 본 결과 (실제, 줄임)

```
GET /ws HTTP/1.1
Upgrade: websocket                          ← 바꿔 주세요
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Protocol: v12.stomp           ← STOMP 1.2 로 말할게요
Origin: http://localhost:8080               ← 어느 사이트의 화면인가

HTTP/1.1 101                                ← 바꿨습니다 (이제부터 WebSocket)
Upgrade: websocket
Connection: upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: v12.stomp
```

**Origin 을 바꿔 보면** (실제 결과) — 그래서 `setAllowedOrigins("*")` 는 금지

| Origin | 결과 | 뜻 |
| ------ | ---- | -- |
| `http://localhost:8080` (우리 사이트) | **101** | 연결 |
| `http://evil.example.com` (다른 사이트) | **403** | 스프링 기본 = 같은 사이트만 |
| (없음, 프로그램이 직접 연결) | **101** | 브라우저가 아니면 Origin 은 믿을 수 없다 |

## 6. 남은 자리 보내기 (단계 2)

### ① 메시지 모양 — SeatMessage.java (신규)

`model/dto` 폴더에 생성한다.

```java
package com.example.demo.model.dto;

import com.example.demo.model.domain.Post;

// [12주차] 단계 2 : 남은 자리 메시지 (서버 → 모든 브라우저, JSON 으로 바뀌어 간다)
public record SeatMessage(Long postId, int appliedCount, int capacity, int remaining) {
    public static SeatMessage from(Post post) {
        return new SeatMessage(post.getId(), post.getAppliedCount(), post.getCapacity(), post.getRemaining());
    }
}
```

**record 란? (자바 16+)**

| 구분 | class + `@Data` (지금까지 DTO) | **record (오늘)** |
| ---- | ------------------------------ | ----------------- |
| 쓰는 양 | 필드 + 어노테이션 | 한 줄 `record 이름(필드들)` |
| 값 바꾸기 | setter 로 가능 | **불가** (만들 때 정하면 끝) |
| 꺼내기 | `getPostId()` | `postId()` |
| 어울리는 곳 | 폼 입력 (값을 채워 가며) | **보내고 끝나는 메시지** |

> `getRemaining()` 은 11주차에 만든 **계산 메서드**(정원 - 신청 인원)다. DB 칸이 없어도 메시지에 담을 수 있다.

### ② 보내기 — EnrollmentService

기존 `EnrollmentService.java` 두 곳에 추가한다.
(import : `org.springframework.messaging.simp.SimpMessagingTemplate`, `com.example.demo.model.dto.SeatMessage`)

```java
// ① 필드 (memberRepository 아래)
@Autowired // [12주차] 실시간 메시지
private SimpMessagingTemplate messagingTemplate;

// ② confirm() 안 : 신청 인원 저장 다음 줄
post.setAppliedCount(post.getAppliedCount() + 1);
postRepository.save(post);                 // ② UPDATE 신청 인원 + 1 (남은 자리 - 1)
messagingTemplate.convertAndSend("/topic/seats", SeatMessage.from(post)); // [12주차] 단계 2 : 남은 자리를 바로 보낸다
```

| 코드 | 뜻 |
| ---- | -- |
| `SimpMessagingTemplate` | 스프링이 만들어 둔 **메시지 보내는 도구** (`@Autowired` 로 받기) |
| `convertAndSend(주소, 객체)` | 객체 → **JSON** → 그 주소를 구독한 **모든 브라우저** |

### 실시간 테스트

재시작 → 테스트 모집글(`11주차_신청테스트.sql`) 준비 → 두 브라우저로 확인

| # | 브라우저 | 하는 일 | 기대 결과 | 확인 |
| - | -------- | ------- | --------- | ---- |
| 1 | 일반 창 (로그인 안 함) | 모집글 A 상세 열어 두기 | 남은 자리 5 | ✅ |
| 2 | 시크릿 창 (student1) | A 담기 → 모두 신청 확정 | 확정 성공 | ✅ |
| 3 | 일반 창 | (새로고침 없이) | 남은 자리 4, 숫자가 노랗게 반짝 | ✅ |
| 4 | 일반 창 | 게시판 목록 열어 두고 다시 신청 (student2) | 제목 앞 **모집 2/5** 로 바뀜 | ✅ |
| 5 | 개발자 도구 → Console | | `[실시간] 남은 자리 {"postId":…,"remaining":4}` | ✅ |

**2 ~ 3 : 일반 창(위)이 새로고침 없이 남은 자리 4 — 바뀐 칸이 노랗게 반짝인다**

![남은 자리 실시간](docs/images/week12-seat-live.png)

**4 : 목록을 열어 두고 student2 가 A 를 신청 → 제목 앞이 모집 2/5 로 바뀜**

![목록 실시간](docs/images/week12-list-live.png)

```
[실시간] 연결됨
[실시간] 남은 자리 {"postId":1,"appliedCount":1,"capacity":5,"remaining":4}
[실시간] 남은 자리 {"postId":1,"appliedCount":2,"capacity":5,"remaining":3}
```

→ 지난주 **"C 마감" 시나리오**에서는?

### 롤백됐는데 화면은 줄었다 — ⚠ 유령 메시지

11주차 신청 테스트 시나리오 그대로 : **B, C 순서로 담기 → student3 이 C 마감 → student1 확정**. 일반 창은 **B 상세**를 열어 둔다.

| 확인 | 결과 |
| ---- | ---- |
| student1 화면 | "정원이 마감되었습니다 : C" (롤백) ✅ |
| DB 의 B 신청 인원 | **0** (롤백됐으니 그대로) |
| 일반 창의 B 남은 자리 | **4 로 줄었다** ⚠ |
| 일반 창 새로고침 | 5 로 돌아온다 |

![유령 메시지](docs/images/week12-ghost.png)

> **DB 는 되돌아갔는데, 이미 보낸 메시지는 되돌릴 수 없다.**
> 사용자는 "자리가 줄었네" 하고 잘못 안다 = **유령 메시지**

→ **왜 이런 일이 생길까?**

## 7. 코드 돋보기 : 롤백과 메시지

같은 시나리오의 실제 순서 (단계 2, `logging.level.org.springframework.messaging.simp.broker=DEBUG`, 줄임)

```
JpaTransactionManager : Creating new transaction with name [...EnrollmentService.confirm]
Hibernate : insert into enrollments (created_at,member_id,post_id) values (?,?,?)   ← B 신청 (아직 확정 아님)
SimpleBrokerMessageHandler : Processing MESSAGE destination=/topic/seats
        payload={"postId":2,"appliedCount":1,"capacity":5,"remaining":4}             ← 이미 나갔다
JpaTransactionManager : Initiating transaction rollback                              ← C 조회 → 마감 → 예외
JpaTransactionManager : Rolling back JPA transaction on EntityManager                ← DB 는 되돌아감
```

**롤백이 되돌려 주는 것 / 못 하는 것** (11주차 함정 ④ 와 같은 이야기)

| 작업 | 롤백되나? | 예 |
| ---- | --------- | -- |
| DB 저장 · 수정 · 삭제 | **된다** | 신청 내역, 신청 인원 |
| 파일 저장 (11주차) | ✘ | 포스터 쓰레기 파일 |
| **실시간 메시지 (오늘)** | ✘ | **유령 "남은 자리 4"** |
| 메일 · 외부 API (14주차) | ✘ | 확정 안 됐는데 "확정되었습니다" 메일 |

## 8. 커밋 뒤에 보내기 : 이벤트

- 서비스는 **"이런 일이 있었다"(이벤트)만 알리고**
- 보내기는 **커밋이 끝난 뒤 다른 곳에서**
  - `publishEvent(이벤트)` : 알리기
  - `@TransactionalEventListener` : **트랜잭션 결과를 보고** 실행

| phase | 언제 실행 | 쓰는 곳 |
| ----- | --------- | ------- |
| **`AFTER_COMMIT` (기본)** | **커밋 성공 후** | **알림 · 메일 · 메시지 (오늘)** |
| `AFTER_ROLLBACK` | 롤백 후 | 실패 기록 |
| `AFTER_COMPLETION` | 성공 · 실패 상관없이 | 정리 작업 |
| `BEFORE_COMMIT` | 커밋 직전 | 마지막 검사 |

> ⚠ 주의 : **트랜잭션이 없으면 리스너가 실행되지 않는다** (→ 연습 ② 에서 직접 확인)

## 9. 커밋 뒤에 보내기 (단계 3)

### ① 리스너 — RealtimeNotifier.java (신규)

`model/service` 폴더에 생성한다.

```java
package com.example.demo.model.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionalEventListener;
import com.example.demo.model.dto.SeatMessage;

@Component // [12주차] 단계 3 : 트랜잭션이 커밋된 뒤에 실시간 메시지를 보낸다
public class RealtimeNotifier {
    @Autowired
    private SimpMessagingTemplate messagingTemplate; // 브로커로 메시지를 보내는 도구(스프링 지원)

    @TransactionalEventListener // 기본 = AFTER_COMMIT : 커밋이 성공했을 때만 (롤백되면 보내지 않는다)
    public void sendSeats(SeatMessage message) {
        messagingTemplate.convertAndSend("/topic/seats", message); // /topic/seats 를 구독한 모든 사람에게
    }
}
```

- **리스너** = 어떤 일이 생기면 실행되도록 **등록해 둔 메서드**
- **매개변수 타입(`SeatMessage`)이 곧 "어떤 이벤트를 기다리나"** 다
- 이벤트는 바로 보내지 않고 **대기하다가, 커밋이 성공하면** 그때 리스너가 보낸다

### ② 이벤트 발행 — EnrollmentService

단계 2 의 줄 두 곳을 바꾼다.

```java
import org.springframework.context.ApplicationEventPublisher;   // 추가
// import org.springframework.messaging.simp.SimpMessagingTemplate; ← 지운다

// ① 필드 : SimpMessagingTemplate 줄을 → 아래로 바꾼다
@Autowired // [12주차] 실시간 메시지
private ApplicationEventPublisher eventPublisher; // [12주차] 단계 3 : 이벤트 발행 (보내기는 커밋 뒤에 RealtimeNotifier 가)

// ② confirm() 안 : convertAndSend(...) 줄을 → 아래로 바꾼다
postRepository.save(post);                 // ② UPDATE 신청 인원 + 1 (남은 자리 - 1)
eventPublisher.publishEvent(SeatMessage.from(post)); // [12주차] 단계 3 : 이벤트만 던진다 (커밋되면 RealtimeNotifier 가 보낸다)
```

| 구분 | 단계 2 | 단계 3 |
| ---- | ------ | ------ |
| `confirm()` 안에서 | 메시지를 **보낸다** | 이벤트를 **던진다** |
| 실제 전송 | 그 줄에서 바로 | **커밋 성공 후** `RealtimeNotifier` |
| 롤백되면 | 유령 메시지 | **보내지 않는다** |

### 이벤트 테스트

신청테스트.sql ② 초기화 → 재시작 → 같은 시나리오 다시

| # | 하는 일 | 단계 2 | 단계 3 | 확인 |
| - | ------- | ------ | ------ | ---- |
| 1 | A 하나만 확정 (성공) | 남은 자리 4 | 남은 자리 4 (같음) | ✅ |
| 2 | B, C 확정 중 C 마감 (롤백) | B 남은 자리 4 | **B 남은 자리 5 그대로** | ✅ |
| 3 | C 빼고 다시 확정 (성공) | - | B 남은 자리 4 | ✅ |
| 4 | 새로고침 | 숫자가 바뀜 (화면이 틀렸었다) | **그대로 (화면 = DB)** | ✅ |

**2 : 롤백 → 메시지가 가지 않아 B 남은 자리 5 그대로**

![이벤트 롤백](docs/images/week12-event-rollback.png)

**3 : C 를 빼고 다시 확정 → 커밋 성공 → 그때 B 남은 자리 4**

![이벤트 성공](docs/images/week12-event-ok.png)

→ 실제로 커밋과 전송은 **어떤 순서**일까?

### 코드 돋보기 : 이벤트 순서

성공할 때 · 실패할 때의 실제 로그 (단계 3, 줄임)

```
[성공] Creating new transaction with name [...EnrollmentService.confirm]
       insert into enrollments (created_at,member_id,post_id) values (?,?,?)
       Initiating transaction commit                                  ← ① 커밋
       update posts set applied_count=?, ... where id=?
       Processing MESSAGE destination=/topic/seats
             payload={"postId":2,"appliedCount":1,"capacity":5,"remaining":4}   ← ② 그 다음에 전송

[실패] Creating new transaction with name [...EnrollmentService.confirm]
       insert into enrollments ...
       Initiating transaction rollback
       Rolling back JPA transaction on EntityManager                  ← 롤백 → Processing MESSAGE 없음
```

**정리 : 무엇을 어디에**

| 일 | 어디서 | 언제 |
| -- | ------ | ---- |
| 신청 저장 · 인원 증가 | `EnrollmentService.confirm()` | 트랜잭션 안 |
| "인원이 바뀌었다" 알리기 | `publishEvent()` | 트랜잭션 안 (쪽지만) |
| 실시간 전송 | `RealtimeNotifier` (`@TransactionalEventListener`) | **커밋 후** |

## 10. 개인 알림

- 남은 자리 : **모두에게** (`/topic/seats`)
- 신청 알림 : **모집글 쓴 사람에게만** (`/user/queue/notifications`)
- 누가 누구인지는? → **연결할 때의 로그인 정보** (세션 쿠키). 같은 아이디로 창이 여러 개면 **모두에게** 간다.

| 구분 | 남은 자리 (단계 2 · 3) | 개인 알림 (단계 4) |
| ---- | ---------------------- | ------------------ |
| 보내는 메서드 | `convertAndSend(주소, 메시지)` | **`convertAndSendToUser(아이디, 주소, 메시지)`** |
| 받는 사람 | 구독한 모든 사람 (비로그인 포함) | **그 아이디로 로그인한 사람만** |
| 남이 엿볼 수 있나 | 볼 수 있어도 되는 정보 | **안 된다** (스프링이 사용자별로 나눔) |

실제 로그 : 모두 같은 `/user/queue/notifications` 를 구독해도, **스프링이 연결마다 따로 나눈다**

```
Processing SUBSCRIBE destination=/queue/notifications-user598989ad-… session=598989ad-… user=admin
Processing SUBSCRIBE destination=/queue/notifications-user2dbd8be0-… session=2dbd8be0-… user=student1
```

## 11. 개인 알림 (단계 4)

### ① 메시지 — Notification.java (신규)

`model/dto` 폴더에 생성한다.

```java
package com.example.demo.model.dto;

// [12주차] 단계 4 : 개인 알림 (서버 → 한 사람) : to = 받을 사람 아이디
public record Notification(String to, String text, Long postId) {
}
```

| 필드 | 뜻 | 예 |
| ---- | -- | -- |
| `to` | 받을 사람의 **로그인 아이디** | `admin` |
| `text` | 화면에 보여 줄 글자 | `홍길동님이 '…A…' 에 신청했습니다. (1/5)` |
| `postId` | 알림을 누르면 갈 모집글 | `1` |

### ② 리스너 — RealtimeNotifier 에 추가

(import : `com.example.demo.model.dto.Notification`)

```java
@TransactionalEventListener // 단계 4 : 개인 알림도 커밋 뒤에
public void sendNotification(Notification notification) {
    messagingTemplate.convertAndSendToUser(notification.to(), "/queue/notifications", notification); // 그 사람에게만
}
```

> 같은 클래스에 리스너가 2개 → **매개변수 타입**으로 구분된다. `SeatMessage` 를 던지면 `sendSeats`, `Notification` 을 던지면 `sendNotification`.

### ③ 이벤트 발행 — EnrollmentService 의 confirm()

이벤트 발행 다음에 추가한다. (import : `com.example.demo.model.dto.Notification`)

```java
eventPublisher.publishEvent(SeatMessage.from(post));
String writer = post.getAuthor().getUsername();
if (!writer.equals(username)) { // [12주차] 단계 4 : 모집글 쓴 사람에게 알림 (내 글에 내가 신청하면 생략)
    eventPublisher.publishEvent(new Notification(writer,
            member.getName() + "님이 '" + post.getTitle() + "' 에 신청했습니다. ("
                    + post.getAppliedCount() + "/" + post.getCapacity() + ")", post.getId()));
}
```

| 값 | 어디서 왔나 |
| -- | ----------- |
| `writer` | 모집글 작성자의 **로그인 아이디** (받는 사람) |
| `username` · `member` | `confirm()` 에 이미 있는 값 (신청한 사람) |
| `post.getAppliedCount()` | 방금 +1 한 신청 인원 |

> 이것도 **이벤트** → 확정이 롤백되면 **알림도 가지 않는다.**

### 개인 알림 테스트

재시작 → 세 브라우저로 확인 (admin = 모집글 쓴 사람)

| # | 브라우저 | 하는 일 | 기대 결과 | 확인 |
| - | -------- | ------- | --------- | ---- |
| 1 | admin (일반 창) | 게시판 목록 열어 두기 | 종이 보인다 | ✅ |
| 2 | student1 (시크릿) | A 확정 | admin 오른쪽 아래 "홍길동님이 '…A…' 에 신청했습니다. (1/5)", 종 배지 1 | ✅ |
| 3 | student3 (다른 브라우저) | 같은 시간 | 알림 없음 (남은 자리만 바뀜) | ✅ |
| 4 | 로그인 안 함 | 같은 시간 | 알림 없음, 종도 없음 | ✅ |
| 5 | student1 | B, C 확정 중 C 마감 (롤백) | admin 에게 알림 없음 | ✅ |
| 6 | admin | admin 이 쓴 모집글에 신청 | 알림 없음 (본인) | ✅ |
| 7 | admin | 알림 클릭 | 그 모집글 상세로 이동 | ✅ `/board/2` |

**2 : admin 화면의 신청 알림 (오른쪽 아래) + 종 배지 1**

![신청 알림](docs/images/week12-noti-admin.png)

**3 · 4 : 같은 시간 다른 사람 화면 — 알림 없이 남은 자리만 바뀐다**

![다른 사람 화면](docs/images/week12-noti-others.png)

실제 로그 — admin 의 연결(session)로만 간다

```
Processing MESSAGE destination=/queue/notifications-user598989ad-… session=null
        payload={"to":"admin","text":"홍길동님이 '[테스트] 모집글 A - 자바 기초 스터디' 에 신청했습니다. (1/5)","postId":1}
```

### 코드 돋보기 : 놓친 알림

admin 이 **창을 닫았을 때** 신청이 들어오면? → 다시 접속해도 알림은 없다.
연결된 화면에만 보내고 끝, **브로커(메모리)는 받을 사람이 없으면 버린다.** 실무의 알림 = **저장 + 실시간**이다.

| 단계 | 하는 일 | 오늘 |
| ---- | ------- | ---- |
| ① 저장 | `notifications` 테이블에 INSERT (읽음 여부) | ✘ (연습 과제 후보) |
| ② 실시간 | 접속 중이면 WebSocket 으로 바로 | ✅ |
| ③ 접속 시 | 안 읽은 알림 개수 → 종 배지 | ✘ |
| ④ 밖에서 | 앱 푸시 · 메일 | 14주차 메일 |

### 코드 돋보기 : 서버가 여러 대

오늘의 브로커 `enableSimpleBroker` 는 **서버 메모리 안**에 있다.
서버를 2대로 늘리면 → 서버 1 에 연결한 admin 에게, 서버 2 에서 처리된 신청 알림이 **못 간다.**

| 구분 | 단순 브로커 (오늘) | 외부 브로커 (RabbitMQ 등) |
| ---- | ------------------ | ------------------------- |
| 설정 | `enableSimpleBroker(...)` 한 줄 | `enableStompBrokerRelay(...)` + 브로커 서버 |
| 위치 | 우리 서버 메모리 | 따로 띄운 서버 |
| 서버 여러 대 | ✘ 서버마다 따로 | 모두 공유 |
| 어울리는 곳 | 수업 · 작은 서비스 | 실제 운영 서비스 |

## 12. 전체 테스트 & 오류 해결

처음부터 다시 : 두 브라우저 → 신청 → 남은 자리 · 알림 → 롤백 시나리오

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| "○ 실시간 연결 안 됨" | 의존성 누락 / `WebSocketConfig` 미복사 / 시큐리티 `/ws` 누락 |
| 서버가 안 켜짐 : `@EnableWebSocketMessageBroker` 를 못 찾음 | `pom.xml` 저장 후 Maven 다시 불러오기 |
| 남은 자리가 안 바뀜 | 화면은 `/topic/seats` 를 구독 — 보내는 주소 오타 확인 |
| 롤백됐는데 숫자가 줄어든다 | 서비스에서 바로 보내고 있다 → 이벤트 + 리스너 (단계 3) |
| 이벤트를 던졌는데 아무것도 안 감 | 그 메서드에 `@Transactional` 이 없다 (트랜잭션 없으면 리스너 실행 안 됨) |
| 알림이 모두에게 간다 | `convertAndSend` → **`convertAndSendToUser`** |
| 알림이 아무에게도 안 간다 | 받는 사람(`to`)이 이름이 아니라 **로그인 아이디**인지 확인 |

## 13. GIT 업로드

`pom.xml` 과 **`static/js` 파일 2개**(`stomp.umd.min.js`, `realtime.js`)가 커밋에 들어갔는지 확인한다.
빠지면 다른 PC 에서 실시간이 동작하지 않는다.

## 수업에서 확인한 것 정리

| 항목 | 핵심 |
| ---- | ---- |
| 실시간 방법 | 폴링 · 롱 폴링 · SSE · **WebSocket** (한 번 연결 → 양방향 계속) |
| WebSocket 연결 | HTTP `Upgrade: websocket` → **101 Switching Protocols** |
| Origin 검사 | 스프링 기본 = 같은 사이트만 (다른 사이트 403), `setAllowedOrigins("*")` 금지 |
| STOMP | 구독 · 발행 · 브로커 — `/topic` 여러 명, `/queue` 한 사람, `/user` 특정 사용자 |
| 설정 | `spring-boot-starter-websocket` + `WebSocketConfig` + 시큐리티 `/ws` permitAll |
| record | 한 줄 DTO, 값 변경 불가 → **보내고 끝나는 메시지**에 어울린다 |
| `SimpMessagingTemplate` | `convertAndSend` (모두) / `convertAndSendToUser` (그 사람만) |
| 유령 메시지 | 트랜잭션 안에서 바로 보내면 **롤백돼도 메시지는 이미 나갔다** |
| 이벤트 | `publishEvent()` 로 쪽지만 → `@TransactionalEventListener` 가 **커밋 후** 전송 |
| 리스너 | 매개변수 타입 = 기다리는 이벤트, **트랜잭션이 없으면 실행 안 됨** |
| 놓친 알림 | 연결이 없으면 버린다 → 실무는 **저장(알림함) + 실시간** |
| 단순 브로커 | 서버 메모리 → 서버 여러 대면 외부 브로커(RabbitMQ) |

---

# 12주차 과제

## 문제 — 신청기 개선하기 (신청 취소도 실시간 & 댓글 알림)

### ① 취소 실시간

11주차 연습 ① **신청 취소**를 실시간으로 만든다.

- 취소하면 **남은 자리가 다시 늘어난다** (열어 둔 모든 화면)
- 모집글 쓴 사람에게 **"OO님이 '…' 신청을 취소했습니다."**
- 힌트 : `cancel()` 은 이미 `@Transactional` → **이벤트 두 줄만**

| # | 하는 일 | 기대 결과 |
| - | ------- | --------- |
| 1 | 마감된 C 를 student3 이 취소 | 열어 둔 C 상세 : 마감 → 모집 중, 남은 자리 1 |
| 2 | 같은 때 admin 화면 | "김학생님이 '…C…' 신청을 취소했습니다." |

### ② 댓글 알림

- 내 글에 댓글이 달리면 → 글쓴이에게 **"OO님이 '…' 에 댓글을 남겼습니다."**
- 내 글에 내 댓글은 **알림 없음**
- 이벤트를 던졌는데 알림이 안 온다면? → 10주차 `CommentService.write()` 에는 **`@Transactional` 이 없다**
  → 트랜잭션이 없으면 `@TransactionalEventListener` 는 실행되지 않는다

| # | 하는 일 | 기대 결과 |
| - | ------- | --------- |
| 1 | student1 이 admin 의 글에 댓글 | admin 화면에 댓글 알림 |
| 2 | admin 이 자기 글에 댓글 | 알림 없음 |
| 3 | `@Transactional` 을 빼고 1번 | 알림 안 옴 (함정 확인) |

## 풀이 순서

### 1단계. 취소도 이벤트로 — EnrollmentService 의 cancel()

11주차에 만든 `cancel()` 의 인원 감소 다음에 추가한다. **`SeatMessage`, `Notification` 은 수업에서 만든 것을 그대로** 쓴다.

```java
// [11주차 연습문제 ①] 신청 취소 : 신청 내역 삭제 + 신청 인원 - 1 (한 트랜잭션)
@Transactional
public Post cancel(Long enrollmentId, String username) {
    Enrollment enrollment = enrollmentRepository.findById(enrollmentId)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "신청 내역이 존재하지 않습니다."));
    if (!enrollment.getMember().getUsername().equals(username)) { // 본인 신청만 → 남의 것은 403
        throw new AccessDeniedException("본인의 신청만 취소할 수 있습니다.");
    }
    Post post = enrollment.getPost();
    enrollmentRepository.delete(enrollment);           // ① DELETE 신청 내역
    post.setAppliedCount(post.getAppliedCount() - 1);  // ② save() 없이 변경 감지 → 커밋 때 UPDATE
    // [12주차 연습문제 ①] 취소도 실시간 : cancel() 은 이미 @Transactional → 이벤트만 던지면 커밋 뒤에 보낸다
    eventPublisher.publishEvent(SeatMessage.from(post)); // 남은 자리가 다시 늘어난다 (모두에게)
    String writer = post.getAuthor().getUsername();
    if (!writer.equals(username)) { // 모집글 쓴 사람에게 알림 (내 글의 신청을 내가 취소하면 생략)
        eventPublisher.publishEvent(new Notification(writer,
                enrollment.getMember().getName() + "님이 '" + post.getTitle() + "' 신청을 취소했습니다.", post.getId()));
    }
    return post;
}
```

| 포인트 | 이유 |
| ------ | ---- |
| `SeatMessage.from(post)` 를 **인원 감소 다음에** | 메시지에 **줄어든 신청 인원**(남은 자리 +1)이 담겨야 한다 |
| 리스너 · 화면은 **그대로** | 메시지 모양이 같아서 `RealtimeNotifier` · `realtime.js` 를 고칠 필요가 없다 |
| `enrollment.getMember().getName()` | 취소한 사람 이름 (지우기 전에 꺼내 둔 엔티티라 delete 뒤에도 읽힌다) |

실제 로그 — 커밋(UPDATE · DELETE) **다음에** 남은 자리와 알림이 나간다

```
Creating new transaction with name [com.example.demo.model.service.EnrollmentService.cancel]
Initiating transaction commit
update posts set applied_count=?, ... where id=?          ← 변경 감지 (save 없음)
delete from enrollments where id=?
Processing MESSAGE destination=/topic/seats payload={"postId":3,"appliedCount":0,"capacity":1,"remaining":1}
Processing MESSAGE destination=/queue/notifications-user4bf279ce-… payload={"to":"admin","text":"김학생님이 '[테스트] 모집글 C …' 신청을 취소했습니다.", …}
```

**실행 결과** — ① 취소 전 C 상세(마감) → ② student3 취소 후 새로고침 없이 모집 중 · 남은 자리 1 → ③ 같은 때 admin 화면의 취소 알림

![취소 실시간](docs/images/week12-cancel-live.png)

### 2단계. 댓글 알림 — CommentService 의 write()

(import : `ApplicationEventPublisher`, `Transactional`, `com.example.demo.model.dto.Notification`)

```java
@Autowired // [12주차 연습문제 ②] 댓글 알림 이벤트 발행
private ApplicationEventPublisher eventPublisher;

@Transactional // [12주차 연습문제 ②] 트랜잭션이 있어야 @TransactionalEventListener 가 실행된다
public Comment write(Long postId, String content, String username) { // 댓글 쓰기
    ...
    comment.setCreatedAt(LocalDateTime.now());
    Comment saved = commentRepository.save(comment); // INSERT
    String writer = post.getAuthor().getUsername();
    if (!writer.equals(username)) { // [12주차 연습문제 ②] 글쓴이에게 댓글 알림 (내 글에 내 댓글은 생략)
        eventPublisher.publishEvent(new Notification(writer,
                author.getName() + "님이 '" + post.getTitle() + "' 에 댓글을 남겼습니다.", post.getId()));
    }
    return saved;
}
```

> 알림의 `postId` 로 **글 상세**로 이동하므로, 모집글이 아닌 일반 글의 댓글 알림도 같은 `Notification` 으로 된다.

**실행 결과** — student1 이 admin 의 글 A 에 댓글 → admin 화면에 댓글 알림

![댓글 알림](docs/images/week12-comment-noti.png)

### 3단계. 함정 확인 — `@Transactional` 을 빼면?

`write()` 의 `@Transactional` 을 주석 처리하고 재시작 → student1 이 다시 댓글을 단다.

```
[ @Transactional 있음 ]
Creating new transaction with name [com.example.demo.model.service.CommentService.write]
insert into comments (member_id,content,created_at,post_id) values (?,?,?,?)
Initiating transaction commit
Processing MESSAGE destination=/queue/notifications-user794f050b-… payload={"to":"admin","text":"홍길동님이 '…A…' 에 댓글을 남겼습니다.", …}

[ @Transactional 없음 ]
insert into comments (member_id,content,created_at,post_id) values (?,?,?,?)   ← save() 혼자 커밋
                                                                              ← Processing MESSAGE 없음 (알림 안 옴)
```

- 댓글은 **DB 에 저장된다** (`save()` 가 혼자 트랜잭션을 열고 바로 커밋 — 11주차)
- 하지만 `publishEvent()` 를 부르는 순간 `write()` 에는 **진행 중인 트랜잭션이 없다**
  → `@TransactionalEventListener` 는 "커밋되면 실행" 을 걸어 둘 곳이 없어 **조용히 버린다** (오류도 안 난다)
- 확인 후 `@Transactional` 을 다시 붙였다

## 결과 정리

| # | 하는 일 | 기대 결과 | 확인 |
| - | ------- | --------- | ---- |
| ① | 마감된 C 를 student3 이 취소 | 열어 둔 C 상세 : 마감 → 모집 중, 남은 자리 1 | ✅ 새로고침 없이 바뀜 |
| ① | 같은 때 admin 화면 | "김학생님이 '…C…' 신청을 취소했습니다." | ✅ |
| ② | student1 이 admin 의 글에 댓글 | admin 화면에 댓글 알림 | ✅ "홍길동님이 '…A…' 에 댓글을 남겼습니다." |
| ② | admin 이 자기 글에 댓글 | 알림 없음 | ✅ |
| ② | `@Transactional` 을 빼고 1번 | 알림 안 옴 (함정 확인) | ✅ 댓글은 저장, 알림 없음 |

### 실시간 주소 전체 (12주차 기준)

| 주소 | 방향 | 받는 사람 | 보내는 때 |
| ---- | ---- | --------- | --------- |
| `/ws` | 연결 | 누구나 (`permitAll`) | 페이지를 열 때 |
| `/topic/seats` | 서버 → 모두 | 구독한 모든 화면 (비로그인 포함) | 신청 확정 · **신청 취소** 커밋 후 |
| `/user/queue/notifications` | 서버 → 한 사람 | 모집글 · 글 작성자 (로그인 아이디) | 신청 · **취소** · **댓글** 커밋 후 (본인 행동은 생략) |

### 추가 · 수정한 파일

| 구분 | 파일 | 핵심 |
| ---- | ---- | ---- |
| 단계 0 | `static/js/stomp.umd.min.js`, `static/js/realtime.js`, `board/list` · `detail`, `cart.html`, `css/board.css` | 제공 코드 그대로 (연결 · 구독 · 실시간 표시 자리) |
| 단계 1 | `pom.xml` | `spring-boot-starter-websocket` |
| 단계 1 | `config/WebSocketConfig.java` (제공) | `/ws`, `/topic` · `/queue` 브로커, `/user` |
| 단계 1 | `config/SecurityConfig.java` | `/ws` permitAll |
| 단계 2 | `model/dto/SeatMessage.java` (신규) | record `{postId, appliedCount, capacity, remaining}` |
| 단계 3 · 4 | `model/service/RealtimeNotifier.java` (신규) | `@TransactionalEventListener` 2개 : `sendSeats`, `sendNotification` |
| 단계 4 | `model/dto/Notification.java` (신규) | record `{to, text, postId}` |
| 단계 2 → 3 · 4 | `model/service/EnrollmentService.java` | `confirm()` : 바로 보내기 → **이벤트 발행** + 작성자 알림 |
| ① | `EnrollmentService.cancel()` | 남은 자리 + 취소 알림 이벤트 |
| ② | `CommentService.write()` | **`@Transactional`** 추가 + 댓글 알림 이벤트 |

이 과제로 확인한 것은 **수업에서 만든 메시지 · 리스너 · 화면은 그대로 두고 "이벤트를 던지는 줄"만 더하면 실시간 기능이 늘어난다는 점**,
그리고 **`@TransactionalEventListener` 는 트랜잭션이 있어야만 움직이므로, 이벤트를 던지는 메서드에 `@Transactional` 이 있는지 꼭 확인해야 한다는 점**이다.

---

# 13주차 수업 내용

13주차는 **지금까지 "혼자 눌러서" 테스트한 신청기를 "30명이 같은 순간" 누르게 해 보는 것**이 목표다.
혼자 누르면 완벽했던 신청이 동시에 몰리면 **정원 초과 · 숫자 불일치 · 500 · 중복 신청**으로 고장 난다.
원인(**경쟁 상태**)을 실험으로 확인하고, **비관적 잠금(`FOR UPDATE`)** 으로 정원을, **UNIQUE 제약**으로 중복을 막는다.

| 주차 | 신청기에 더해지는 것 |
| ---- | -------------------- |
| 11주차 | 모집글 + 포스터 + 신청 바구니 + 신청 확정 (`@Transactional`) |
| 12주차 | 남은 자리 실시간 + 신청 알림 (커밋 뒤에 보내기) |
| **13주차 (오늘)** | **30명이 동시에 와도 정원 · 중복을 지킨다 (동시성)** |

## 1. 웹 트렌드 — 선착순 서비스와 동시성 문제

### 선착순 서비스

**정해진 시각에 한꺼번에 몰린다.** (티켓팅 · 수강신청은 열리는 순간 수만 명, 한정판 · 쿠폰은 재고보다 훨씬 많은 사람)
서버는 같은 순간 들어온 요청을 **동시에** 처리한다 — 요청마다 **일꾼(스레드)이 하나씩**, Tomcat 기본 **최대 200개**.

| 서비스 | 한정된 것 | 지켜야 할 것 |
| ------ | --------- | ------------ |
| 티켓팅 | 좌석 | 한 좌석에 한 사람 |
| 수강신청 | 정원 | 정원 초과 금지, 같은 과목 두 번 금지 |
| 한정판 · 쿠폰 | 재고 · 수량 | 재고보다 많이 팔지 않기 |
| **우리 신청기 (오늘)** | **모집 정원** | **정원 초과 금지, 중복 신청 금지** |

### 동시성 문제

**혼자 누르면 정상, 여럿이 동시에 누르면 고장**이다. (재고 1개에 주문 2개, 한 번 결제했는데 두 번 처리)
**테스트에서 잘 안 보이는 버그**라서, 실제 서비스를 생각하면 동시성 테스트가 필요하다.

| 구분 | 혼자 누르기 (지금까지) | 동시에 30명 (오늘) |
| ---- | ---------------------- | ------------------ |
| 정원 검사 | 통과 | 여럿이 동시에 통과 |
| 신청 인원 숫자 | 정확 | 실제 신청과 다름 |
| 중복 신청 검사 | "이미 신청" | 같은 사람이 여러 번 |
| 도구 | 브라우저 | 제공 실험 화면, Postman |

### 몰리는 요청을 다루는 방법

규모에 따라 도구가 달라진다. 오늘은 가장 기본인 **DB 잠금 + DB 제약** — 서버 한 대 · DB 하나면 이것으로 충분하고, 큰 서비스도 맨 안쪽은 결국 이것이다.

| 방법 | 하는 일 | 어울리는 곳 |
| ---- | ------- | ----------- |
| **DB 잠금 (오늘)** | 같은 줄을 한 명씩 차례로 고치게 한다 | 대부분의 서비스 |
| **DB 제약 (오늘)** | UNIQUE 로 같은 줄이 두 번 못 들어가게 | 중복 방지 (항상) |
| 조건부 UPDATE | `SET 인원 = 인원 + 1 WHERE 인원 < 정원` 한 문장 | 숫자 하나만 바꿀 때 |
| 분산 잠금 (Redis 등) | 여러 서버가 함께 쓰는 잠금 | 서버 여러 대 |
| 대기열 (가상 대기실) | 들어오는 사람 수 자체를 줄 세운다 | 티켓팅 같은 초대형 |

## 2. 오늘의 실습 순서

```
단계 0          단계 1            단계 2              단계 3                단계 4
제공 코드 →  신청 API      →  30명 동시 신청  →  비관적 잠금        →  UNIQUE 제약
테스트 SQL    (Postman 한 번)   ⚠ 정원 초과 · 500     (FOR UPDATE)          (중복 막기)
                               · 중복                → 정원 정확            → 중복 409
```

| 파일 | 오늘 | 단계 |
| ---- | ---- | ---- |
| `EnrollmentApiController` | 신청 API (새 파일) | 1 |
| `ApiExceptionHandler` | 409 응답 | 1 |
| `PostRepository` | 잠그고 읽기 메서드 | 3 |
| `EnrollmentService` | 모집글 검사 · 잠그고 읽기 · 중복 예외 | 1 · 3 · 4 |
| `Enrollment` | UNIQUE 제약 | 4 |

> 코드는 짧다 — **"왜 깨지나" 를 실험으로 보는 것**이 오늘의 핵심이다. 마무리는 **전체 테스트 → GIT → 연습문제**.

## 3. 제공 코드와 테스트 SQL (단계 0)

| 제공 파일 | 역할 |
| --------- | ---- |
| `static/rush.html` | **동시 신청 실험 화면** (`/rush.html`, 로그인 후) |
| `static/js/rush.js` | 요청 n 개를 먼저 모두 만들고 `Promise.all` 로 **같은 순간** 보낸다 (요청마다 다른 아이디로 Basic 인증) |
| `13주차_동시성테스트.sql` | ① 테스트 회원 user01 ~ user30 (비밀번호 1234) ② 모집글 D (정원 1) · E (정원 5) · F · G (정원 30, 연습) ③ 확인 ④ 초기화 ⑤ UNIQUE 확인 |

```javascript
// rush.js 핵심 — fetch 는 부르는 즉시 출발한다
for (let i = 1; i <= n; i++) {
    const username = mode === 'one' ? 'user01' : 'user' + String(i).padStart(2, '0');
    jobs.push(enroll(i, username, ids)); // ① 요청 n 개를 먼저 모두 만든다
}
const results = await Promise.all(jobs); // ② 모두 끝날 때까지 기다린다

// enroll() : 이 화면의 로그인 쿠키는 보내지 않고(credentials: 'omit'), 아이디는 Authorization 으로만
fetch('/api/enrollments?postIds=' + postIds, { method: 'POST', credentials: 'omit',
       headers: { 'Authorization': 'Basic ' + btoa(username + ':1234') } });
```

③ 확인 쿼리 — **진짜 결과는 화면이 아니라 DB 에서** 본다

```sql
SELECT p.id, p.title, p.capacity AS 정원, p.applied_count AS 신청인원,
       (SELECT COUNT(*) FROM enrollments e WHERE e.post_id = p.id) AS 실제신청,
       (SELECT COUNT(*) - COUNT(DISTINCT e.member_id) FROM enrollments e WHERE e.post_id = p.id) AS 중복
FROM posts p
WHERE p.title LIKE '[13주차]%';
```

| 실험 화면 칸 | 뜻 |
| ------------ | -- |
| 모집글 번호 | 신청할 모집글 (여러 개는 쉼표) |
| 누가 | 서로 다른 회원 user01 ~ / user01 혼자 여러 번 |
| 요청 수 | 1 ~ 30 (같은 순간 출발) |
| 결과 | 도착 순서, **200 성공 · 409 거절 · 500 서버 오류**, 걸린 시간 |

## 4. 신청 API (단계 1)

### ① 컨트롤러 — EnrollmentApiController.java (신규)

```java
@RestController // [13주차] 단계 1 : 신청 API (Postman · 동시 신청 실험용)
@RequestMapping("/api/enrollments")
public class EnrollmentApiController {
    @Autowired
    private EnrollmentService enrollmentService;

    @PostMapping // POST /api/enrollments?postIds=3 (여러 개는 3,4) — 7주차 Basic 인증으로 로그인
    public Map<String, Object> enroll(@RequestParam List<Long> postIds, Principal principal) {
        int count = enrollmentService.confirm(principal.getName(), postIds); // 11주차 신청 확정 그대로
        return Map.of("username", principal.getName(), "message", count + "개 모집글 신청이 확정되었습니다.");
    }
}
```

**바구니(세션) 없이 번호만 받아 11주차 `confirm()` 을 그대로 부른다** → 검사 규칙도 같다.

### ② 서버 검사 — EnrollmentService 의 confirm() (이미 신청 검사 위)

API 는 화면(담기 버튼)을 거치지 않으므로 **일반 글 번호도 보낼 수 있다** → 서버에서 다시 검사한다.

```java
if (!post.isRecruit()) { // [13주차] 단계 1 : API 는 화면(담기 버튼)을 거치지 않는다 → 서버에서 다시 검사
    throw new IllegalStateException("모집글이 아닙니다 : " + post.getTitle());
}
if (enrollmentRepository.existsByMemberAndPost(member, post)) { // (기존) 이미 신청 검사
```

### ③ 409 응답 — ApiExceptionHandler (7주차 연습문제 ②)

```java
@RestControllerAdvice(assignableTypes = {MemberApiController.class, AdminApiController.class,
        EnrollmentApiController.class}) // [13주차] 신청 API 도 이 처리를 받는다
public class ApiExceptionHandler {
    ...
    @ExceptionHandler(IllegalStateException.class) // [13주차] 단계 1 : 정원 마감 · 이미 신청 → 409 Conflict
    public ResponseEntity<Map<String, String>> conflict(IllegalStateException e) {
        return ResponseEntity.status(HttpStatus.CONFLICT).body(Map.of("error", e.getMessage()));
    }
}
```

> ⚠ 내 저장소는 7주차에 `assignableTypes` 로 **적용 대상 컨트롤러를 정해 두었다.** 목록에 `EnrollmentApiController.class` 를 넣지 않으면
> 409 처리가 적용되지 않아 **500** 이 나온다. (PPT 오류 표의 "409 대신 500 '정원이 마감'" 과 같은 증상)

| 상황 | 상태 코드 | 본문 (JSON) |
| ---- | --------- | ----------- |
| 신청 성공 | 200 | `{"username":"user01","message":"1개 모집글 신청이 확정되었습니다."}` |
| 정원 마감 · 이미 신청 · 일반 글 | **409 Conflict** | `{"error":"정원이 마감되었습니다 : …"}` |
| 로그인 안 함 · 비밀번호 틀림 | 401 | (7주차) |

### Postman 으로 한 번 (Basic Auth → user01 / 1234)

| # | 요청 | 계정 | 실제 결과 |
| - | ---- | ---- | --------- |
| 1 | `?postIds=E` | user01 | 200 "1개 모집글 신청이 확정되었습니다." |
| 2 | 같은 요청 한 번 더 | user01 | 409 "이미 신청한 모집글입니다 : [13주차] 모집글 E …" |
| 3 | `?postIds=D` | user01 | 200 (D 정원 1 → 마감) |
| 4 | `?postIds=D` | user02 | 409 "정원이 마감되었습니다 : [13주차] 모집글 D …" |
| 5 | `?postIds=일반 글` | user02 | 409 "모집글이 아닙니다 : 일반 글" |
| 6 | `?postIds=E` | No Auth | 401 |

한 번씩 보내면 완벽하다 — 지난주까지라면 여기서 완성. **그런데 30명이 같은 순간 보내면?**

## 5. 30명이 동시에 (단계 2) — ⚠ 고장 4가지

`/rush.html` → 모집글 E · 서로 다른 회원 · 30 → 동시에 보내기 → 이어서 D 로 한 번 더 (아직 잠금 · UNIQUE 없음)

| 모집글 | 정원 | 성공 | 409 | 500 | SQL ③ 신청인원 · 실제 |
| ------ | ---- | ---- | --- | --- | --------------------- |
| E | 5 | **7** | 17 | **6** | 5 · **7** |
| D | 1 | **2** | 27 | **1** | 1 · **2** |

**실행 결과** — E (정원 5) 에 7명 성공, 500 도 6개

![잠금 없이 E 에 30명](docs/images/week13-nolock-e30.png)

**실행 결과** — D (정원 1) 에 2명 성공

![잠금 없이 D 에 30명](docs/images/week13-nolock-d30.png)

| # | 문제 | 보이는 모습 |
| - | ---- | ----------- |
| ① | **정원 초과** | 정원 5 에 7명 |
| ② | **숫자가 안 맞는다** | 신청인원 5 ↔ 실제 7 — 화면은 "마감 5/5" 라서 아무도 모른다 |
| ③ | **500 서버 오류** | 터미널 : `Deadlock found when trying to get lock` |
| ④ | **중복 신청** | user01 혼자 여러 번 → 같은 사람이 두 번 들어간다 (단계 3 에서 확실히 보인다) |

검사를 했는데 왜 통과했을까?

## 6. 경쟁 상태 (Race Condition)

신청 코드는 **읽기 → 검사 → 저장** (① 모집글 읽기 ② 마감인가? ③ 저장 · 인원 + 1) 이다.
두 요청이 ①을 **동시에** 하면 둘 다 "남은 자리 1" 을 보고 **둘 다 통과**한다.

```
          ① 읽기          ② 검사      ③ 저장 + 인원 고치기     결과
요청 A   남은 자리 1      통과 ✓      신청 저장, 인원 0 → 1    A 성공
요청 B   남은 자리 1      통과 ⚠      신청 저장, 인원 0 → 1    B 도 성공
         (A 아직 저장 전)
                 ↑ 이 사이의 "틈" 에 B 가 끼어든다          → 정원 1 에 2명, 인원 칸은 1
```

- **경쟁 상태** : 결과가 "누가 먼저 끝나나" 에 달린 상태
- **갱신 분실** : 둘 다 0 → 1 로 고쳐서, 두 번 더했는데 **한 번만 남는다** (문제 ② 숫자 불일치)
- 비유 : 마지막 빵 1개를 두 사람이 동시에 진열대에서 보고 "있네!" → 빵은 1개인데 영수증은 2장

### 코드 돋보기 : 500 의 정체 — 교착 상태 (Deadlock)

```
WARN  org.hibernate.orm.jdbc.error : Deadlock found when trying to get lock; try restarting transaction
ERROR dispatcherServlet : Request processing failed: org.springframework.dao.CannotAcquireLockException
      [update posts set applied_count=?, ... where id=?]          ← 신청 인원을 고치다가
```

- 두 트랜잭션이 **서로의 잠금을 기다린다** → MySQL 이 알아채고 **하나를 롤백 → 500**
- 잠금 코드를 안 썼는데 왜 잠금이 생겼나?
  - 신청 **INSERT** → **외래 키 검사** → 모집글 행에 **읽기 잠금**
  - 인원 **UPDATE** → **쓰기 잠금** 필요 → 서로 상대의 읽기 잠금이 풀리길 기다린다

| 잠금 | 걸리는 때 | 다른 사람은 |
| ---- | --------- | ----------- |
| 읽기 (공유) | 외래 키 검사, `FOR SHARE` | 함께 읽기 ✓ · 고치기 기다림 |
| 쓰기 (배타) | `UPDATE`, `FOR UPDATE` | 잠그고 읽기 기다림 · 고치기 기다림 |

## 7. 잠금 두 가지 — 낙관적 vs 비관적

- **낙관적 잠금** (공유 문서 비유) : A, B 둘 다 버전 7 을 연다 → A 저장 → 버전 8 → B 저장 → "버전 7 아니네!" → **실패, 다시 하세요**
- **비관적 잠금** (화장실 열쇠 비유) : A 가 열쇠를 들고 들어간다(FOR UPDATE) → B 는 **문 앞에서 기다린다** → A 가 나오면(커밋) B 가 **최신 상태**를 본다

| 구분 | 낙관적 잠금 (Optimistic) | 비관적 잠금 (Pessimistic) |
| ---- | ------------------------ | ------------------------- |
| 생각 | "충돌은 드물 것이다" | "충돌이 잦을 것이다" |
| JPA 코드 | 엔티티에 `@Version` | `@Lock(PESSIMISTIC_WRITE)` → `SELECT ... FOR UPDATE` |
| 언제 막나 | **저장할 때** (버전 비교) | **읽을 때** (잠금) |
| 늦게 온 사람 | 실패 → 다시 시도해야 함 | 기다렸다가 최신 값으로 처리 |
| 어울리는 곳 | 충돌이 드문 곳 (글 수정, 내 정보) | **충돌이 잦은 곳 (선착순)** |
| 대가 | 실패 처리 · 재시도 | 기다리는 시간 |

### 코드 돋보기 : 낙관적 잠금 실험 (교수자 실측, 실습에는 넣지 않는다)

`Post` 에 `@Version private int version;` 한 줄 → SQL 이 `update posts set ..., version=? where id=? and version=?` 로 바뀐다 (버전이 다르면 0줄 → 실패).

| E (정원 5) 에 30명 | 성공 | 실제 신청 | 500 | 결과 |
| ------------------ | ---- | --------- | --- | ---- |
| 잠금 없음 (단계 2) | 8~9 | 8~9 | 9 ~ 16 | 정원 초과 |
| 낙관적 (`@Version`) | 5 | 5 | 13 ~ 21 | 정원은 지키지만 절반 넘게 500 |
| **비관적 (단계 3)** | **5** | **5** | **0** | **정원 정확, 25명 "정원 마감"** |

→ 낙관적 잠금은 **단일 사용자가 본인 글 / 내 정보를 수정**하는 것처럼 동시에 고치는 일이 적은 곳에 쓴다.

## 8. 비관적 잠금 (단계 3)

### ① 잠그고 읽기 — PostRepository (맨 아래)

```java
// [13주차] 단계 3 : 비관적 잠금 = SELECT ... FOR UPDATE (먼저 잡은 트랜잭션이 끝날 때까지 다른 트랜잭션은 기다린다)
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM Post p WHERE p.id = :id")
Optional<Post> findByIdForUpdate(@Param("id") Long id);
```

(import : `java.util.Optional`, `org.springframework.data.jpa.repository.Lock`, `jakarta.persistence.LockModeType`)

| 구분 | `findById` (지금까지) | `findByIdForUpdate` (오늘) |
| ---- | --------------------- | -------------------------- |
| SQL | `select ... where id=?` | `select ... where id=? for update` |
| 다른 사람이 잠갔으면 | 바로 읽는다 | **끝날 때까지 기다린다** |
| 읽는 값 | 트랜잭션 시작 무렵의 값 | **최신 값** |
| 잠금 풀림 | - | 커밋 · 롤백할 때 (트랜잭션 끝) |

### ② 신청에 쓰기 — EnrollmentService 의 confirm() : 모집글 읽는 줄 하나만

```java
for (Long postId : postIds) {
    Post post = postRepository.findByIdForUpdate(postId) // [13주차] 단계 3 : 잠그고 읽는다 (다른 신청은 줄 서서 기다린다)
            .orElseThrow(() -> new IllegalStateException("삭제된 모집글이 바구니에 있습니다."));
    if (!post.isRecruit()) { … }
    if (enrollmentRepository.existsByMemberAndPost(member, post)) { … }
    if (post.isFull()) { … } // 이제 앞사람이 끝난 뒤의 "최신 남은 자리" 로 검사
```

**읽기 → 검사 → 저장이 한 사람씩 차례로** — 6장의 "틈" 이 사라진다.

| | 단계 2 (잠금 없음) | 단계 3 (잠금) |
| - | ------------------ | ------------- |
| 두 요청이 동시에 읽으면 | 둘 다 "남은 자리 1" | 한 명은 기다린다 |
| 두 번째 요청이 보는 값 | 옛날 값 (1) | 앞사람이 저장한 뒤의 값 (0) |
| 결과 | 정원 초과 | "정원이 마감되었습니다" |

### 잠금 테스트 (SQL ④ 초기화 → 재시작 → 같은 실험 → SQL ③)

| 모집글 | 정원 | 성공 | 409 | 500 | DB 인원 · 실제 |
| ------ | ---- | ---- | --- | --- | -------------- |
| D | 1 | **1** | 29 | **0** | 1 · 1 |
| E | 5 | **5** | 25 | **0** | 5 · 5 |

정원 정확 · 숫자 일치, **500 도 사라졌다** — 모두 줄을 서니 교착 상태가 없다.

**실행 결과** — E : 성공 5 · 거절 25 · 서버 오류 0

![잠금 후 E 에 30명](docs/images/week13-lock-e30.png)

**실행 결과** — D : 성공 1 · 거절 29 · 서버 오류 0

![잠금 후 D 에 30명](docs/images/week13-lock-d30.png)

### 코드 돋보기 : 줄 서기

```
Hibernate: select p1_0.id,p1_0.applied_count, ... from posts p1_0 where p1_0.id=? for update    ← 잠그고 읽기
```

- 앞사람이 **커밋해야 잠금이 풀린다** → 다음 사람은 앞사람이 올린 **최신 신청 인원**을 읽는다 → "틈" 이 없다
- **잠금의 대가 = 기다림** → 잠근 동안은 짧게, 잠근 채로 파일 · 메일 ✘ (12주차처럼 **커밋 뒤에**)
- MySQL 은 **50초** 넘게 기다리면 포기한다 (`innodb_lock_wait_timeout`)
- 결과가 **6개씩 묶여 도착**하는 것은 브라우저가 한 사이트에 연결을 6개 정도만 동시에 열기 때문

## 9. 그래도 중복 신청 — 스냅숏 읽기

SQL ④ 초기화 → `/rush.html` : 모집글 E · **user01 혼자 여러 번** · 5 (잠금은 있고 UNIQUE 는 아직 없음)

| 확인 | 결과 |
| ---- | ---- |
| 실험 화면 | **200 성공 5번** |
| SQL ③ : E 실제신청 | **5 (모두 user01) · 중복 4** |
| 신청인원 | 5 (남은 자리 0 — 다른 사람은 못 들어온다) |

![잠금만 있을 때 user01 혼자 5번](docs/images/week13-lock-user01-dup.png)

잠금으로 줄을 세웠는데 **"이미 신청" 검사가 통과**한다. (더블 클릭 · 새로고침 연타가 이런 상황)

### 코드 돋보기 : 스냅숏 읽기

MySQL 기본 격리 수준은 **REPEATABLE READ** — 한 트랜잭션 안에서는 같은 것을 읽으면 같은 값이 나오게 한다.

| 읽기 | 비유 | 보는 값 | `confirm()` 에서 |
| ---- | ---- | ------- | ---------------- |
| 보통 SELECT (스냅숏) | 첫 조회 때 찍은 **사진** | 사진 찍은 순간의 값 | 회원 조회, **이미 신청 검사** |
| 잠금 읽기 (`FOR UPDATE`) | **창밖**의 지금 모습 | 최신 (기다린 뒤) | 모집글 조회 → 정원 검사는 정확 |

- user01 의 ②번 요청은 ① 회원 조회 때 사진을 찍고(①번 신청이 아직 없을 때) → ② 모집글 FOR UPDATE 에서 기다렸다가 최신 값을 보지만
  → ③ 이미 신청 검사는 **옛날 사진**을 본다 → "신청 없음" → 또 저장
- **잠근 행(모집글)만 최신이다** — 다른 표(신청 내역)의 검사는 옛날 사진을 본다 → 이 구멍은 **DB 규칙으로 막자**

## 10. UNIQUE 제약으로 중복 막기 (단계 4)

### ① UNIQUE 제약 — Enrollment.java 의 @Table

```java
@Entity // [11주차] 단계 4 : 신청 내역 (회원 1명이 모집글 1개에 신청) : enrollments 테이블
@Table(name = "enrollments", uniqueConstraints = // [13주차] 단계 4 : 같은 회원 + 같은 모집글은 한 줄만 (DB 가 막는다)
        @UniqueConstraint(columnNames = {"member_id", "post_id"}))
@Data
public class Enrollment {
```

| 구분 | `existsBy...` (11주차) | UNIQUE (오늘) |
| ---- | ---------------------- | ------------- |
| 어디서 | 자바 코드 | **DB** |
| 동시에 오면 | 둘 다 통과할 수 있다 | **두 번째 INSERT 무조건 실패** |
| 역할 | 친절한 안내 | **마지막 방어선** |

SQL ④ 초기화 **먼저** → 재시작 → SQL ⑤ 로 제약 확인 (`member_id`, `post_id` 두 줄)

> ⚠ **중복 줄이 남은 채 재시작하면 제약 추가가 오류 메시지 없이 조용히 실패한다.** 직접 해 보니 로그에는 `alter table ... add constraint ... unique (member_id, post_id)` 가 찍히는데
> SQL ⑤ 결과는 비어 있었다. ④ 초기화 → 재시작하니 두 줄이 나왔다.

### ② 예외를 안내로 — confirm() 의 신청 내역 저장 줄을 try 로 감싼다

```java
try {
    enrollmentRepository.save(enrollment); // ① INSERT 신청 내역
} catch (DataIntegrityViolationException e) { // [13주차] 단계 4 : UNIQUE 위반 = 같은 신청이 동시에 들어왔다
    throw new IllegalStateException("이미 신청한 모집글입니다 : " + post.getTitle());
}
```

(import : `org.springframework.dao.DataIntegrityViolationException`)

| 흐름 | 결과 |
| ---- | ---- |
| UNIQUE 위반 → `DataIntegrityViolationException` | 그대로 두면 500 |
| → `IllegalStateException` 으로 바꿔 던지기 | 트랜잭션 롤백 (11주차와 같음) |
| → API | **409** "이미 신청한 모집글입니다" (단계 1 의 처리) |
| → 바구니 화면 | 빨간 안내 (11주차 `CartController` 의 처리) |

### 중복 테스트

| 실험 | 성공 | 409 | 500 | 실제 · 중복 |
| ---- | ---- | --- | --- | ----------- |
| user01 혼자 5번 | **1** | 4 "이미 신청" | 0 | 1 · 0 |
| D 에 30명 | 1 | 29 | 0 | 1 · 0 |
| E 에 30명 | 5 | 25 | 0 | 5 · 0 |

**실행 결과** — user01 : 1번 성공, 4번 "이미 신청"

![UNIQUE 후 user01 혼자 5번](docs/images/week13-unique-user01.png)

### 코드 돋보기 : UNIQUE 가 막는 순간 (실제 로그)

```
[재시작] alter table if exists enrollments add constraint UKk0aotdlinpd2ygatvr0ff53t5 unique (member_id, post_id)   ← ddl-auto 가 추가
[중복]   WARN HHH000247: ErrorCode: 1062, SQLState: 23000
         WARN Duplicate entry '2-2' for key 'UKk0aotdlinpd2ygatvr0ff53t5'                                         ← DB 가 거절
         → DataIntegrityViolationException → IllegalStateException → 롤백 → 409
```

| 지킬 것 | 지키는 장치 | 주차 |
| ------- | ----------- | ---- |
| 여러 개는 전부 or 전무 | `@Transactional` | 11 |
| 화면엔 확정된 사실만 | `@TransactionalEventListener` | 12 |
| **정원 (동시에 와도)** | **`FOR UPDATE`** | **13** |
| **중복 (동시에 와도)** | **UNIQUE 제약** | **13** |

**정원은 잠금이, 중복은 UNIQUE 가** 지킨다.

## 11. 실무 : 서버가 여러 대라면

DB 잠금 · UNIQUE 는 **DB 하나를 함께 쓰면 서버가 여러 대여도 동작**한다. 자바 `synchronized` 는 **서버 한 대 안에서만** 줄을 세우므로 ✘.

| 방법 | 줄 세우는 곳 | 서버 여러 대 |
| ---- | ------------ | ------------ |
| `synchronized` (자바) | 서버 한 대의 메모리 | ✘ 서버마다 따로 |
| `FOR UPDATE` (오늘) | DB 의 행 | ✓ |
| UNIQUE (오늘) | DB 의 인덱스 | ✓ |
| 분산 잠금 · 대기열 | 따로 둔 서버 (Redis 등) | ✓ (DB 부담도 줄인다) |

## 12. 전체 테스트 & 오류 해결

처음부터 다시 : SQL ④ 초기화 → D · E 30명 → user01 5번 → SQL ③

| 증상 | 원인 → 해결 |
| ---- | ----------- |
| 실험 화면 결과가 모두 404 · 405 | 신청 API 주소 확인 (`/api/enrollments`, POST) |
| 모두 401 | `13주차_동시성테스트.sql` ① 미실행 (user01 ~ user30 없음) |
| 409 대신 500 "정원이 마감" | `ApiExceptionHandler` 에 `IllegalStateException` 처리 누락 (내 저장소 : `assignableTypes` 에 `EnrollmentApiController` 누락) |
| 잠금을 넣었는데 정원 초과 | `confirm()` 이 아직 `findById` / `@Transactional` 이 빠졌다 |
| `findByIdForUpdate` 실행 오류 | `@Query` 의 `:id` 와 `@Param("id")` 이름 확인 |
| UNIQUE 를 넣었는데 중복 | 중복 줄이 남은 채 재시작 → 제약이 조용히 안 생김 → ④ 초기화 → 재시작 → ⑤ 확인 |
| 중복 신청이 500 | `DataIntegrityViolationException` 을 잡아 바꾸지 않았다 |

## 13. GIT 업로드

README 에 `13주차 동시성 제어 + 선착순 신청 완료` 를 적고 커밋 · 푸시한다.
**새 파일 3개**(`EnrollmentApiController`, `rush.html`, `rush.js`)가 커밋에 들어갔는지 확인한다.

## 수업에서 확인한 것 정리

| 용어 | 한 줄 뜻 | 비유 |
| ---- | -------- | ---- |
| 경쟁 상태 | 검사 → 저장 사이의 틈에 다른 요청이 끼어든다 | 마지막 빵을 둘이 동시에 "있네!" |
| 갱신 분실 | 둘 다 옛날 값으로 고쳐서 한 번이 사라진다 | 두 번 더했는데 1 |
| 교착 상태 | 서로의 잠금을 기다리다 멈춘다 → MySQL 이 하나를 롤백 | 좁은 골목 |
| 낙관적 잠금 | 저장할 때 버전을 비교, 늦은 사람은 실패 | 공유 문서 "다른 사람이 수정함" |
| 비관적 잠금 | 읽을 때 잠근다 (`FOR UPDATE`), 늦은 사람은 기다림 | 화장실 열쇠 |
| 스냅숏 읽기 | 보통 SELECT 는 첫 조회 때의 사진을 본다 | 사진 vs 창밖 |
| UNIQUE 제약 | 같은 줄은 DB 가 두 번 거절 — 마지막 방어선 | 출입 명부 |
| 잠그는 순서 | 여러 개는 모두 같은 순서로 잠근다 | 번호표 순서대로 |

> **동시성 버그는 동시에 보내 봐야 보인다 — 잠금으로 줄 세우고, 제약으로 마지막을 막는다**

---

# 13주차 과제

## 문제 — 신청기 개선하기 (잠그는 순서)

- 모집글 **F, G 를 함께** 신청 (`F,G`) — **짝수 번째 회원은 G, F 순서로** (실험 화면 : ☑ 짝수 번째는 거꾸로)
- 정원 30 으로 넉넉한데 **30명 중 10명 안팎이 500** (교착 상태)
- 힌트 : **모두 같은 순서로 잠그면 교착이 없다** — `TreeSet` (번호 순 정렬)

| # | 실험 | 기대 결과 |
| - | ---- | --------- |
| 1 | 고치기 전 거꾸로 섞기 · 30 | 500 이 7 ~ 13개 |
| 2 | 고친 뒤 같은 실험 | 30명 모두 성공, 500 없음 |
| 3 | SQL ③ | F · G 신청인원 30 = 실제 30 |

## 풀이 순서

### 1단계. 고치기 전 — 교착 상태 확인

단계 3 의 `FOR UPDATE` 는 **모집글마다** 잠그고, `confirm()` 은 받은 순서대로 `for` 를 돈다.

```
홀수 회원 (F,G) : F 🔒 → G 기다림          서로 상대가 쥔 열쇠를 기다린다
짝수 회원 (G,F) : G 🔒 → F 기다림          → 교착 → MySQL 이 하나를 롤백 → 500
```

**실행 결과** — 성공 19 · 거절 0 · **서버 오류 11** (터미널 : `Deadlock found when trying to get lock`, ErrorCode 1213)

![고치기 전](docs/images/week13-order-before.png)

### 2단계. 번호 순으로 잠그기 — EnrollmentService 의 confirm()

`for` 한 줄만 바꾼다. (import : `java.util.TreeSet`)

```java
// [13주차 연습문제 ①] 잠그는 순서 : TreeSet 으로 번호 순 정렬 → 모두 같은 순서로 잠그면 교착 상태가 없다
for (Long postId : new TreeSet<>(postIds)) {
    Post post = postRepository.findByIdForUpdate(postId) // [13주차] 단계 3 : 잠그고 읽는다 (다른 신청은 줄 서서 기다린다)
            .orElseThrow(() -> new IllegalStateException("삭제된 모집글이 바구니에 있습니다."));
```

| 포인트 | 이유 |
| ------ | ---- |
| `new TreeSet<>(postIds)` | `[4, 3]` 이든 `[3, 4]` 이든 **`[3, 4]`** 로 정렬 → 누구든 F → G 순서로 잠근다 |
| 두 번째 사람은 **첫 잠금(F)에서 줄만 선다** | 상대가 쥔 열쇠를 들고 기다리는 일이 없다 → 교착 없음 |
| `confirm()` 에서 고친다 | API 는 `List`(보낸 순서), 바구니는 `LinkedHashSet`(담은 순서) — **둘 다 지나는 곳**이라 한 번에 해결 |

```
홀수 회원 : F 🔒 → G 🔒 ✓
짝수 회원 : F 기다림 → F 🔒 → G 🔒 ✓          모두 같은 순서 → 줄만 선다
```

**실행 결과** — 30명 모두 성공 · 서버 오류 0

![고친 뒤](docs/images/week13-order-after.png)

## 결과 정리

| # | 실험 | 기대 결과 | 확인 |
| - | ---- | --------- | ---- |
| 1 | 고치기 전 거꾸로 섞기 · 30 | 500 이 7 ~ 13개 | ✅ 성공 19 · 500 11 |
| 2 | 고친 뒤 같은 실험 | 30명 모두 성공, 500 없음 | ✅ 성공 30 · 500 0 |
| 3 | SQL ③ | F · G 신청인원 30 = 실제 30 | ✅ 30 · 30 (고치기 전에도 19 · 19 로 숫자는 일치 — 롤백된 11명은 전부 or 전무) |

### 추가 · 수정한 파일

| 구분 | 파일 | 핵심 |
| ---- | ---- | ---- |
| 단계 0 | `static/rush.html`, `static/js/rush.js` | 제공 코드 그대로 (동시 신청 실험 화면) |
| 단계 1 | `controller/EnrollmentApiController.java` (신규) | `POST /api/enrollments?postIds=` → `confirm()` |
| 단계 1 | `controller/ApiExceptionHandler.java` | `IllegalStateException` → **409**, `assignableTypes` 에 신청 API 추가 |
| 단계 1 · 3 · 4 | `model/service/EnrollmentService.java` | `isRecruit()` 검사, **`findByIdForUpdate`**, UNIQUE 위반 → `IllegalStateException` |
| 단계 3 | `model/repository/PostRepository.java` | `@Lock(PESSIMISTIC_WRITE)` + `@Query` **`findByIdForUpdate`** |
| 단계 4 | `model/domain/Enrollment.java` | `@UniqueConstraint(columnNames = {"member_id", "post_id"})` |
| 연습 ① | `EnrollmentService.confirm()` | `for (Long postId : new TreeSet<>(postIds))` |

이 과제로 확인한 것은 **잠금이 줄을 세워 주더라도, 여러 개를 잠글 때 사람마다 순서가 다르면 서로 상대의 열쇠를 기다리는 교착 상태가 생긴다는 점**,
그리고 **모두 같은 순서(번호 순)로 잠그면 줄만 설 뿐 교착이 사라진다는 점**이다.
