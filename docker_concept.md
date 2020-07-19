# 도커 이미지 - 도커 컨테이너 - 대시보드로 관리
## 도커 이미지
도커 컨테이너는 '도커 이미지'로 설정된 독립적인 파일시스템을 사용함.
이 '도커 이미지'는 컨테이너의 파일시스템을 담아야 하기 때문에 필요한 모든 애플리케이션, 변수, 스크립트등 에 대한 정보를 전부 갖고 있어야한다. 컨테이너의 환경변수, 메타데이터등과 같은 설정 까지도 담아야한다.
### 도커파일
이미지를 토대로 빌드하기 위해선 도커파일이 필요하다. 대충 문법은
<br>FROM, WORKDIR, COPY, RUN, CMD 등.
<br>도커파일을 만들고나면 docker build로 이미지를 만들어낼 수 있다.
<br>`docker build -t getting-started .`-t옵션은 사람이 이미지를 구별하기 쉽게 이름을 붙이는 플래그라고 보면 된다. 맨뒤의 .은 현재 파일 위치에있는 도커파일을 사용한다는 뜻. 
### 이미지 실행
`docker run -d -p 80:80 getting-started`
만든 이미지를 실행시키는 명령어. -d는 백그라운드에서 돌리겠다. -p는 포트연결설정. 아까 이미지 빌드할때 붙였던 태그이름 getting-started로 어떤 이미지를 실행시킬지 지정할 수 있다. 이미지 확인은 `docker image ls`
<br> 실행시 로컬호스트:3000으로 접속하면 애플리케이션을 사용해볼수있다.
### 업데이트반영
소스코드를 수정후 다시 빌드해서 새로운 이미지를 build하고 위와 같은 포트로 다시 run했을때 오류가 뜰것이다. 이미 80포트를 사용하고있기 때문. 이전 버전 컨테이너는 지워야 사용할수있는데, 두가지 방법이있음. `docker ps`명령어로 현재 실행중인 컨테이너ID를 파악한 후 `docker stop [container id]` 후 `docker rm [container id]`를 하거나, 대시보드에서 클릭으로 삭제하거나. stop하고 rm하는게 귀찮다면 rm -f로 강제로 삭제가능.
## 이미지 공유하기
내가 만든 이미지를 공유하기 위해선 Docker registry를 사용해야함. 기본적으로 설정된 레지스트리는 Docker hub임. 이미지 공유는 이 허브에 푸쉬를 해서 이뤄진다고 보면됨. 일단 Docker hub에 접속해서 로그인. 이미지를 푸쉬할 레포지토리를 생성. 레포지토리 이름은 이미지 태그와 동일한 getting-started, Public에 체크. 레포지토리를 생성하면 예제 형식의 푸쉬 커맨드를 보여줌. 이렇게 생겼을거임 `docker push sebaek42/getting-started` 앞의 sebaek42는 도커헙 계정의 namespace임! 저대로 명령어를 내려보면 오류가 뜰것임. 왜 그럴까? 푸쉬 명령어는 이미지 이름 'sebaek42/getting-started'를 찾으려 노력했을거야. docker image ls해보면 이런 이름의 이미지는 없다는걸 발견할거야. 이를 위해, 빌드한 우리의 이미지를 'tag' 함으로서 다른 이름을 줄수있음! 일단 CLI환경에서 `docker login -u sebaek42`로 로그인을 해. 그 다음 docker tag 커맨드로 getting-started 이미지에 새로운 이름을 부여해줘. `docker tag getting-started sebaek42/getting-started`. 이제 다시 푸쉬하면 푸쉬가 될것이다. 
### 푸쉬한 이미지 테스트해보기
Play with Docker에서 ADD NEW INSTANCE클릭하고, 브라우저에 터미널이 뜨면 docker run -dp 3000:3000 sebaek42/getting-started를 해서 테스트해볼수있다!
## 컨테이너 볼륨. DB 영속시키기!
이미지를 새롭게 빌드해서 실행할때마다 db내용이 날아가는건 좋지 않겠지. 일단 컨테이너의 파일시스템을 이해해보자. 컨테이너가 실행되면 이미지로부터 다양한 레이어를 가져다 파일시스템을 꾸린다. 각각 컨테이너들은 "scratch space"라는 공간을 부여받는데, 여기서 create/update/remove file작업이 이뤄진다. 즉, 같은 이미지로 빌드된 컨테이너라도 실행시 사용되는 저장공간이 다르기 때문에 파일변경에 따른 영향을 미칠 수 없다. 
### 예제로 살펴보기
`docker run -d ubuntu bash -c "shuf -i 1-10000 -n 1 -o /data.txt &&  tail -f /dev/null"`명령어를 통해 '우분투'라는 태그 이름의 이미지를 도커헙에서 가져와 실행시켜서 1~1만중 하나의 랜덤한 숫자를 data.txt에 넣어줘본다. `docker exec [container id] cat /data.txt`를 하면 랜덤한 숫자를 확인할 수 있다. 이번엔 똑같이 nginx라는 이름의 이미지를 실행시켜보자. `docker run -it ubuntu ls /`이번엔 아까 만들었던 data.txt가 없는걸 확인할 수 있는데, 이처럼 같은 이미지로 빌드해도 같은 저장공간을 가지지못하므로 컨테이너 내에서 수정된 파일들이 다른 컨테이너에 영향을 미칠 수 없다.
### 컨테이너 볼륨
볼륨이 있다면 한 컨테이너 내의 변경사항이 다른 컨테이너에도 영향이 가도록 할 수 있다.
Volume는 컨테이너의 특정 파일시스템 경로를 호스트 머신에 연결시켜준다. 이를 마운트라고 표현하는데, 컨테이너 속 디렉토리가 마운트되면, 그 디렉토리 내부의 변경사항들은 호스트머신에게 보여질 수 있게된다. 컨테이너 재실행시 같은 디렉토리에 마운트를 하면 변경사항이 저장된 파일을 볼 수 있게 된다. 이러한 볼륨엔 두가지 타입이 있다. named volume부터 살펴보자
### 실험해보기
디폴트로 우리의 todo앱은 데이터를 /etc/todos/todo.db의 SQLite Database에 저장한다. 하나의 데이터베이스 파일을 가지고있는데 이 파일을 호스트에 persist 시킬 수 있다면 다음 컨테이너도 이를 볼 수 있을것이다. 볼륨을 생성하고 이 볼륨을 데이터가 위치한 디렉토리와 붙여준다면 데이터를 지속시킬수 있게 된다. 이과정을 마운팅이라고 한다. 우린 named volume을 사용한다 그랬지? 담아줄 볼륨을 생성할때 이름을 붙여줄것이다. 
- 1. `docker volume create [이름]` 여기선 docker volume create todo-db로 한다. 
- 2. 볼륨없이 실행중인 우리의 컨테이너를 잠시 멈춰주거나 삭제한다.
- 3. `docker run -dp 3000:3000 -v todo-db:/etc/todos getting-started` 컨테이너를 다시 실행해주되, -v로 볼륨 마운트를 특정해준다. 
- 4. 로컬호스트에 접속해서 아이템몇개 추가해준뒤 컨테이너 삭제후 다시 이미지를 실행시켜보면 데이터가 남아있는걸 확인할 수 있다!!!!
#### named volume사용시
docker volume create [볼륨이름] -> docker run -dp 80:80 -v [볼륨이름]:[마운트할 이미지의 디렉토리]
<br>그럼 되긴하는데, 그럼 도커는 실제로 어디에 데이터를 저장해두는걸까?
<br>`docker volume inspect [볼륨이름]`으로 살펴볼수있다.
"Mountpoint"가 실질적인 저장위치. 대부분의 장치들이 해당 경로로 접근하려면 루트권한이 필요하긴함

