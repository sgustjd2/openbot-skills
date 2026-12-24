---
name: openbot-agent
description: "Use when OpenBot 에이전트의 지침·메모리·스킬을 쓰거나 직무를 만들 때('AGENTS.md', '비서실장', '지시문'). Do not use for 설치·예약 실행·다중 에이전트 협업."
license: MIT
metadata:
  author: sgustjd2
  version: "1.0.0"
  tags: [openbot, agent, instructions, memory]
---

# OpenBot 에이전트 설계

기준: v0.95.0 · 2026-12-24 확인. 화면이 다르면 현재 화면을 따른다.

## Purpose

한 가지 책임을 가진 에이전트를 만들고, 붙여 넣을 지침과 첫 업무 요청을 완성한다.

## Prerequisites

- 연결된 모델 하나
- 맡길 반복 업무와 그 결과물 예시

## Instructions

1. 다음을 묻는다: 결과물, 볼 자료, 혼자 정해도 되는 것, **절대 하면 안 되는 일 3가지**, 합격 기준.
2. 알맞은 역할이 있으면 아래에서 고른다.
   - [비서실장](references/role-chief-of-staff.md)
   - [콘텐츠·영업](references/role-content-sales.md)
   - [매장·시장조사](references/role-store-market.md)
   - [연구·개발](references/role-research-dev.md)
3. [지침 틀](references/templates.md)을 채워 에이전트 설정의 `지침`에 넣는다.
4. 알려 줄 내용을 맞는 곳에 둔다.

   | 내용 | 둘 곳 |
   |---|---|
   | 항상 지킬 규칙 | 지침 |
   | 오래 갈 사실 | 메모리 |
   | 반복 절차 | 스킬 |
   | 이번만의 조건 | 채팅 |

5. 업무 요청은 결과, 자료, 제약, 저장 위치, 확인 지점 다섯 가지를 적는다.
6. 작은 실제 업무로 시험하고 `단계 보기`와 파일을 확인한다.
7. 틀린 점은 지침 **한 줄만** 고쳐 다시 시험한다.
8. 세 번쯤 잘되면 [스킬](references/memory-skills.md)로 만든다.

## Examples

```text
[결과] 신입이 5분 안에 읽을 회의 요약 1쪽
[자료] Shared/meeting/2026-12-24.md 만 사용
[제약] 원본 수정 금지. 모르는 것은 "미확인"으로 표시
[저장] Shared/meeting/2026-12-24-summary.md
[확인] 결정 사항 목록을 먼저 보여 주고 내 답을 기다려
```

## Troubleshooting

Error handling: 결과가 틀리면 모델을 바꾸기 전에 요청에 빠진 칸이 있는지 확인한다.

- **길고 엉뚱함**: 독자와 분량을 적고 범위 밖의 일을 명시한다.
- **예전 이야기를 섞음**: 새 스레드를 쓰거나 에이전트 설정의 `새 채팅`을 시작한다.
- **규칙을 자꾸 잊음**: 채팅에만 말한 규칙인지 보고 지침으로 옮긴다.
- **틀린 사실을 기억함**: 메모리 목록에서 직접 고치거나 지운다.
- **원본을 덮어씀**: 날짜가 붙은 새 파일 저장을 지침에 넣는다.

## Limitations

- 좋은 지침도 권한을 대신하지 않는다. 발송·삭제·결제는 권한과 승인으로 막는다.
- 전문 분야 결과는 사람이 원문과 대조한다.
