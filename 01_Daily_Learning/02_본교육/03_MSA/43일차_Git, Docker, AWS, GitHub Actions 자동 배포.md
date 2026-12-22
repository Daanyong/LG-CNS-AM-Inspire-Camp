# [Day 43]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.22 (화) | 과목: Digital Insight 3 서비스 개발을 위한 DevOps Tools

## 오늘 학습한 주제

- DevOps의 의미와 등장 배경, CI와 CD
- Git의 네 가지 공간, 브랜치와 PR, 충돌 해결
- Docker 이미지와 컨테이너, Dockerfile
- AWS EC2 생성, SSH 접속, 수동 배포
- GitHub Actions와 ECR로 자동 배포하기
- Jenkins와 GitHub Actions의 차이
- 모니터링과 무중단 배포 전략

`/version`을 호출하면 버전을 돌려주는 작은 Spring Boot 앱 `devops-lab`을 v1에서 v2로 바꾸고, EC2에 자동으로 배포하는 과정까지 따라갔다.

---

## 1. DevOps

### 일하는 방식의 이름

DevOps는 Development와 Operations를 합친 말이다. 특정 기술이 아니라 애자일이나 워터폴처럼 일하는 방식을 가리킨다. 작게, 자주, 안전하게 바꾸고, 측정하며, 함께 책임지는 방식이다.

예전에는 기획, 개발, 테스트, 운영이 나뉘어 있어서 자기 일이 끝나면 다음 팀에 던졌다. 그러다 보니 배포가 몇 달씩 걸리고, 버그를 늦게 발견하고, 책임도 불분명했다. 이 팀 사이의 벽을 허물려고 나온 게 DevOps다.

애자일이 먼저 나와 개발은 빨라졌지만 운영까지는 바뀌지 않았다. 2009년 Flickr가 하루 10번 이상 배포하겠다고 발표했고, 같은 해 DevOpsDays 행사를 계기로 DevOps라는 말이 쓰이기 시작했다. 이후 DORA 연구로 효과를 수치로 확인하게 됐다.

### CALMS

- Culture: 팀 사이의 벽을 허물고 하나의 팀처럼 일한다
- Automation: 반복 작업은 기계에 맡긴다
- Lean: 작게 나눠서 자주 보낸다
- Measurement: 지표로 판단한다
- Sharing: 결과와 문제를 함께 공유한다

실제 흐름은 계획, 코드, 빌드, 테스트, 릴리스, 배포, 운영, 모니터링이 계속 반복되는 구조다. 시작은 언제나 계획이고, 중간에 문제가 있으면 앞 단계로 돌아간다.

### CI와 CD

CI는 지속적 통합이다. 여러 사람의 코드를 자주 합치고, 합칠 때마다 자동으로 빌드하고 테스트해서 깨진 코드가 main에 들어가지 않게 한다.

CD는 두 가지로 나뉜다.

| 구분 | 내용 | 서버까지 자동 배포 |
| --- | --- | --- |
| Continuous Delivery | 언제든 배포할 수 있는 상태까지만 만들어 둔다 | X |
| Continuous Deployment | 서버에 올리는 것까지 자동으로 한다 | O |

다음 주에 열 이벤트 기능을 미리 만들어 둔 경우처럼, 바로 배포되면 안 될 때는 Delivery까지만 구성한다.

### DORA 지표

배포를 얼마나 빠르게 하는지 보는 처리량과, 얼마나 자주 깨지는지 보는 불안정성으로 나눠서 평가한다. 속도를 높이면 안정성이 떨어질 것 같지만, 작업을 잘게 쪼개기 때문에 문제가 생겨도 크게 번지지 않아서 오히려 안정성도 좋아진다고 한다.

---

## 2. Git

### Git을 쓰는 이유

- 언제, 누가, 무엇을, 왜 바꿨는지 기록한다
- 브랜치로 각자 작업하고 나중에 합칠 수 있다
- 각자 PC에도 이력이 남아서 원격 저장소가 사라져도 복구할 수 있다

### 네 가지 공간

| 공간 | 설명 | 다음 공간으로 보내기 |
| --- | --- | --- |
| Working Directory | 실제로 작업 중인 파일 | `git add` |
| Staging Area | 다음 커밋에 넣을 파일 | `git commit` |
| Local Repository | 내 PC의 `.git` | `git push` |
| Remote Repository | GitHub처럼 팀과 공유하는 곳 | |