### Bind Mount
이름있는 볼륨으로 데이터 영속시키는법을 알아봤지? 이 방법은 우리 데이터가 어디에 저장되있는지 걱정할 필요가 없는 상황에 유용하게 쓰일수있다. 반면, bind mount의 경우엔 우리가 호스트의 마운트포인트를 정확하게 지정해줄수있다. 데이터를 영속시키기 위해 사용하기도 하지만 주 목적은 바로 컨테이너에 데이터를 제공할때 사용한다. 어플작업을 할때 우리는 bind mount를 통해 우리의 소스코드를 컨테이너와 연결해줘서 코드 변경을 컨테이너가 바로바로 반영할 수 있도록 해서 변경된 결과를 바로 바로 확인해야할 경우가 종종생기는데 그때 활용할 수 있는것이다. Node-based appications에선 nodemon 이라는 툴이 파일변경과 재시작하기 최적이다. 
#### 네임드 볼륨과 바인드 마운트
바인드 마운트와 네임드 볼륨은 볼륨의 대표적인 두 타입이라고 할 수 있다. 물론 다른 타입들도 많이 있다. (SFTP, Ceph, NetApp, S3 등)
| |네임드 볼륨|바인드 마운트|
|:--:|:---:|:---:|
|Host location|Docker가 고름|내가 정함|
|Populates new volume with container contents| O | X |
|Supports Volume Drivers| O | X |

