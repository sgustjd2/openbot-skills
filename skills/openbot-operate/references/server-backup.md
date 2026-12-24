# 서버와 백업

## 무엇을 백업하나

| 설치 | 대상 |
|---|---|
| Docker | `/data` 볼륨 전체 |
| Linux 서버 | 아래 두 경로 |
| 데스크톱 | 앱 데이터와 `~/OpenBot` |

Linux 서버의 두 경로는 `/var/lib/openbot`과 `/srv/openbot-hosted`다. DB만 복사하면 암호화된 데이터를 열지 못할 수 있다. 반드시 OpenBot을 멈추고 전체를 한 묶음으로 복사한다.

다른 서버의 백업을 Linux 서버에 복원할 때는 `/srv/openbot-keyring`의 예전 사본이 방해할 수 있다. [공식 안내](https://github.com/openbot-hub/openbot/blob/main/docs/self-hosted-server.md)를 보고 진행한다.

## Docker 백업 예

멈추는 동안 루틴과 채팅이 중단되므로 먼저 승인받는다.

```bash
docker volume ls | grep openbot
docker stop <컨테이너>
docker run --rm -v <볼륨>:/data:ro -v "$PWD":/backup alpine tar czf /backup/openbot-data.tgz -C /data .
docker start <컨테이너>
tar tzf openbot-data.tgz | head
```

파일을 다른 디스크로 옮기고 접근을 제한한다. 분기마다 시험용 볼륨에 풀어 파일이 온전한지 본다. 원본과 복원본을 같은 계정으로 동시에 켜지 않는다.

## Docker 업데이트

1. 변경 내용을 읽고 백업한다.
2. 고정한 이미지 버전을 바꾼다.
3. `docker compose pull && docker compose up -d`를 실행한다.
4. `openbot status`와 짧은 채팅, 테스트 루틴을 확인한다.

새 버전을 켠 뒤에는 이미지 태그만 옛날로 돌리지 않는다. DB가 이미 바뀌었을 수 있다.

## 어디서 돌릴까

- 필요할 때만: 내 컴퓨터
- 항상, 직접 관리: Docker나 Linux 서버
- 항상, 관리 없이: 호스팅
