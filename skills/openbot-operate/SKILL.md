---
name: openbot-operate
description: "Use when 돌고 있는 OpenBot을 백업·업데이트·점검하거나 품질과 비용을 따질 때('백업', '서버', '30일 도입', 'ROI'). Do not use for 첫 설치나 새 지침 작성."
license: MIT
metadata:
  author: sgustjd2
  version: "1.0.0"
  tags: [openbot, operations, backup, quality]
---

# OpenBot 운영

기준: v0.95.0 · 2026-12-24 확인. 화면이 다르면 현재 화면을 따른다.

## Purpose

이미 돌고 있는 OpenBot을 안전하게 유지하고, 계속 맡길 일과 줄일 일을 숫자로 정한다.

## Prerequisites

- 설치 형태와 현재 버전
- 최근 실행 결과 10건 정도
- 백업을 둘 별도 디스크나 컴퓨터

## Instructions

1. 상태부터 읽는다. 아직 아무것도 바꾸지 않는다.
2. 요청에 맞는 안내를 고른다.
   - 백업·업데이트·이전: [서버와 백업](references/server-backup.md)
   - 결과가 믿을 만한지: [품질과 비용](references/quality-cost.md)
   - 처음 한 달 계획: [30일 도입](references/roadmap.md)
3. 바꾸기 전에 멈추는 시간, 영향, 되돌릴 방법을 알리고 승인받는다.
4. 바꾼 뒤 버전, 로그인, 에이전트, 루틴을 확인한다.
5. 결과는 증거와 함께 보고한다.

## Examples

상태 확인:

```bash
docker ps --filter name=openbot
docker exec <컨테이너> openbot status
docker logs --tail 50 <컨테이너>
```

보고 형식:

```text
상태: 정상 / 주의 / 중단
근거: 확인한 명령이나 파일
영향: 멈춘 루틴과 사람
다음: 내가 할 일 / 사용자가 정할 일
```

## Troubleshooting

Error handling: 업데이트나 복원이 실패하면 데이터 볼륨을 지우지 말고 로그와 버전부터 남긴다.

- **서버가 offline**: 컨테이너 상태, 로그인, 인터넷 연결 순서로 본다.
- **계속 재시작함**: 로그의 첫 오류를 찾는다. 더 새 버전이 해결책일 수 있다.
- **구버전에서 안 열림**: 업데이트 전 백업을 복원하거나 새 버전으로 돌아간다.
- **느림**: 상태의 남은 메모리와 동시에 도는 작업 수를 본다.
- **업데이트 뒤 도구가 사라짐**: Docker에서 `/data` 밖에 설치한 것은 없어진다.

## Limitations

- 이 스킬은 삭제, 복원, 서버 이전을 승인 없이 실행하지 않는다.
- 백업 파일에는 로그인과 키가 들어 있다. 공유하거나 저장소에 올리지 않는다.
- 비용 계산은 참고용이다. 실제 청구는 각 서비스에서 확인한다.
