# 젠킨스 설치 및 세팅

이미지 다운로드

`docker pull jenkins/jenkins`

Jenkins 실행

```
docker run -d -p 8080:8080 -p 50000:50000 \
  --name jenkins-server \
  --restart=on-failure \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk17
```

`docker stop jenkins-server; docker rm jenkins-server; docker run -d -p 8080:8080 -p 50000:50000 --name jenkins-server --restart=on-failure -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk17`

- [젠킨스 도커 허브](https://hub.docker.com)
- [젠킨스 도커 깃허브](https://github.com/jenkinsci/docker)

도커 컨테이너 로그 확인 방법

`docker logs [container-name or id]`

옵션

- `-f` : 실시간 로그 확인
- `--tail` : 최근 로그만 확인 (`docker logs --tail <줄수> <container-name>)
- `--since` : 시간 제한 설정

---

### 계정 생성

| 항목 (Field)     | 입력 추천 값 (Value) | 비고 (Note)                                            |
| ---------------- | -------------------- | ------------------------------------------------------ |
| Username         | admin                | 가장 일반적인 관리자 아이디입니다.                     |
| Password         | admin1234!           | 기억하기 쉬우면서도 규칙에 맞는 비밀번호를 권장합니다. |
| Confirm password | admin1234!           | 설정한 비밀번호를 한 번 더 입력합니다.                 |
| Full name        | Jenkins Admin        | 젠킨스 화면 우측 상단 등에 표시될 이름입니다.          |
| E-mail address   | admin@example.com    | 알림 등을 받을 이메일 주소입니다. (추후 변경 가능)     |

### 주의 사항 & 다음 단계

계정 기억하기: 입력한 Username과 Password는 앞으로 젠킨스에 로그인할 때 계속 사용되므로 꼭 메모해 두세요.

Jenkins URL 확인: 계정 생성 후 다음 화면에서 Jenkins URL을 확인하는 창이 나옵니다. 로컬에서 테스트 중이라면 기본값인 http://localhost:8080/ 그대로 두고 Save and Finish를 누르시면 됩니다.

로그인 유지: 설정을 마치면 "Jenkins is ready!" 메시지가 나옵니다. Start using Jenkins를 클릭하면 대시보드로 진입합니다.

## Global Tool Configuration (도구 자동화 설정)

### JDK 설정하기

젠킨스는 스스로 빌드하는 게 아니라, 설치된 도구(Java, Gradle, Docker 등)를 호출해서 일을 합니다. 젠킨스가 이 도구들을 어디서 가져다 쓸지 알려줘야 합니다.

경로: Jenkins 관리 > Tools

설정할 항목:

JDK: Add JDK를 눌러 사용 중인 버전(예: JDK 17)을 등록하세요. 'Install automatically'를 체크하면 젠킨스가 직접 내려받습니다.

> [!NOTE]
> 도커 컨테이너 내부 JDK 위치 확인 방법  
> `docker exec -it jenkins-server bash -c 'echo $JAVA_HOME'`

```
# 컨테이너 내부에 직접 들어가기
docker exec -it jenkins-server bash

# 내부에서 확인하기
> jenkins@1b9c4d5e7788:/$ java -version
openjdk version "17.0.18" 2026-01-20
OpenJDK Runtime Environment Temurin-17.0.18+8 (build 17.0.18+8)
OpenJDK 64-Bit Server VM Temurin-17.0.18+8 (build 17.0.18+8, mixed mode)

> jenkins@1b9c4d5e7788:/$ env | grep JAVA
JAVA_HOME=/opt/java/openjdk

> jenkins@1b9c4d5e7788:/$ pwd
/

> jenkins@1b9c4d5e7788:/$ exit
exit
```

Gradle / Maven: 스프링 부트 프로젝트라면 Gradle 버전을 등록해 주세요.

Docker: 만약 젠킨스 안에서 도커 이미지를 빌드할 계획이라면 도커 설치 경로를 지정해야 합니다.

## Credentials (비밀번호 및 키 관리)

GitHub 프라이빗 저장소에 접근하거나, EC2 서버에 파일을 전송하려면 **로그인 정보(ID/PW 또는 SSH Key)**가 필요합니다. 보안을 위해 이를 젠킨스 전용 금고에 보관해야 합니다.

경로: Jenkins 관리 > Credentials > System > Global credentials > Add Credentials

등록할 것들:

GitHub Personal Access Token: 소스 코드를 긁어올 때 필요합니다.

SSH Username with private key: 배포 대상 서버(EC2 등)에 접속할 때 필요합니다.

Docker Hub ID/PW: 이미지를 푸시할 계획이라면 필요합니다.

## 시스템 타임존 설정 (한국 시간 변경)

기본적으로 젠킨스는 UTC(세계 표준시)를 사용합니다. 빌드 로그에 찍히는 시간이 한국 시간과 다르면 나중에 디버깅할 때 매우 헷갈립니다.

방법: Jenkins 관리 > Nodes > Built-in Node > 설정(톱니바퀴)

JVM 옵션 추가: Java 옵션 칸에 아래 내용을 넣으세요.

-Duser.timezone=Asia/Seoul

대안: 혹은 젠킨스 관리자 페이지 상단 프로필 클릭 > 설정(Configure) > User Defined Time Zone을 Asia/Seoul로 변경하세요.
