# 설치 방법

## 데스크톱

1. `https://openbot.run/download`에서 운영체제에 맞는 파일을 받는다.
2. 설치하고 이메일로 로그인한다.
3. 루틴을 쓸 컴퓨터라면 설정 → 앱 동작 → `이 컴퓨터를 절전 모드로 전환하지 않기`를 켠다.
4. 덮개를 닫거나 직접 재우면 이 설정과 상관없이 멈춘다.

## Docker

```bash
mkdir -p openbot && cd openbot
curl -fsSLO https://raw.githubusercontent.com/openbot-hub/openbot/main/docker/compose.yaml
curl -fsSLO https://raw.githubusercontent.com/openbot-hub/openbot/main/docker/seccomp.json
docker compose up -d
docker compose exec openbot openbot login
```

- 운영용은 `latest` 대신 버전을 고정한다. compose 파일도 같은 태그의 것을 받는다.
- 데이터는 전부 `/data` 볼륨에 있다. 볼륨을 지우면 대화와 로그인도 사라진다.
- `seccomp.json`, 공유 메모리 1GB, 종료 대기 60초는 빼지 않는다.
- `--privileged`나 `seccomp=unconfined`로 우회하지 않는다.
- Docker 소켓과 홈 폴더를 컨테이너에 연결하지 않는다.
- 열어 둘 포트는 없다. 앱이나 `https://openbot.run/app`에서 서버를 고른다.

## Linux 서버

데스크톱 앱에서 `서버 추가` → `기타 옵션`을 열고, 다른 컴퓨터용 설치 명령을 복사한다. 명령에는 15분짜리 일회용 등록 값이 들어 있으니 공유하지 않는다.

```bash
openbot status
sudo openbot update
```

## 휴대폰

폰은 원격 화면이고 파일은 서버나 PC에 생긴다. 서버의 연결 QR은 2분 뒤 만료된다.

```bash
docker exec -it openbot openbot mobile-connect
```

컨테이너 이름은 `docker ps`로 확인한다. compose로 만들면 `openbot-openbot-1`처럼 다를 수 있다.

## 확인

- `openbot status`에 버전과 `online`이 보인다.
- 앱의 서버 목록에 같은 서버가 보인다.
- 시험 메시지에 답이 온다.
