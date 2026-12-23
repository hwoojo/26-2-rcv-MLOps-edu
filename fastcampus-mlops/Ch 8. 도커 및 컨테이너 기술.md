쿠버네틱스는 좀 더 ochestration에 

# 도커 개요 
도커를 왜 쓰느냐
## 개발 환경과 서비스 환경의 차이로 인한 사이드 이펙트

아무래도 개발자들별로 환경이 다를 텐데, 서비스 환경과 개발 환경이 완벽하게 같을 수가 없다.
그리고 현업에선 장비를 회사에서 받아서 그 장비를 가지고 개발을 할 수도 있고, 특히 서비스는 리눅스를 많이 쓰는데 개발을 리눅스로 하는 사람이 아닐 수도 있기도 하고. 그러면 운영체제 수준에서부터 차이가 생겨버린다

그러면 개발 환경에 있는 것을 서비스 환경에 원격 접속 (SFTP, SSH...) 해서 직접 거기서 돌려보는 뭐 그런 과정을 거쳤어야 했는데, 당연히 사용자가 있는 서비스 환경에 배포했을 때 문제를 알 수 있기 때문에, 그러한 문제가 있음.

이게 전통적인 개발 환경에는 있었고

## 전통적인 서비스 배포 방식의 문제

뭐 FastAPI 같은 걸로 웹서버를 SFTP나 SSH로 배포하고 그걸 통해 사용자에게 가는데

근데 버전이 바뀌어서 새로운 FastAPI로 그걸 서빙해서 배포해야 하는데, 이전 버전 포트를 닫고 이제 새 버전으로 같은 포트에다가 배포해야 하는데 당연히 서비스가 내려가는 그 다운타임이 생김. -> 고가용성이 떨어진다

즉, 배포를 다시 할 때 다운타임이 생기지 않아야 함. 신뢰성이 떨어지는 문제기도 하고, 최악의 경우에는 구버전 내리고 새 버전 서빙했는데 뭔가 문제가 생겨서 서빙이 안 될 수도 있음. 이 경우 다시 되돌리기도 애매한 게, SFTP SSH 이런 걸로 했을 때엔 어떤 코드 파일들을 올리고 환경변수나 PATH들을 다 지정을 해줘야 했음. -> 이것도 OS 단의 작업이니 여러개를 둘 수가 없고 하나로만 유지해야 하기 때문. 

## 도커의 특징
1. 개발 환경과 서비스 환경을 동일하게 하여 예기치 못한 장애 예방
	- 그래서 정말 하드웨어적인 문제 (램 부족...) 이 아닌 이상 서비스 환경에서도 통과가 될 것이라는 믿음을 줌 
2. 배포 형상을 도커 이미지라고 부르는 형태로 단순화하여 관리하여 운영에 용이
	- 전체적인 배포의 어떤 형상들을 취합해서 넣을 수가 있음
3. 호스트 OS의 자원을 효율적으로 관리
	- 가상화의 장점을 도커가 위임 받아 제공해줌
	- 가상화의 장점? 이란 -> 최근엔 CPU도 멀티코어가 되었는데, 일반적으로 OS에서 애플리케이션을 실행시킨다고 해도 이런 멀티코어를 골고루 잘 사용하는 경우가 잘 없음. 근데 가상화를 쓰면 CPU에 있는 메모리나 코어를 좀 더 효율적으로 쓸 수 있음.
	- 파이썬은 GIL이라는 일종의 쓰레드 처리를 좀 안전하게 하기 위해 걸어둔 글로벌 락이 존재함. 보통 파이썬 인터프리터 내에선 마치 싱글 쓰레드처럼 돌아가서 멀티코어를 이용할 수 없음. -> 근데 만약 파이썬이 ML 서버라면? 뭔가 들어오는 요청들을 좀 더 분산해서 할 수 있게 만들어 줄 수 있단 거겠지
