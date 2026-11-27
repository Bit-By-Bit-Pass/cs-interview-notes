<div align="center">

# 면접을 위한 CS 지식 스터디
### CS Interview Notes

> *가장 무서운 순간은 항상 **시작하기 직전**입니다.<br>그 후에는 모든 것이 나아지기만 할 겁니다.* — 스티븐 킹

[![SSAFY 14th GUMI](https://img.shields.io/badge/SSAFY-14%EA%B8%B0%20GUMI-blue?style=flat-square)](https://www.ssafy.com/)
![Start](https://img.shields.io/badge/Start-2026.06.12-green?style=flat-square)
![Discord](https://img.shields.io/badge/Discord-22%3A00-5865F2?style=flat-square&logo=discord&logoColor=white)

</div>

---

## 📌 Study Info

- **스터디 시작일** : 2026.06.12(금) ~
- **스터디 장소** : 디스코드
- **스터디 시간** : 주 6일 (일요일 제외), 22:00
- **스터디 구성원** : 오우택 (Android + AI), 손주영 (Backend + AI)

---

## 파트 운영 방식 (공통 CS / 개인 맞춤)

### 🟦 공통 CS 파트
- 둘이 같은 주제를 공부하고 발표 · 질문
- 과목: **데이터베이스, 운영체제, 네트워크, 자료구조**

### 🟥 개인 맞춤 파트
- 자소서/포트폴리오 기반 기술 정리, 직무별 심화
- 오우택: **Android** / 손주영: **Backend**

### 🟨 복습 파트
- 주간 복습, 12주차 전체 복습 · 모의 질문 · 약점 보완

---

## 📅 주간 스터디 운영 흐름

| 요일 | 내용 |
| --- | --- |
| 월 · 수 · 금 | **공통 CS** 주제 1개 정리 |
| 화 · 목 | **개인 맞춤** CS — 기술 선택 이유 / 고도화 방향 정리 |
| 토 | **주간 복습** (절대 건너뛰지 않기) |
| 일 | 휴식 |

> 진행 흐름: 주차별 주제 선정 → 각자 공부 → 발표 → 질문 → 보충 설명

### 개인 루틴
- 하루 30분 이내로 정리
- 매일 저녁 소리 내어 **30초 답변**으로 마무리

---

## 🗓️ 12주 커리큘럼

| 구분 | 주차 | 내용 |
| --- | --- | --- |
| 공통 CS | 1~11주 | 운영체제, 데이터베이스, 자료구조, 네트워크 |
| 개인 맞춤 | 1~11주 | 자소서/포트폴리오 기반 기술 정리, 직무별 심화 |
| 복습/보완 | 12주 | 전체 복습, 모의 질문, 약점 보완 |

| 과목 | 서브 주제 수 | 진행 주수 |
| --- | --- | --- |
| 데이터베이스 | 9개 | 3주 |
| 운영체제 | 9개 | 3주 |
| 네트워크 | 9개 | 3주 |
| 자료구조 | 6개 | 2주 |
| 전체 복습/보완 | - | 1주 |

---

## 📚 CS 지식 정리

| 파트 | 과목 | 주제 | 오우택 | 손주영 |
| --- | --- | --- | :---: | :---: |
| 공통 CS | DB | 트랜잭션 & ACID | [📝](공통CS/DB/트랜잭션_ACID/ohwootaek.md) | [🚧](공통CS/DB/트랜잭션_ACID/Sonjuyeong.md) |
| 공통 CS | DB | Index | [📝](공통CS/DB/Index/ohwootaek.md) | |
| 개인 맞춤 | Android | Coroutine | [📝](개인맞춤/Android/Coroutine/ohwootaek.md) | - |
| 개인 맞춤 | Backend | Spring MVC | - | [📝](개인맞춤/Backend/Spring_MVC/Sonjuyeong.md) |

> 📝 작성 완료 · 🚧 작성 중

---

## ❓ Q&A Bank

| 질문 | 출처 | 난이도 | 답변 가능 여부 |
| --- | --- | --- | --- |
| suspend 함수란? | 스터디 | 중 | ✅ |
| 3-Way Handshake 과정 설명 | 스터디 | 하 | ✅ |
| 인덱스를 쓰면 항상 빨라지나? | 면접 후기 | 상 | ⬜ |

---

## 📁 폴더 구조

```
cs-interview-notes
├── 공통CS
│   ├── DB
│   │   └── 주제명/이름.md
│   ├── 운영체제
│   ├── 네트워크
│   └── 자료구조
├── 개인맞춤
│   ├── Android
│   └── Backend
├── 복습
│   └── n주차/이름.md
└── TEMPLATE.md
```

- 파일 경로: `파트/과목/주제명/이름.md` (주제명 띄어쓰기는 `_`로)
- 정리는 [TEMPLATE.md](TEMPLATE.md) 형식을 따라 작성

---

## ✍️ 스터디 규칙

### 공통
1. 발표자는 본인 파트를 **완벽히 이해한 후** 설명
2. 발표자는 기술 면접 **예상 질문 2개 이상** 준비
3. 질문 받은 사람은 **즉답 연습** (생각 시간 10초)
4. 모든 질문 · 답변은 노션과 md의 `💬 받은 질문 기록`에 기록
5. 결석 시(준비 못 해온 것 포함) 본인 파트 정리본 업로드

### 역할
- **발표자** : 주제 깊이 공부 → md 정리 → 5~10분 발표
- **질문자** : 같은 주제에서 2~4개 질문 준비 → 발표자에게 질문
- **보충** : 질문자나 다른 사람이 추가 내용 공유

### 벌칙 · 보상
- 2회 불참 시 → ☕ 커피 1잔

<br>

### Commit 규칙
> `[과목] 주제명 / 작성자` 형식으로 작성

- **터미널에서 작성법:**
  ```bash
  git commit -m "[DB] 트랜잭션 & ACID / ohwootaek"
  ```
- **과목 작성법 통일:**
  - `[DB]` - 데이터베이스
  - `[OS]` - 운영체제
  - `[NW]` - 네트워크
  - `[DS]` - 자료구조
  - `[AOS]` - Android
  - `[BE]` - Backend
  - `[REV]` - 복습
  - `[ETC]` - 그 외 (README, 템플릿 등)

<br>

### Pull Request(PR) 규칙
> PR 제목: `[아이디] O월 O일 CS 정리`

- **예시)**
  - `[ohwootaek] 8월 30일 CS 정리`
- **Comment :**
  - 오늘 정리한 주제에 대한 간단한 회고 (어려웠던 점, 새로 알게 된 점, 받은 질문 등)

<br>

### 리뷰 규칙
- **(예시)**
- 이 부분 설명이 정말 깔끔한 것 같아요!
→ 잘했다고 생각하는 부분 / 인사이트

- 30초 멘트에 이 키워드를 넣으면 어떨까요?
→ 답변 구조, 키워드 개선 제안

- 이 부분은 어떤 의미인지 궁금해요!
→ 이해가 안 가는 부분 질문 (= 꼬리 질문 후보)

- 이 개념은 이런 자료도 있더라고요!
→ 다른 관점 / 자료 공유

<br>

---

> 스터디에 참여하는 멤버

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/WooTaek-Oh">
        <img src="https://avatars.githubusercontent.com/WooTaek-Oh?v=4" width="100px;" alt="WooTaek-Oh_profile"/>
        <br/>
        <sub><b>오우택</b></sub>
        <br/>
        <sub>Android + AI</sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Son-juyeong">
        <img src="https://avatars.githubusercontent.com/Son-juyeong?v=4" width="100px;" alt="Son-juyeong_profile"/>
        <br/>
        <sub><b>손주영</b></sub>
        <br/>
        <sub>Backend + AI</sub>
      </a>
    </td>
  </tr>
</table>