`git add`를 하면 파일 내용은 `.git/objects`에 blob 객체로 저장되고, 경로 정보는 `.git/index`에 기록된다. 커밋하면 그 상태가 스냅샷으로 남는다.

`git add .`은 필요 없는 파일까지 올릴 수 있어서 파일을 하나씩 지정하는 게 좋다. API 키나 `application.yaml`처럼 올리면 안 되는 파일은 `.gitignore`에 적어둔다.

### 시연: 브랜치에서 v2로 바꾸기

main에서 바로 작업하지 않고 새 브랜치를 만들어 버전을 v2로 바꿨다. 브랜치에 push한 것만으로는 main에 반영되지 않고, PR을 만들어 merge해야 들어간다.

<details>
<summary>시연 명령어</summary>

```bash
# devops-lab 폴더에서
git init -b main
git add .
git commit -m "chore: v1 기준선"

git update-index --chmod=+x gradlew
git commit -m "chore: gradlew 실행 권한"

git remote add origin https://github.com/<계정>/devops-lab.git
git push -u origin main

# 브랜치에서 작업
git switch -c feature/version
# App.java의 VERSION을 "v1"에서 "v2"로 수정, 테스트는 v1 그대로
git add src/main/java/lab/App.java
git commit -m "feat: API 버전을 v2로 변경"
git push -u origin feature/version
# 이후 GitHub에서 PR 열기
```

</details>

`gradlew`는 Gradle Wrapper이고, 소스 코드를 실행 가능한 파일로 빌드할 때 쓴다.

### fetch와 pull

`git fetch`는 원격의 변경 내용을 가져와서 확인만 할 수 있게 하고, `git pull`은 가져와서 내 브랜치에 바로 합친다.

### 충돌

같은 부분을 나와 동료가 다르게 고치면 충돌이 난다. `<<<<<<<`, `=======`, `>>>>>>>`로 표시된 부분에서 쓸 코드만 남기고 표시를 지운 뒤 다시 커밋하면 된다.

기능 단위로 작게 커밋하면 충돌도 줄고 메시지도 쓰기 쉬워진다. MSA처럼 한 저장소에 서비스가 여러 개면 `fix(order-service): ...`처럼 어떤 서비스를 고쳤는지도 적는 게 좋다.

---

## 3. Docker

### Docker를 쓰는 이유

같은 코드인데 내 컴퓨터에서만 되는 건 Java 버전 같은 실행 환경이 다르기 때문이다. Docker는 실행 환경까지 묶어서 어디서든 똑같이 실행되게 해준다. 버전이 다른 프로그램을 한 컴퓨터에서 충돌 없이 돌릴 수도 있다.

| | 가상 머신 | 컨테이너 |
| --- | --- | --- |
| OS를 각자 가진다 | O | X |
| 가볍고 빠르다 | X | O |

컨테이너는 내 컴퓨터의 OS 커널을 같이 쓰고 프로세스만 격리한다. 그래서 가볍다. 격리 수준은 OS를 통째로 나누는 가상 머신이 더 높다.

### Dockerfile, 이미지, 컨테이너

Dockerfile은 설계도이고, 이걸 빌드하면 이미지가 되고, 이미지를 실행하면 컨테이너가 된다. Java로 치면 이미지는 클래스, 컨테이너는 객체다.

| 명령 | 역할 |
| --- | --- |
| `FROM` | 바탕이 되는 이미지 |
| `WORKDIR` | 작업할 폴더. 없으면 만들어 준다 |
| `COPY` | 빌드된 jar를 이미지로 복사 |
| `USER` | root가 아닌 사용자로 실행 |
| `EXPOSE` | 사용할 포트 |
| `ENTRYPOINT` | 컨테이너가 시작될 때 실행할 명령 |

<details>
<summary>devops-lab Dockerfile</summary>