4. 장애가 발생하더라도 신속한 rollback, re-deployment 대응 가능
	- 배포할 때 장애가 생기면 빨리 되돌려서 서비스를 계속 살려둬야 함. 도커를 쓰면 부담이 좀 더 적다~
	- 왜) 그냥 이전 이미지를 알고 있으면 그냥 바로 롤백할 수 있고
	- 배포에 대해) 블루그린 배포와 롤링 배포란 걸 예시로 들 수 있음
		- 블루그린은 현재 운영 중인 버전은 블루라 하고, 이제 새 버전을 그린이라 한다 쳐. 
		- 블루 서버에서 계속 서비스를 돌리다가 그린 서버에서 버전2를 배포하고 테스트하다가 이제 준비가 됐다고 싶으면 로드 밸런서가 트래픽을 그린으로 전환
		- 롤백이 빠르고 새 버전을 미리 검증할 수 있단 장점이 있으나 기존 환경과 신규 환경을 동시에 유지할 인프라가 필요
		- 롤링 배포는 대기업 업데이트 하는 것처럼 서버 하나를 순차적으로 새 버전으로 교체하는 형태임
		- 장점은 기존 서버를 활용하니까 별도 환경이 필요하진 않겠지만 버전1과 버전2가 동시 서비스가 되어서 문제가 생기면 여러 서버를 교체해야 할 수도
		- 추가적으로는 카나리 배포?도 있다고. 전체 트래픽의 일부만 의도적으로 보내서 확인하는 그런 식
5. 특정 OS의 가상화 가능
	1. MacOS에서 우분투를 뭐 가상화한다든가 이런 건 됨
	2. 설령 리눅스라도 CentOS, Ubuntu, 등... Ubuntu라 해도 Ubuntu 24.04, 20.04.... 다 갈리기 때문에
	3. 그래서 개발 환경과 서비스의 환경이 거~의 동일해질 수 있다. 
	4. 도커가 없었을 때엔 정말 VM을 이용해서 돌렸는데, 컨테이너는 순수 가상화는 아니고 경량 가상화 기술이라 일반 VM에 비해서 빠르다

따라서 도커는 효율적인 가상화 도구인데
이미지와 컨테이너는 붕어빵과 붕어빵 틀의 관계...

## 도커의 구조
일단 당연히 피지컬 서버가 가장 하단에 있고
그 위에 도커 엔진이 올라감 
이거 위에 이제 컨테이너가 올라감
이 컨테이너 안에 앱, bins/libs, guest OS가 있겠다

일반 가상화와 큰 차이는 도커 엔진임
특히 리눅스를 띄울 때를 보자면
일단 리눅스에는 CH 루트라는 개념이 있음. 프로세스 레벨을 격리시키는 건데
게스트 OS가 떠있다고는 하지만 결국 호스트 OS를 따라감. 여기서 동작하고 대신 이제 이 위에서 돌아가는 프로세스와 아이노드 같은 걸 그룹핑을 해주는 거고. 이걸 통해 가상의 OS가 있는 것처럼 버츄얼라이제이션을 해주는 것

이거 하이퍼V? HyperViser 같은 가상화 기술과의 차이고. OS를 분리한 느낌을 가질 수 있따

맥OS에서 리눅스를 띄우면 가상화와의 차이는 뭘까? 맥OS 기준에서는 도커 엔진에서 리눅스 키트라는 게 뜬대 -> 이건 진짜 VM, 버츄얼 머신이고 이걸 그룹 단위로 쪼개서 가상화를 한다고 함. 이래도 일반 가상화와 달리 효율적인데, 하나의 리눅스 키트를 쪼개서 컨테이너를 제공하는 것이니 많이 띄우면 효율적으로 동작함. 

윈도우도 요즘은 WSL이라고 우분투를 내장해놓기도 했고. 윈도우즈에서는 하이퍼브이를 통한 리눅스 가상화를 하는 구조다?

리눅스에선? 호스트 OS가 동일하니 더 효율적이겠지

---
실습

# 실습 1)  `docker run -dit` 

d -> detached, 디태치 모드로 어떤 이미지를 돌려서 백그라운드에서 돌아가게 해준다.
i -> interactive, 호스트의 stdin과 컨테이너의 stdin을 연결해 사용자가 입력한 표준 입력을 컨테이너가 전달 받아 입력 처리 가능
t -> tty, 사용하는 터미널의 tty 드라이버를 컨테이너에 전달하여 연결 가능. 보통 -i와 함께 일반적으로 사용함. 함께 쓰면 터미널 출력 색상 혹은 REDACTED 출력 처리 제공 받을 수 있다

