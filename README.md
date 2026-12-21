# lesson-note

강의 폴더의 실습 스크립트(`v##_*.py`)를 읽고, 개념 요약과 복습 퀴즈 5문제가 담긴 `NOTE.md`를 만들어 주는 Claude Code 플러그인입니다.

## 설치

Claude Code에서 아래 두 명령을 입력합니다.

```
/plugin marketplace add <your-github-id>/lesson-note
/plugin install lesson-note@lesson-note
```

GitHub를 거치지 않고 내 컴퓨터의 폴더에서 바로 설치하려면 첫 줄 대신 폴더 경로를 넣습니다.

```
/plugin marketplace add <이 폴더의 경로>
```

## 사용법

```
/lesson-note:lesson-note 07_groq
```

- 인자로 강의 폴더 경로를 넘깁니다. 비워 두면 현재 폴더를 씁니다.
- 명령 대신 "07_groq 강의 노트 만들어줘"처럼 말해도 동작합니다.
- 결과는 대상 폴더 안의 `NOTE.md`에 저장됩니다.

## 만들어지는 NOTE.md

- **파일별 정리**: 스크립트마다 핵심 개념 2~3개와 주요 함수·라이브러리
- **전체 흐름**: 폴더에서 어떤 순서로 무엇을 배우는지
- **복습 퀴즈**: 객관식 3문제와 코드 빈칸 2문제
- **정답과 해설**: 맨 아래 접기(`<details>`) 안에 들어 있음

## 안전 규칙

- 스크립트는 읽기만 합니다. 실행, `pip install`, API 호출을 하지 않습니다.
- `.env` 파일은 열지 않습니다.
- `NOTE.md`가 이미 있으면 덮어쓰기 전에 확인을 받습니다.

## 폴더 구조

```
.
├── .claude-plugin/
│   └── marketplace.json
├── lesson-note/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── skills/
│       └── lesson-note/
│           └── SKILL.md
└── README.md
```