## 개발모드 컨테이너
개발흐름을 지원하는 컨테이너..컨테이너 안에서 작업하려면?
- 소스코드를 컨테이너에 Mount한다
- 개발에 필요한 모든 의존성요소들(dependencies)을 설치한다
- nodemon 시작시키고 filesystem changes를 살펴본다

### 해보자!
주의. 실행중인 getting-started 컨테이너가 없도록!
```
docker run -dp 3000:3000 \
  -w /app -v "$(pwd):/app" \
  node:12-alpine \
  sh -c "yarn install && yarn run dev"
```
- `-dp 3000:3000` : 백그라운드에서 포트3000:3000으로 매핑
- '-w /app` : working directory를 /app으로 정의. 커맨드가 실행될 디렉토리의 위치
- `-v "$(pwd):/app"` : 호스트의 현재 디렉토리를 컨테이너의 /app디렉토리에 바인드 마운트
- `node:12-alpine` : 사용할 이미지..도커파일을 통해 빌드될 우리 이미지의 베이스가 되는 이미지였지(FROM)
- `sh -c "yarn install && yarn run dev"` : 커맨드. 알파인은 bash쉘이 없으므로 sh쉘을 사용할거임. 이 sh쉘을 시작하기 위한 커맨드로 sh를 사용하고 yarn install 명령으로 모든 dependencies를 설치할거임. 그리고 난뒤 && yarn run dev명령어로 모든 dependencies를 실행시킬것임. 이때 package.json을 본다면 dev스크립트가 nodemon을 시작시키는 내용이 있다는걸 볼 수 있음

docker logs -f [container id]로 로그를 볼 수 있음. 컨트롤 C로 로그화면에서 나갈수있음.
<br><br>이제 어플에 변경을 가해보자. src/static/js/app.js파일로 가서 Add item버튼을 Add로 바꿔보자. 109번째 줄. localhost를 새로고침하면 그 즉시 변경이 반영된걸 볼 수 있음!! <br>변경이 다 끝났으면 컨테이너를 멈추고 docker build -t getting-started . 으로 새로운 이미지를 빌드하면 끝!
<br>바인드 마운트를 사용하는건 로컬환경에서 개발할때 자주 사용된다. 이 방법의 이점은 개발에 사용되는 컴퓨터가 모든 빌드관련 툴이나 환경을 가지고 있지 않더라도 할 수 있다는것이다. docker run 커맨드를 통해 개발 환경이 pulled되고 사용가능해진다. 