심지어 이미지 없으면 pull을 받아줌 < 이건 run의 기능

대신 detached 형태면 출력이 안 나오니 `docker logs {컨테이너명}` 을 통해 출력도 볼 수 있다고

`docker system prune --all` 으로 다 날리는 것도 있네...

```bash
❯ docker system prune --all
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all images without at least one container associated to them
  - all build cache

Are you sure you want to continue? [y/N] y
Deleted Images:
untagged: fastapi-app-base:1.0.0

Deleted build cache objects:
06cij7owudvbl2va3xwcrrz6h
woz1yodh1khalhjpwxudp1ro7
nufyy4d66u8t5o4d11sq5v3r9
sii5fp2ac0phsa7j8e6dqcqnf
u1qfenobhnl73yasm1uoc1j9g
2ud6oepkp1e131zmwje2ykuf1
qz7gcbb5mkkb4fv86ydqbszan
91yd92j955zlxom4bjk244jqc
rnlbc9yqgjt8asus6d2ru65f7
sbpujg4t1nw4zduot8qlh4sba
6pa48uubz4vzb7t1qvmxxsri1
iwithq6aeiz63648ie7uzxve7
tvz69winvs1sgkgohtq6gg8p3
ljuw5szrp55gzppde2lngy73u
j0tawcr1btuoopryjfk4bop94
ont2a8pxssv2m9wuiw3rz6un9
pq1yd8uc0zqwrziqjbxd99fc5
tws6ent6ir5s0xbnx3if3fbbd

Total reclaimed space: 1.632GB
```


`docker rm` 은 뒤에 `-f` argument를 전달하는 걸로 강제종료도 된다

저번에도 했지만 명령어 뒤 argument가 `--` 는 단어, `-` 는 단축어다. 

