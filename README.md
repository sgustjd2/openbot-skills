# OpenBot 스킬 모음

[OpenBot](https://openbot.run)을 설치하고, 에이전트를 만들고, 자동화와 팀 운영까지 하도록 돕는 한국어 스킬 7개입니다. Claude Code에서 평소 말로 요청하면 맞는 스킬이 불립니다.

유튜브 [오픈봇실전강의](https://www.youtube.com/@오픈봇실전강의)의 영상 30개를 모두 확인한 뒤 새로 쓰고, OpenBot v0.95.0 공식 문서·소스와 대조했습니다. (2026-12-24)

## 스킬 고르기

| 스킬 | 쓰는 때 |
|---|---|
| [openbot-setup](skills/openbot-setup/SKILL.md) | 설치·모델 연결 |
| [openbot-safety](skills/openbot-safety/SKILL.md) | 권한·비밀번호 |
| [openbot-agent](skills/openbot-agent/SKILL.md) | 지침·직무 만들기 |
| [openbot-automation](skills/openbot-automation/SKILL.md) | 예약·워크플로 |
| [openbot-connect](skills/openbot-connect/SKILL.md) | 파일·앱·메신저 |
| [openbot-team](skills/openbot-team/SKILL.md) | 여러 명 분업 |
| [openbot-operate](skills/openbot-operate/SKILL.md) | 백업·품질·비용 |

처음이라면 `setup` → `safety` → `agent` → `automation` 순서로 쓰면 됩니다.

## 이렇게 말하세요

```text
오픈봇 도커로 설치하는 거 도와줘
아침 브리핑 해 주는 비서실장 에이전트 만들어 줘
이 에이전트 권한이 안전한지 봐 줘
매일 8시 반에 이 사이트 바뀐 것만 알려 주는 루틴 만들어 줘
조사, 작성, 검토 담당으로 팀 짜 줘
오픈봇 백업하고 업데이트하는 순서 알려 줘
```

이름으로 직접 부를 수도 있습니다: `/openbot-agent`

## 모든 프로젝트에서 쓰기

```bash
git clone https://github.com/sgustjd2/openbot-skills.git
```

```bash
cd openbot-skills && mkdir -p ~/.claude/skills && for d in "$PWD"/skills/*/; do ln -sfn "${d%/}" ~/.claude/skills/; done
```

- 저장소와 연결되므로 `git pull`만 하면 모든 프로젝트에 반영됩니다.
- 폴더를 옮기면 두 번째 명령을 다시 실행하세요.
- 스킬에는 자동 실행 스크립트가 없습니다. 문서만 있습니다.

## 강의와 지금 버전이 다른 점

충돌하면 현재 버전을 따랐습니다.

- **루틴의 기억**: 강의는 실행마다 새 세션이라고 하지만, 지금은 이전 대화를 이어 갑니다.
- **WhatsApp**: 공식 에이전트 키가 기본이고, QR 번호 연결은 다른 방식입니다.
- **요금**: 강의의 달러 금액 대신 [공식 요금표](https://openbot.run/pricing)를 확인하세요.

강의에 없던 주의점도 넣었습니다. Windows·Linux의 `워크스페이스만`에서는 일부 백업 모델이 건너뛰어집니다.

## 강의와 스킬 연결

| 강의 | 스킬 |
|---|---|
| [01 시작법](https://youtu.be/vznkXUhvtB0) | setup |
| [02 작동 원리](https://youtu.be/w2olJtZnHCg) | setup |
| [03 권한 3단계](https://youtu.be/mSDPdwb3QBY) | safety |
| [04 설치](https://youtu.be/bWzGO6JWang) | setup |
| [05 지시문](https://youtu.be/JB2H2LqGZmQ) | agent |
| [06 파일·브라우저](https://youtu.be/4po4pRKuUW4) | connect, safety |
| [07 메모리·스킬](https://youtu.be/TOl8AIFC-IQ) | agent |
| [08 루틴](https://youtu.be/-WXRPEFuN-g) | automation |
| [09 워크플로·연결](https://youtu.be/olwl7GfdMYo) | automation, connect |
| [10 채널·분업](https://youtu.be/E9dn4UVQg4c) | team |
| [11 인수인계·검토](https://youtu.be/LCk7cBKFRQw) | team |
| [12 충돌·반복](https://youtu.be/gGCksDNZHIY) | team |
| [13 비서실장](https://youtu.be/4U5En2awYhY) | agent |
| [14 마케팅·영업](https://youtu.be/qaELb6JXvyQ) | agent |
| [15 매장·시장조사](https://youtu.be/BrLA5cXGy4Q) | agent |
| [16 연구·개발](https://youtu.be/MHJg-n_u2qk) | agent |
| [17 보안·라이선스](https://youtu.be/LU0T3mBePYY) | safety, setup |
| [18 품질·비용](https://youtu.be/N_v4d1Yf2V0) | operate |
| [19 서버·30일](https://youtu.be/-lASO47alUo) | operate |
| [n8n·Make 비교](https://youtu.be/iaxmoLGXRe4) | setup |
| [10분 완성](https://youtu.be/qXpF8WZPKfc) | setup |

쇼츠 9개: [FAQ](https://youtu.be/zimyQD2EIpk), [SNS 초안](https://youtu.be/-PNY76Bt43o), [PDF·엑셀](https://youtu.be/_SyYmin7qMI), [아침 브리핑](https://youtu.be/qwG10HYgo50), [첫 세팅](https://youtu.be/ZABoVR5BKEo), [안전](https://youtu.be/Y-vURn2wsTY), [시작법](https://youtu.be/goM6UaYkDdg), [윈도우 경고](https://youtu.be/CI2U-Cvn5VA), [v0.89 기능](https://youtu.be/QilNyOZrxoI)

## 알아 두기

- 비공식 자료입니다. OpenBot과 강의 채널이 만들거나 보증하지 않습니다.
- 문장은 새로 썼습니다. 반려 코드, 근거 등급, 폴더 이름, 목표 수치는 강의의 제안을 따랐습니다.
- 자세한 설명은 원본 영상을 보세요.
- OpenBot은 자주 바뀝니다. 문서와 화면이 다르면 화면을 따르세요.
- 결제, 발송, 삭제, 비밀번호 입력은 사람이 합니다.

이 저장소의 글은 [MIT 라이선스](LICENSE)입니다. OpenBot과 강의 영상에는 적용되지 않습니다.
