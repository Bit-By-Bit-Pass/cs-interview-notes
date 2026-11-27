# [Spring MVC]

> 📂 파트: `Backend` · ✍️ 작성자: `손주영` · 📅 작성일: `2026.06.23`

## 🎯 핵심 요약 (면접용)

### 한 줄 정의

- 사용자의 HTTP 요청을 Model, View, Controller 세 가지 역할로 분리하여 처리하는 웹 애플리케이션 계층 프레임워크

### 30초 멘트
> 면접에서 그대로 말할 답변 (정의 → 동작 방식 → 내 경험 연결)

Spring MVC는 사용자 HTTP 요청 처리 과정을 Model, View, Controller로 분리하여 처리하는 프레임워크입니다. DispatcherServlet에서 HTTP 요청을 받아 적절한 Controller로 위임하는 Front Controller 패턴 기반으로 동작합니다. 저는 Java 기반 Spring 서버 프로젝트에서 MVC 패턴을 기반으로 RESTful API 서버를 구축해왔습니다.

## 📖 개념 정리

**무엇인가**

- 사용자의 HTTP 요청을 Model, View, Controller 역할로 분리하여 로직을 처리하는 스프링 프레임워크 모듈
- 개발자가 HTTP 요청 파싱, 세션 및 쓰레드 관리를 직접 할 필요 없이 비즈니스 로직 구현에만 집중할 수 있도록 표준 규격 제공

**왜 쓰는가**

- MVC 패턴 이전에는 하나의 파일에 HTML과 서버 로직이 뒤섞여 있어서 유지보수성이 좋지 않았음
- 화면과 로직을 분리함으로써 각각에 대한 병렬 개발과 유지보수 및 단위 테스트가 용이해짐

**어떻게 동작하나**

```
Client 요청 → DispatcherServlet → HandlerMapping → HandlerAdapter → Controller → ViewResolver → 응답 반환
```

## ⚖️ 장단점 & 비교

**장점**

- 공통 로직을 한 곳에서 제어
- 화면과 로직의 분리로 둘 중 한 부분을 수정해야 할 때 다른 부분을 건드리지 않아도 됨 → 유지보수 용이

**단점**

- 요청 1개당 쓰레드를 1개 할당하기 때문에 대규모 동시 접속 발생 시 쓰레드 풀 고갈로 인한 병목 현상 발생 가능

**비교: Spring MVC vs WebFlux**

|  | Spring MVC | WebFlux |
| --- | --- | --- |
| 처리 방식 | 동기 / 블로킹 | 비동기 / 논블로킹 |
| 쓰레드 모델 | 요청당 쓰레드 1개 | 고정 쓰레드로 요청 돌려막기 |

## 🔗 내 프로젝트 연결

- 대부분의 Java 기반 Spring 서버 프로젝트에서 MVC 패턴을 활용하였습니다.

## ❓ 꼬리 질문 (3개 이상)

**Q1. Spring MVC 구성 요소에 대해 설명하세요.**

- **DispatcherServlet**: 서블릿 컨테이너에서 HTTP 프로토콜을 통해 들어오는 모든 request를 제일 앞단에서 중앙집중식으로 처리
- **HandlerMapping**: 클라이언트의 request URL을 어떤 컨트롤러가 처리해야 할지 찾아서 DispatcherServlet에게 전달
- **Controller**: 실질적 요청 처리 담당. 모델의 처리 결과를 담아 DispatcherServlet에게 반환
- **ViewResolver**: View 결정

**Q2. MVC는 어떠한 흐름으로 요청을 처리하는지 설명하세요.**

1. 클라이언트에서 URL을 통해 요청 전송
2. DispatcherServlet이 HandlerMapping으로부터 요청을 처리할 Controller를 반환받음
3. DispatcherServlet이 HandlerAdapter에게 요청 처리 위임
4. HandlerAdapter는 요청에 해당하는 Controller에게 요청 전달
5. Controller는 요청에 대한 로직을 처리하고 View 이름 반환
6. DispatcherServlet은 ViewResolver를 통해 반환할 View를 받음
7. DispatcherServlet은 View에게 데이터 전달
8. 데이터가 추가된 View 반환

## 💬 받은 질문 기록 (스터디 후 작성)

| 질문 | 질문자 | 내 답변 | 답변 평가 |
| --- | --- | --- | --- |
|  |  |  |  |

## 🔍 더 알아보기 (선택)

-