```
❯ docker logs test

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

우왕~
# 실습 2) 예제 프로그램 도커로 서비스하기 

`docker run -dit -p 8000:80 nginx`
여기서 중요한 건 `-p 8000:80` , 포트 바인딩. 
- 컨테이너 안쪽에선 접근 가능하나 바깥인 호스트에서 접근이 불가능해지고 
- 저건 8000 (호스트 포트)를 컨테이너 80 포트로 연결해줌. 80인 이유는 nginx 기본 포트가 80이라고... 얘는 참고로 웹 서빙하는 그런 거래... 컨테이너 내부 80 포트로 열려도 사용자가 들어갈 수가 없으니까 호스트의 8000과 연결해주는 느낌쓰
- 얘는 도커 허브에 올라가있는 도커 이미지라 그냥 다운 받고 돌아가진다고. 기본적으로 따로 링크를 안 주면 알아서 도커 허브에서 찾는다고 한다

```
❯ docker ps -a
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS              PORTS                                     NAMES
05c4bcb33727   nginx     "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8000->80/tcp, [::]:8000->80/tcp   eloquent_sinoussi
~
❯ curl localhost:8000
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy,
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```
우왕~

# 실습 3) FastAPI를 도커로 서빙
uvicorn으로 띄운다? uvicorn이 뭔데
1. uvicorn은 파이썬으로 만든 웹앱을 실행해주는 웹 서버. FastAPI는 그걸 서빙해주는 도구
2. nginx도 웹 서버. 근데 얘는 외부 요청을 받아 전달하는 쪽? 리버스 프록시? 로드 밸런서 역할도 할 수 있고?

주어진 도커파일로 만들기

<img width="2040" height="880" alt="image" src="https://github.com/user-attachments/assets/87c8e08a-d5d6-4eda-8c40-686f3ba1fe8d" />


우왕

---
# 도커 파일 및 빌드
## 도커 빌드와 이미지, 그리고 컨테이너
>  도커 파일 -> 도커 이미지 -> 도커 레지스트리 -> 호스트 도커 실행환경 -> 컨테이너

구조인데,

도커 이미지
- 도커 이미지에 있는 태그를 가지고 버전 관리를 많이 한대 아까 실습에선 `:latest` 를 붙여놔서 이게 태그인가봄

도커 레지스트리
- 이게 오프라인 로컬 구조면 따로 레지스트리 그런 건 없는데, 만약에 클라우드 환경에서 개발을 한다면 도커 레지스트리라는 게 있음. (그 클라우드 서비스 마다겠고) 도커 허브 또한 그런 레지스트리 중 하나임
- 쉽게 이야기해서는 이미지 보관소고, 보통 원격에 이미지에 태그를 달아서 관리하게 됨
- 로컬에 있는 것도 `docker push <image>:<tag>` 하고 뒤에 이제 레지스트리 엔드포인트를 적어주면 그 엔드포인트에 이미지가 저장이 된다
- 보통 이미지 태그 적어둔 저기 앞에 슬래시로 엔드포인트가 나오고
- 없으면 도커 허브로 올라가버린대

호스트 도커 실행환경 
당연히 실 업무에서는 내 컴퓨터가 아니라 서비스가 돌아가는 그런 호스트 도커 실행환경에다가 도커를 띄워야 함. 이럴 땐 보통 그냥 도커 레지스트리에 등록된 걸 pull을 받아서 띄우게 되것제...

이러고 도커 런을 돌려서 하면 되겠고

## 도커 빌드에서 자주 사용되는 명령어

|         | 설명                                       |
| ------- | ---------------------------------------- |
| FROM    | 베이스 이미지 지정. 모든 DOckerfile은 FROM 명령어로 시작함 |
| ENV     | 환경 변수 설정                                 |
| USER    | 명령어를 실행할 사용자 계정을 설정                      |
| COPY    | 파일이나 디렉토리를 이미지에 복사                       |
| WORKDIR | 작업 디렉토리 설정                               |
| RUN     | 컨테이너 내에서 명령어를 실행. 소프트웨어 패키지 설치 등에 사용     |
| CMD     | 컨테이너가 시작될 때 실행할 명령어 지정                   |
| ARG     | Dockerfile 안에서 사용할 변수를 정의, 빌드 과정에 사용     |

CMD는 저기 지정한 명령어가 끝나게 된다면 컨테이너가 같이 끝나기 때문에 웹 서비스의 경우에는 uvicorn을 예시로 들면 uvicorn의 listen 상태로 외부 인풋에 대응하기 위해서 특정 포트를 열고 리슨 상태로 계속 오픈되게 만들어짐 -> 이런 커맨드를 넣어주겠지

즉 이 커맨드가 끝난다면 이 서비스가 끝난다. 즉, 이 서비스가 끝날 때까지 계속해서 돌아가야 하는 그런 서버 실행 명령어 같은 게 들어가게 되고 이게 상당히 중요한 영역임. 고가용성에 대한 것도 그렇고... 

```Dockerfile
RUN pip install \
    --no-cache-dir \
```
이런 구조를 많이 쓴다는데, 캐시를 안 쓰려고 하는 움직임을 많이 보인다고. 왜일까? -> 불필요한 캐시까지 컨테이너에 안 담으려고 하는 게 주인듯. 용량을 줄이는 게 메인이겟지 머

FROM은 꼭 운영체제일 필요는 없고 그냥 python:3.11 같은 형태이라도 되는듯? -> 이러면 데비안이 기본으로 운영체제가 된다고

```Dockerfile
RUN pip install \
    --no-cache-dir \
    --upgrade \
    -r /code/requirements.txt
