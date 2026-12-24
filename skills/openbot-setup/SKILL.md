---
name: openbot-setup
description: "Use when OpenBot을 설치·로그인·모델 연결하거나 첫 에이전트를 만들 때('오픈봇 설치', '도커', '요금', '폰 연결'). Do not use for 권한 설정·루틴·팀 구성."
license: MIT
metadata:
  author: sgustjd2
  version: "1.0.0"
  tags: [openbot, install, docker, provider]
---

# OpenBot 설치와 첫 에이전트

기준: v0.95.0 · 2026-12-24 확인. 거의 매일 갱신되므로 화면이 다르면 현재 화면을 따른다.

## Purpose

설치할 곳을 정하고, 모델 하나를 연결해, 첫 에이전트가 파일을 만드는 것까지 확인한다.

## Prerequisites

- OpenBot 계정으로 쓸 이메일
- AI 구독 또는 API 키 하나 (ChatGPT, Claude 등)
- 데스크톱은 macOS 13+, Windows 10+ x64, Linux. 서버는 Docker 또는 Linux

## Instructions

1. 먼저 묻는다: 어디서 돌릴지, 회사 일인지, 어떤 AI 구독이 있는지.
2. 설치 방식을 고른다.

   | 상황 | 방식 |
   |---|---|
   | 처음 써 봄 | 데스크톱 앱 |
   | 늘 켜 둔 컴퓨터가 있음 | Docker·Linux 서버 |
   | 서버 관리가 싫음 | 유료 호스팅 |

   Docker 에이전트는 `/data` 안에서 일한다. 내 컴퓨터의 파일과 앱은 보지 못한다. 자주 끄는 노트북에서는 Docker도 함께 멈춘다.

3. [설치 방법](references/install.md)대로 설치한다. 주소는 `openbot.run`이다. `open.bot`과 `openbot.org`는 다른 제품이다.
4. [모델 연결](references/providers.md)에서 제공자를 **하나만** 연결한다. 로그인은 사용자가 직접 한다.
5. 책임이 하나뿐인 첫 에이전트를 만든다. 이름, 직함, 지침을 채운다.
6. 아래 시험 요청을 보내고 결과 파일을 직접 연다.
7. 비용과 라이선스를 [비용](references/cost.md)에서 확인한다.

## Examples

첫 시험 요청:

```text
Shared 폴더에 hello.md를 만들어 줘.
내용은 오늘 날짜와 네 역할 한 줄이야.
끝나면 파일의 전체 경로와 확인한 방법을 알려 줘.
```

완료 기준: `단계 보기`에 파일 작업이 보이고, 파일이 실제로 열린다.

## Troubleshooting

Error handling: 오류 문장을 그대로 읽고, 한 번에 한 가지만 바꿔 다시 시도한다.

- **에이전트 CLI 설정이 필요하다고 나옴**: `codex --version` 또는 `claude --version`을 확인하고 로그인한 뒤 앱을 완전히 껐다 켠다.
- **Windows 경고 화면**: 주소가 `openbot.run`인지 다시 보고, 맞으면 추가 정보 → 실행을 고른다.
- **Linux에서 바로 꺼짐**: 동봉된 AppArmor 프로필을 설치한다. `--no-sandbox`는 쓰지 않는다.
- **Docker가 멈춤**: `docker logs openbot`을 본다. `seccomp.json` 누락이 흔하다.
- **예전 버전으로 되돌린 뒤 안 켜짐**: 새 버전이 바꾼 DB는 옛 버전이 열지 못한다. 새 이미지를 쓴다.

## Limitations

- 로그인 코드·비밀번호 입력과 결제는 사용자가 한다.
- 요금은 자주 바뀐다. 금액을 외워 답하지 말고 `openbot.run/pricing`을 확인한다.
- 이미 운영 중인 설치는 백업을 확인하기 전에 업데이트하거나 다시 만들지 않는다.