```dockerfile
# 실행용 이미지: JDK가 아닌 JRE, 패치 버전까지 고정
FROM eclipse-temurin:21.0.13.1_2-jre
WORKDIR /app

# CI 또는 로컬에서 테스트하고 빌드한 jar만 복사
COPY build/libs/app.jar app.jar

# root가 아닌 사용자로 실행, 앞은 사용자 ID이고 뒤는 그룹 ID
USER 10001:10001
EXPOSE 8088

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

</details>

여기서 쓴 이미지는 JRE다. JVM은 컴파일된 클래스를 돌리는 가상 머신, JRE는 거기에 기본 라이브러리를 더한 것, JDK는 컴파일러와 개발 도구까지 더한 것이다. 실행만 할 때는 JRE면 된다.

### 시연: 이미지 빌드와 실행

jar를 빌드해 이미지를 만들고 컨테이너로 띄운 뒤, `localhost:8088/version`에서 응답을 확인했다. `-p 8088:8088`은 내 컴퓨터 포트와 컨테이너 포트를 연결하는 설정이다. 마지막에는 컨테이너를 멈추고 이미지까지 지웠다.

<details>
<summary>Docker 명령어</summary>

```bash
./gradlew clean test bootJar
docker build -t devops-lab:v1 .
docker run -d --name devops-lab-v1 \
  -p 127.0.0.1:8088:8088 devops-lab:v1

curl http://localhost:8088/version
docker ps                    # 실행 중인 컨테이너
docker logs devops-lab-v1    # 컨테이너 로그

docker stop devops-lab-v1    # 중지
docker rm devops-lab-v1      # 컨테이너 삭제
docker rmi devops-lab:v1     # 이미지 삭제
```

</details>

컨테이너가 여러 개면 Docker Compose로 한 번에 관리하고, 네트워크를 묶거나 분리할 수 있다. 더 큰 규모에서는 Kubernetes를 쓴다.

---

## 4. AWS

### 온프레미스와 클라우드

온프레미스는 서버를 직접 사서 운영하는 방식이고, 클라우드는 필요한 만큼 빌리는 방식이다. 클라우드는 적은 비용으로 시작해서 사양을 쉽게 늘리고 줄일 수 있지만, 트래픽이 많거나 고사양이 필요하면 요금이 크게 나올 수 있다.

### 오늘 쓴 서비스

- IAM: 누가 어떤 권한을 갖는지 관리한다. root 계정 대신 필요한 권한만 준 계정을 쓰고, 삭제 권한은 특히 조심한다
- EC2: 빌려 쓰는 서버. 인스턴스 하나가 컴퓨터 한 대다
- ECR: Docker 이미지를 저장하고 관리하는 곳
- 보안 그룹: 어떤 IP가 어떤 포트로 들어올 수 있는지 정한다

리전은 서비스할 대상과 가까운 곳을 골라야 응답이 빠르다. 시연에서는 서울을 골랐다.

### EC2 만들기

이름, OS, 인스턴스 유형, 키 페어, 보안 그룹, 스토리지를 정하면 된다. 시연에서는 Ubuntu 26.04 LTS, `t3.micro`, 8GB를 골랐다. 서버에는 불필요한 기능이 적은 리눅스를 많이 쓴다. 키 페어로 받은 `.pem` 파일은 접속할 때 비밀번호 대신 쓴다.

IP는 기기의 고유번호가 아니라 네트워크상의 주소다. 다른 네트워크에 연결하면 바뀐다. 기기를 구분하는 번호는 MAC 주소다.

| | 중지 | 재부팅 | 삭제 |
| --- | --- | --- | --- |
| 다시 켤 수 있다 | O | O | X |
| 퍼블릭 IP 유지 | X | O | X |
| 디스크 요금이 계속 나간다 | O | O | X |

### 시연: SSH 접속과 수동 배포

SSH로 접속하면 EC2의 터미널을 쓸 수 있다. 새 서버에는 아무것도 없어서 JDK 21부터 설치하고, 저장소를 clone해서 빌드한 뒤 실행했다. 22번은 SSH, 8088번은 `devops-lab`이 쓰는 포트라서 보안 그룹에서 열어줘야 한다.

`java -jar`로 실행하면 그 터미널에서 다른 작업을 못 한다. `nohup`과 `&`를 쓰면 백그라운드에서 돌고, 로그는 파일에 남길 수 있다.

<details>
<summary>SSH 접속과 수동 배포 명령어</summary>

```bash
# 키 파일 권한을 나만 읽을 수 있게, 필수
chmod 400 devops-server-key.pem

# 접속, 기본 사용자는 ubuntu
ssh -i devops-server-key.pem ubuntu@<EC2 퍼블릭 IP>
# 처음 접속할 때 fingerprint 확인 후 yes

# 서버 안에서
sudo apt update && sudo apt install -y openjdk-21-jdk-headless
java -version
git clone https://github.com/<계정>/devops-lab.git
cd devops-lab
chmod +x gradlew
./gradlew clean build