```

이것도 굳이 한 install에 argument 주렁주렁 달아둔 것도 하나하나 따로하면 용량이 증폭된다고 함

Docker stop은 CMD에 있는 그 프로그램을 죽이는 sigterm을 보내는 것이고...

## 도커 이미지 구조
도커파일의 위에부터 아래로 하나씩 하나씩 실행하면서 레이어를 쌓게 됨.

이 레이어는 하나하나 해시 값을 가지게 되는데, 이런 구조 덕에 빌드 중 스탑이나 에러가 되었을 때 딱 실패한 지점까지는 이 해시를 가지고 캐시가 되어 있다. = 즉 다시 시작하면 이어서 시작할 수 있게 된다는 것

덕분에 이제 버전이 바뀌고 도커파일이 수정이 생기더라도 크게 도커 파일을 빌드하는데 걸리는 시간이 처음한 것만큼 걸리지 않는다 = 푸시 또한 마찬가지로 캐시 저장이 되어있으니 시간이 덜 소요된다

= 그래서 아까 pip install 같은 걸 여러 레이어로 쌓는 게 아니라 한 레이어로 해버리는 것

# 실습 1) 도커 파일 및 빌드 

docker dive는 도커 이미지를 분석해주는 tui 도구

<img width="2400" height="1350" alt="image" src="https://github.com/user-attachments/assets/bc8e04ee-000c-450a-badf-dc50f8a6e6df" />


왜 하면 좋을까
1. 레이어별 사이즈를 보고 이게 어떤 파일이랑 관련이 있는지 볼 수 있고
2. 도커 컨테이너가 너무 커지면 이걸 줄여야 할 필요성이 생기는데 그걸 할 때 편하게 쓸 수 있겠고
3. Docker best practice? 라는 도커 공식 문서에서 컴팩트하게 도커 파일을 만드는 법을 알려주고
	1. 실무에서도 다이브와 이걸 잘 이용하면 좋다는듯

FROM을 안 쓰면 도커 파일이 빌드도 안 된대
근데 FROM python:3.11은 데비안에서 온다고 했는데, 이거의 이전, 이거의 이전의 이전, 프롬의 프롬의 프롬이 있다고 함. 최초는 당연히 운영체제 이미지. 

그럼 데비안은? 데비안의 소스가 되는 이미지는? 부트스트랩된 걸 프리징 시켜서 넣는다고? 이게 뭔 소리야

최소의 OS? 최소의 최소를 원한다면 FROM scratch를 써보시길 바라고...
아니면 이제 tar로 되어있는 뭔가 내가 만든 운영체제를 docker import도 가능은 하다

음 도커 허브를 올리는 건 안 해도 되겠다
```
docker tag fastapi-app:latest {USERNAME}/fastapi-app:latest
```
이 유저네임이 없으면 오피셜로 올리는데 그건 아무나 올릴 수 있게 해주는 건 아니고
그래서 유저네임을 적어야 한다고

이러면 이제 태그가 바뀐대

이러고 
```
docker push {USERNAME}/fastapi-app:latest
```
뭐 이런 식으로 하면 도커허브에 올라가겠지

뭐 업무할 땐 퍼블릭으로 도커 이미지를 푸시할 일은 잘 없고
근데 회사에 도커 레지스트리가 있을 수가 있고 거기에 이제 프라이빗으로 푸시하는 경우가 있겠지 

방식은 같다고 함. 도커 로그인하는 방법이 다르다고 함? 유저네임이랑 토큰을 넣는 형태라는 거 같기도 하고

# 실습 2) 도커 빌드 시간 감축
처음엔 뭐 4분 이렇게 걸리는데
이후에는 캐싱된 거 때문에 좀 줄고 그러는데

문제는 dependencies를 설치하는 그 과정? 거기? 왜냐면 코드가 바뀌었을 때마다 매번매번 똑같은 의존성을 설치하게 되고, 소스코드가 바뀌는 경우는 많은데 매번 이걸 또 설치하고 또 설치하는 게 비효율. CI/CD 도입까지 하면 더 오래 걸릴 수도 있다.

그래서 자주 쓰는 건
1. 베이스 이미지를 만들고
2. 이 베이스 이미지를 FROM에 넣고 (서비스 도커 파일에)
3. 그러고 이제 해당 서비스에 관련된 종속성을 두는 거지
4. 즉 잘 바뀌지 않는 종속성. (버전이) 뭐 fastAPI, 이런 부류...
5. 대신 변경되어야 하는 애들만 서비스 도커파일에 넣어둔다면 효율화를 할 수 있고

```
❯ docker build . -t fastapi-app-base:1.0.0 -f Dockerfile.base
```
이런 식으로 -f 를 통해 파일을 지정할 수 있고

그래서 이러고 

```
❯ docker build . -t fastapi-app:1.0.0
```
해서 만들면 (서비스 도커)

그래서 빅 업데이트 할 때 베이스를 업데이트 하고 
서비스 파일을 업데이트를 해서 이제 계속 코드 수정하고 업데이트하고 이런 식인 거 같고

# 05. 도커 스웜 소개, 분산 환경 구성하기 

서비스가 잘 되면 도리 수록 사용자가 늘어남 = 요청 수도 늘어남
그러면 이 늘어난 트래픽은 어떻게 관리할까?

## RPS(Request per Second)
TPS(Transaction per Second)도 있음

초당 요청수

서비스 개발에서는 RPS는 서버 애플리케이션의 성능을 측정하는 주요 지표로 이용하며 이를 통해 시스템의 처리 능력과 안정성을 평가

트래픽이 많은 상황에서의 서비스의 응답성을 확인하기 위함

서버가 어떤 리퀘스트에 대한 부하가 얼마나 걸리는지는 RPS가 모름. 얘는 그냥 개수만을 의미하고, 그런 걸 알려면 레이턴스라는 추가적 정보를 알아야 한다고. 물론 부하가 많다면 RPS가 떨어지긴 할 테니 간접적으로는 그걸 알 수 있을 테고

서버에 대한 스펙, 설계를 산정할 때 RPS가 굉장히 중요한 지표!

## Scale-up, Scale-out

RPS는 결국 분산 환경을 다룰 떄 필요한 건데. 
부하 분산이란 결국 트래픽이 많아지면 이 트래픽을 어떻게 다룰 수 있겠느냐에 대한 이야기로, 여기서 나오는 게 스케일업, 스케일아웃이다 

### Scale-up
스케일업은? -> 무언가를 좀 더 크게 만든다. CPU가 있다면 코어랑 클럭을 알 수 있겠는데, 이 두 개를 높이는 게 Scale Up. 단일 자원이라면 아예 하드웨어적으로 더 좋은 걸 달아버리는 걸 이렇다고 하겠고.

그러나 한계도 존재. 단일 요청의 빠른 응답에는 효과적이지만, 사용자가 늘어나는 경우에는 단일 머신의 한계 (IO, 네트워크 대역폭, 내부 대역폭 등...)으로 효과적으로 많은 요청을 처리할 수가 없음

그리고 단일 머신이다 보니까 업그레이드 할 때 반드시 다운타임이 생기게 됨
### Scale-out
CPU가 한 대 있었으면, 이걸 뭐 6개를 달아버리는 것 -> 이걸 클러스터로 묶어서 요청들을 쪼개 각각의 머신이 돌릴 수 있게 하는 것. 얘는 다운 타임도 없이 업그레이드 / 다운그레이드를 할 수 있음

좀 더 유연하다~

## 부하 분산
Load Balancing

어떤 리퀘스트를 각각의 장치가 할 수 있도록 뿌려주는 게 부하분산. 이 리퀘스트를 각각의 워커들이 작업하게 해서 부하를 경감시키려고 하는 게 목적이자 효과. 이제 이 요청을 어떻게 나눌 건지, 어떻게 처리해서 반환할 건지 설계하는 게 포인트인데, 이런 부분에서 도커 스웜으로 했을 때 좀 더 쉽게 다룰 수 있다

## 도커 스웜 
DockerSwarm
도커 무리~

컨테이너 Ocherstration 도구고, 쿠버네틱스도 오케스트레이션 도구. 근데 이건 거대 기업에서 쓸 정도로 그런 오케스트레이션을 잘 다루고, 도커 스웜은 도커에 내부 내장되어있는 거라 접근성의 차이인듯?

## 도커 스웜 구성
매니저가 하나 있고 워커가 여러개가 있는 느낌
워커는 각각 앱을 가지고 있고. 균등하게 띄우는 게 당연히 좋겠죠?
매니저한테 있는 로드 밸런서가 리퀘스트를 받고, 부하 분산 전략에 따라 워커에게 전달하는 게 로드 밸런서의 역할이고 도커 스웜이 여기에 있다~

이게 개념적인 이름이 아니고 노드 타입이 이렇게 나눠진다는듯

매니저도 앱을 가질 수 있네? 로드 밸런서랑 앱이랑 둘 다 있을 수도 있나봄

그래서 사용자는 로드 밸런서에 요청 날리는 형태라는듯 
# 도커 스웜 실습...?
근데 서버를 띄우셨다네
음 ㅎ;;

exec 오류에 대해?
-> 도커 빌드할 때 FROM에 --platform:amd-64 이런 식으로 해놔야 함. (리눅스 환경이라면)  왜냐면 그 도커 파일을 빌드한 곳에 따라 (칩 이야기하는듯) 오류가 날 수도 있을지도

와 근데 이미지 날릴 때 `docker rmi $(docker images -qa)` 로 쓰시네
고수...

AWS 관련 보안 지식... 인바운드와 아웃바운드 이런 것도 알아야겠지?
도커 스웜 serucity rules라든가. 그래서 인바운드 아웃바운드를 열어주는 게 좋아 보이긴 허네... 

locust?
-> 부하 분산을 도와주는 파이썬 도구
locustfile.py 처럼 어떤 파이썬 코드로다가 로커스트가 실제 유저 동작을 어떤 식으로 할지 정한 다음에 (이 코드에서) 
= 얘도 RPS를 내보내나봐 
게다가 유저 수, 초마다 얼마나 더 붙는지 (점진적 부하) 도 골라줄 수 있다고 

보통 3초 이상 넘어가면 좀 이상한 상황, 5초 이상 가면 크리티컬 하다고...? (물론 서비스 바이 서비스임)

자 이제 스웜을 해보자
docker-compose.yml 파일에 스웜에 대한 것도 들어가게 되고
replicas -> 컨테이너 몇개?

docker swarm init 하면 시작되고
그러면 이제 docker swarm join --token {토큰} 이 나옴
이후 docker node ls로 리스트를ㄹ 볼 수 있고

당연히 init 한 애가 매니저 나머지가 워커가 되고 
docker stack deploy --compose-file {compose 파일 경로} {앱 이름}
하면 네트워크 설정하고 서비스를 결국 띄우게 됨
다음에 치면 이제 업데이트가 되고 (컴포즈 파일에 대해)

docekr service ls 하면 이제 한 서비스로 볼 수 있게 된다

watch -n {시간} -d "명령어" << 이걸로 핑 치듯 볼 수 있는 것도 좋네
업데이트 되면 이제 나온다고 (-d)

그리고 이렇게 하면 하나가 죽어도 나머지가 살아있기 때문에 서비스 자체가 죽지 않는다는 것도 좋아 보이고

이후에는 외부 로드 밸런서를 두고, 이 로드 밸런서가 또 도커 스웜의 매니저랑 연결되어서 로드 밸런싱의 로드 밸런싱도 가능하다고. 즉 로드 밸런서를 위한 장비가 따로 있나봄... 이것도 다 병목을 죽이기 위함이겠지...

부하 분산이 필요한 서비스인지 아닌지를 알아두는 겂도 학습하는ㄷ 데 좋아 보이고

HA구성은 뭐지
아 이중화라고 
마치 LCM-1은 standby하고 LCM-2 는 active하는 그런 구조처럼...
이건 active-standby구조고 active active 구조도 있고...?
아니 교환기에 달려있던 L4 스위치도 로드밸런싱을 위함이었다고...

# 도커 컴포즈
복합적인 컨테이너 구성하기~
얘도 오케스트레이션은 맞으나... 

특징은 개발 및 테스트 목적의 단일 호스트에서 여러 복합적인 컨테이너 구성 및 관리 용이

## Docker Compose vs Docker Swarm
Docker Compose는
- 개발 및 테스트 환경
- 컨테이너 구성의 단순화
- 단일 호스트
- 비교적 쉬운 편

Docker Swarm은
- 프로덕션 환경
- 멀티 호스트 컨테이너 관리 목적
- 멀티 호스트
- 비교적 어려움

물론 도커 스웜이 막 어려운 건 아닌게, 쿠버네틱스나 헬륨 차트? 헬름 차트? 를 이용한 오케스트레이션은 더 어렵다고. 그렇지만 도커 스웜 명령어가 좀 많다 보니까 난이도가 비교적 있다고 할 순 있겠고

## 도커 컴포즈의 컨테이너 구성 원리
스웜에서도 했던 것처럼 얘도 docker-compose.yml 파일을 읽는데 

이 안에 이제 컨테이너 안에 있는 여러가지 컨테이너들을 어떻게 저렇게 잘 엮을 수 있을까? 에 대한 내용이 있는 것이고 단순히 그냥 이 컨테이너 저 컨테이너 있는 게 아니라 어떤 컨테이너는 다른 컨테이너의 앱을 종속성으로 가질 수도 있고 같은 구조인 것이고

이게 없었다면 우리가 하나하나 도커 런을 쳐가면서 이제 해야 했을 테고, 반대로 끌 때에도 하나하나 내려야 했을 텐데 이럴 필요가 없어졌다

# 도커 컴포즈 실습!
도커 컴포즈의 키들을 통하면 이제 한 포트를 통해서 서로서로 다른 앱? 컨테이너들이 통신할 수 있다는데 이거는 nginx의 기능임? 컴포즈의 기능임? -> 내부 통신은 도커의 기능, 그리고 app:8000 app2:8000으로 분배해주는 건 nginx의 로드 밸런싱 기능

강의에선 데스크탑 앱을 하는 이유가 아무래도 도커 엔진을 띄워야 한다는 그런 이유 때문인 거 같기는 한데, 이건 내 기준에선 도커 daemon이 돌아가서일까? 근데 윈도우는 몰라도 맥은 대몬 단위로 서비스가 돌 거 같은디 흠
-> 아님! 왜냐면 결국은 거의 대부분은 데비안/우분투에 기반하여 도커 컴포즈 해서 이미지를 만들고 띄우게 되는데, 이런 과정에서 리눅스 VM이 필요하다. = 이 역할을 해주는 게 맥OS에서는 데스크탑 앱인 거고, 리눅스인 나는 그냥 애초부터 커널이 리눅스 커널이다 보니까 별 문제 없이 가능하다는 의미인듯...

```
Attaching to fastapi-app1-1, fastapi-app2-1, fastapi-app3-1, nginx-1
fastapi-app1-1  | exec /usr/local/bin/python: exec format error
fastapi-app1-1 exited with code 255
fastapi-app3-1  | exec /usr/local/bin/python: exec format error
fastapi-app3-1 exited with code 255
fastapi-app2-1  | exec /usr/local/bin/python: exec format error
fastapi-app2-1 exited with code 255
Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint custom-load-balancer-nginx-1 (f690f6a6a94e7ea7f16f48c72a1a0952c1f22a656ce9d3591c97b1a02aa3119a): Bind for 0.0.0.0:8000 failed: port is already allocate
```

ㅎ;; 개판이네

1. 일단 이미지가 맥OS기준인듯. 그래서 안 도는 거 같고 -> 도커 컴포즈 파일의 문제였고
2. 8000은 누가 점유하고 있는 거지 -> 내 저번 실습이었고

\<img width="871" height="377" alt="image" src="https://github.com/user-attachments/assets/53dabe15-2085-45be-bf2e-242f891ac80d" />

와 보안 문제다 ㅎㅎ

이건 뒤에 z를 넣어서 SELinux에게 레이블을 바꿔주면 된다?

nginx는 순서대로 로드밸런싱을 해준대 랜덤적으로 하는 게 아니라 -> 부하를 다루는 방법인 거 같고, 아이피별 (사용자별)로 하는 방식이 있고 이건 스티키 세션이라고 한대

이런 로드밸런싱 스트래지 전략은 많다

어우 어려워

# 도커 컴포즈 실습 2: MySQL
파일에 (설정에) conf_ 같은 프리픽스를 붙이는 것으로 좀 더 데브옵스 이런 사람들이 더 수정하기 쉽게 만들어주는 그런 것도 있다고 하네 -> 이건 진짜 실무적인 이야기인듯

CIUD가 뭐여?
Swagger은 뭐여?

뭐 나머지는 비슷비슷한듯 ,,

업 다운 말고도 도커 컴포즈는 명령어가 굉장히 많으니 더 알아두면 좋겠죠? 