# 백그라운드 실행, 로그는 output.log에 저장
nohup java -jar build/libs/app.jar > output.log 2>&1 &
```

</details>

도메인을 연결하려면 도메인을 산 곳에서 A 레코드에 서버 IP를 넣으면 된다. 포트는 서버에서 따로 설정해야 한다.

---

## 5. GitHub Actions

### 구조

배포할 때마다 서버에 들어가 pull하고 빌드하고 실행하는 건 번거롭다. GitHub Actions는 이 과정을 문서에 순서대로 적어두면 대신 실행해 준다.

| 구성 | 설명 |
| --- | --- |
| Event | 언제 실행할지. push나 PR 등 |
| Workflow | `.github/workflows/`에 넣는 yml 파일 |
| Job | 작업 묶음 |
| Step | Job 안에서 순서대로 실행되는 작업 하나 |
| Runner | GitHub가 임시로 빌려주는 컴퓨터 |

`uses`는 이미 만들어진 액션을 가져다 쓰는 것이고, `run`은 명령을 직접 실행하는 것이다. `uses` 뒤의 긴 값은 어떤 버전을 쓸지 지정한 것이다.

### CI 만들기

main에 PR이 오거나 push가 되면 JDK 21을 준비하고 테스트와 빌드를 실행한다. `permissions`는 읽기 권한만 줬다.

<details>
<summary>CI 워크플로우 ci.yml</summary>

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1   # v7.0.1
        with: { persist-credentials: false }
      - uses: actions/setup-java@d1374f8ac74474200d16ef8ecee22c7ae7a51880   # v6.3.0
        with: { distribution: temurin, java-version: 21, cache: gradle }
      - run: chmod +x gradlew
      - run: ./gradlew --no-daemon clean test bootJar   # 테스트 포함
```

</details>

### Secret

서버 주소, 사용자 이름, 키 같은 값은 yml에 직접 쓰지 않고 GitHub Secret에 저장한 뒤 `${{ secrets.이름 }}`으로 꺼내 쓴다. 저장한 값은 다시 볼 수 없어서 바꾸려면 새로 입력해야 한다.

Secret에 넣는다고 완벽하게 안전한 건 아니다. 권한을 주기적으로 관리하고, 접속할 수 있는 IP를 제한하는 것도 같이 해야 한다.

### 자동 배포하기

1. main에 push하면 Runner가 코드를 받아 빌드한다
2. 임시 토큰을 쓰는 OIDC 방식으로 AWS에 로그인한다
3. Docker 이미지를 만들어 ECR에 올린다. 같은 이미지가 있으면 재사용한다
4. EC2에 접속해 ECR에서 새 이미지를 받는다
5. 기존 컨테이너를 멈추고 지운 다음 새 컨테이너를 실행한다
6. 5초 간격으로 최대 여섯 번 헬스체크를 한다

이미지 태그는 `latest`로 쓰면 나중에 관리하기 어려워서 커밋 SHA를 쓴다. `set -e`는 명령이 하나라도 실패하면 멈추라는 뜻이고, `|| true`는 실패해도 넘어가라는 뜻이다.

<details>
<summary>deploy.yml 전체</summary>

```yaml
name: Deploy To EC2

on:
  push:
    branches: [main]
  workflow_dispatch:            # Actions 탭에서 수동 실행 버튼

permissions:
  id-token: write               # OIDC 토큰 발급
  contents: read

env:
  AWS_REGION: ap-northeast-2    # 배정받은 리전으로 변경

jobs:
  deploy:
    if: ${{ vars.DEPLOY_ENABLED == 'true' }}   # 설정을 마친 뒤 켜기
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1   # v7.0.1
      - uses: actions/setup-java@d1374f8ac74474200d16ef8ecee22c7ae7a51880   # v6.3.0
        with: { distribution: temurin, java-version: 21, cache: gradle }

      - name: 테스트 및 빌드
        run: chmod +x gradlew && ./gradlew --no-daemon clean test bootJar

      - name: AWS 로그인 (OIDC, 저장된 키 없음)
        uses: aws-actions/configure-aws-credentials@dc15517bef6b1d2dbba9c6871a971c61ecfbc08e   # v6.3.2
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 로그인
        id: ecr
        uses: aws-actions/amazon-ecr-login@7290e214a610b32bc0eef81748948b6d466a8783   # v2.2.0

      - name: 이미지 빌드와 push (태그는 커밋 SHA)
        run: |
          IMAGE=${{ steps.ecr.outputs.registry }}/devops-lab:${{ github.sha }}
          # 불변 태그: 같은 SHA 이미지가 이미 있으면 재사용
          if aws ecr describe-images --repository-name devops-lab \
            --image-ids imageTag=${{ github.sha }} > /dev/null 2>&1; then
            echo "이미 있는 이미지 재사용"
          else
            docker build -t $IMAGE . && docker push $IMAGE
          fi

      - name: EC2에서 새 이미지 실행
        uses: appleboy/ssh-action@0ff4204d59e8e51228ff73bce53f80d53301dee2   # v1.2.5
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_PRIVATE_KEY }}
          script: |
            set -e   # 명령 하나라도 실패하면 즉시 중단
            IMAGE=${{ steps.ecr.outputs.registry }}/devops-lab:${{ github.sha }}
            docker pull $IMAGE
            docker stop devops-lab || true
            docker rm devops-lab || true
            docker run -d --name devops-lab -p 8088:8088 --restart unless-stopped $IMAGE

            # 최대 30초 동안 5초 간격으로 헬스체크
            for i in 1 2 3 4 5 6; do
              curl -fs http://localhost:8088/health && exit 0
              sleep 5
            done
            echo "헬스체크 실패, 롤백 필요" && exit 1
```

</details>

이런 파일은 외워서 쓰기보다, 단계가 순서대로 맞게 들어갔는지 읽을 줄 아는 게 중요하다.

### 시연 중 나온 오류

| 증상 | 원인과 해결 |
| --- | --- |
| 파일을 고쳤는데 Git이 인식하지 못함 | 다른 폴더의 파일을 고치고 있었다. 경로를 맞춰 해결했다 |
| CI 테스트 실패 | 코드는 v2인데 테스트의 기대값이 v1이었다 |
| AWS 로그인 실패 | AWS 쪽 허용 설정이 잘못되어 있어서 수정했다 |
| EC2 접속 실패 | Secret 이름이 `EC2_KEY`와 `EC2_PRIVATE_KEY`로 서로 달랐다. 이름을 맞춘 뒤에도 실패해서 호스트, 사용자 이름, 키를 모두 다시 넣어 해결했다 |

Actions 탭에서 어느 Step이 실패했는지 보고 로그를 읽으면 원인을 좁힐 수 있다. 처음 세팅만 잘 해두면 그다음부터는 push할 때마다 자동으로 배포된다.

---

## 6. Jenkins

Jenkins도 CI/CD 도구다. 수업에서는 GitHub Actions와의 차이 위주로 짧게 봤다.

| | GitHub Actions | Jenkins |
| --- | --- | --- |
| 실행 위치 | GitHub가 제공하는 Runner | 내가 직접 설치한 서버 |
| 비용 | 기본은 무료 | 서버 비용이 계속 든다 |
| 코드 저장소 | GitHub | GitLab, Bitbucket 등도 가능 |
| 폐쇄망 | 어렵다 | 가능 |

GitHub에 변경이 생기면 Webhook으로 Jenkins에 알리고, Jenkins가 빌드와 테스트를 거쳐 서버에 배포한다. 작업 순서를 자유롭게 구성하는 Freestyle도 있지만 요즘은 순서대로 코드로 적는 Pipeline을 주로 쓴다.

---

## 7. 운영

### 모니터링

배포가 끝나면 운영이 시작된다. 서비스가 느려졌다는 연락을 받으면 로그와 지표를 보고 어디서 문제가 생겼는지부터 찾아야 한다. CPU나 메모리가 갑자기 치솟으면 악성 코드도 의심해 볼 수 있다.

Spring Actuator를 추가하면 `health`, `metrics`, `info`로 앱의 상태를 볼 수 있다.

### 무중단 배포

기존 컨테이너를 끄고 새로 띄우면 잠깐 서비스가 멈춘다. 이걸 피하는 방법은 크게 세 가지다.

| 전략 | 방식 | 단점 |
| --- | --- | --- |
| Rolling | 서버를 하나씩 차례로 교체 | 잠시 두 버전이 섞인다 |
| Blue-Green | 새 환경을 통째로 띄우고 트래픽을 한 번에 전환 | 서버가 순간적으로 두 배 필요하다 |
| Canary | 트래픽을 5%, 10%처럼 조금씩 새 버전으로 옮긴다 | 두 버전이 섞인다 |

새벽에 서버를 내려도 되는 서비스라면 굳이 필요하지 않다. 서비스 환경에 맞게 고르면 된다.

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT
