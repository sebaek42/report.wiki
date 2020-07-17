# Replication Controller를 이용해 서비스를 배포해본다
## 1. 도커 파일 만들기
node.js로 간단한 웹서버를 만들어 도커로 패키징 해보자. 실습을 진행하기 위해 로컬 환경에 도커와 node.js가 설치되어있어야 한다. 이 두부분은 생략하도록한다. 실습환경은 node.js carbon버전 8.11.3, 도커 맥용 18.05.0-ce, build f150324를 사용했다.

### node.js 애플리케이션 준비하기
node.js로 간단한 웹 애플리케이션을 제작해보자. server.js라는 이름으로 아래 코드를 작성한다.
```
var os = require('os');

var http = require('http');
var handleRequest = function(request, response) {
  response.writeHead(200);
  response.end("Hello World! I'm "+os.hostname());
  //log
  console.log("["+ Date(Date.now()).toLocaleString()+"]"+os.hostname());
}
var www = http.createServer(handleRequest);
www.listen(8080);
```
이 코드는 8080포트로 웹서퍼를 띄워서 접속하면 "Hello World!"문자열과 함께 서버의 호스트명을 출력해준다. 그리고stdout에 로그로 시간과 서버의 호스트명을 출력해준다. 코드 작성이 끝났다면 서버를 실행해본다.
<br>%node server.js
<br>localhost:8080으로 브라우저에 접속하면 다음과 같은 결과를 얻을 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/99C0E34B5B25C3AE33)
그리고 콘솔화면에는 아래와 같이 시간과 호스트명이 로그로 함께 출력된다.
![](https://t1.daumcdn.net/cfile/tistory/99CE61385B25C3AE20)

### 도커로 패키징하기
그러면 이 node.js 애플리케이션을 도커 컨테이너로 패키징 해보자. Dockerfile이라는 파일을 만들고 아래 코드를 작성한다.
```
FROM node:carbon
EXPOSE 8080
COPY server.js .
CMD node server.js > log.out
```
이 코드는 node.js carbon컨테이너 이미지를 베이스로 한후 앞서 작성한 server.js코드를 복사한뒤 node server.js > log.out명령어를 실행하도록 하는 컨테이너를 만드는 설정파일이다. 설정파일이 준비되었으면 도커 컨테이너 파일을 만들어 보자
<br> % `docker build -t gcr.io/terrycho-sandbox/hello-node:v1 .`
<br> docker build명령은 컨테이너를 만드는 명령이고, -t는 빌드될 이미지에 태그를 정하는 명령이다. 빌드된 컨테이너 이미지는 gcr.io/terrycho-sandbox/hello-node로 태깅되는데, 이는 향후 구글 클라우드 컨테이너 레지스트리에 올리기 위해서 태그 명을 구글 클라우드 컨테이너 레지스트리의 포맷을 따른 것이다. ([HOST_NAME]/[GOOGLE PROJECT-ID]/[IMAGE NAME])
<br><br>gcr.io/terrycho-sandbox는 도커 이미지가 저장될 레포지토리의 경로를 위의 규칙에 따라 정의한 것인데
- gcr.io는 구글 클라우드 컨테이너 레포지토리 US 리전을 지칭하며
- terrycho-sandbox는 대협님의 구글 프로젝트 ID를 나타낸다.
- 이미지명을 hello-node로 지정했다.
- 콜론(:)으로 구별되어 정의한 부분은 태그 부분으로, 여기선 v1으로 태깅했다.

이미지는 위의 이름으로 지정하여 생성되어 로컬에 저장된다.
![](https://t1.daumcdn.net/cfile/tistory/99BF513B5B25C3AE2F)
<br>빌드를 실행하면 위와 같이 node:carbon이미지를 읽어와서 필요한 server.js파일을 복사하고 컨테이너 이미지를 생성한다. 컨테이너 이미지가 생성되었다면 로컬 환경에서 이미지를 기동시켜본다. 
<br><br>% `docker run -d -p 8080:8080 gcr.io/terrycho-sandbox/hello-node:v1` 명령어로 컨테이너를 실행할 수 있다.
-d 옵션은 컨테이너를 실행하되 백그라운드 모드로 실행하도록 하는것이고, -p는 포트 매핑으로 앞의 번호가 밖으로 노출시키는 포트이며 뒤의 번호가 컨테이너에서 돌고있는 포트이다. -p 9090:8080이면 컨테이너의 8080포트를 9090으로 노출시켜서 서비스한다는 뜻이다. 여기서는 컨테이너 포트와 서비스로 노출되는 포트를 동일하게 8080으로 설정했다.
<br><br> 컨테이너를 실행한 후, docker ps명령어를 이용해 확인해보면 아래와 같이 hello-node:v1 이미지로 컨테이너가 기동중인것을 확인할 수 있다. 
![](https://t1.daumcdn.net/cfile/tistory/996F0D3F5B25C3AE28)
다음, 브라우저를 통해 localhost:8080에 접속해보면 호스트명이 출력되는것을 확인할 수 있다. 로그가 제대로 출력되는지 확인하기 위해, 컨테이너 이미지에 쉘로 접속해볼 수 있다. 접속 방법은 % `docker exec -it [컨테이너id] /bin/bash` 를 실행하면 된다. 컨테이너 ID는 앞의 docker ps 명령을 이용하여 기동중인 컨테이너 명을 봤을때 처음 찍히는 부분이 컨테이너 ID다. hostname 명령을 실행하여 호스트 명을 확인해보면 웹브라우저에 찍힌 값과 동일한것을 확인할 수 있다. 디렉토리에는 sever.js파일이 복사되어있고, log.out파일이 생성된것을 볼 수 있다. cat log.out을 이용해서 보면 시간과 호스트명이 로그로 출력된것을 확인할 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/99E91C3C5B25C3AE26)
## 2. 쿠버네티스 클러스터 준비
### 구글 클라우드 계정 준비
계정 생성은 http://bcho.tistory.com/1107 문서 참조
### 쿠버네티스 클러스터 생성하기
쿠버네티스 클러스터를 생성해보자. 클러스터 생성은 구글 클라우드 콘솔의 kubernetes Engine > Clusters 메뉴에서 create를 선택하면 클러스터 생성이 가능하다.
![](https://t1.daumcdn.net/cfile/tistory/99D8D54D5B25C3AE24)
클러스터 이름 설정 - 배포할 존 선택 - Machin type(클러스터의 노드 머신타입) - Node image(노드에 사용할 OS이미지..container optimized os가 도커 최적화) - node 의 수를 size에서 설정
### gcloud 와 kubectl 설치
클러스터 설정이 끝났으면 gcloud를 인스톨한다. kubectl은 쿠버네티스의 CLI로 gcloud를 인스톨한 후에 gcloud components install kubectl 명령을 통해 설치할 수 있다.
### 쿠버네티스 클러스터 인증 정보 얻기
gcloud와 kubectl명령을 설치했으면 이 명령어들을 사용할때마다 쿠버네티스에 대한 인증이 필요한데 인증에 필요한 인증 정보는 아래 명령어를 사용하면 자동으로 사용된다.<br>
`gcloud container clusters get-credentials CLUSTER_NAME`
<br> 여기서는 클러스터명이 terry-gke10이기 때문에 CLUSTER_NAME에 이를 넣는다.
<br>명령어 설정이 끝나면 gcloud 명령이 제대로 작동하는지 확인하기 위해 현재 구글 클라우드내에 생성된 클러스터 목록을 읽어오는 gcloud container clusters list명령어를 실행해본다.
![](https://t1.daumcdn.net/cfile/tistory/999143425B25C3AE29)
위와같이 terry-gke-10이름으로 asia-northeast1-c존에 쿠버네티스 1.10.2-gke.3버전으로 클러스터가 생성된걸 볼 수 있고 노드는 3개가 실행중인것을 볼 수 있다.
## 3. 쿠버네티스에 배포하기
구글 클라우드에 쿠버네티스 클러스터를 생성했고 사용하기 위한 준비가 되었다. 앞에 만든 도커 이미지를 패키징 하여 이 쿠버네티스 클러스터에 배포해보도록 하자. 여기선 도커 이미지르 ㄹ구글 클라우드내의 도커 컨테이너 레지스터리에 등록한후 이 이미지를 이용하여 ReplicationController를 통해 3개의 Pod를 구성하고 서비스를 만들어 Pods들을 외부 IP를 이용해 서비스를 제공할 것이다.

### 도커 컨테이너 이미지 등록하기
앞에서 만든 도커 이미지를 구글 클라우드 컨테이너 레지스트리에 등록해보자. GCR은 구글 클라우드에서 제공하는 컨테이너 이미지 저장 서비스로, 저장 뿐아니라 CI/CD도구와 연동하여 자동으로 컨테이너 이미지를 빌드하는 기능, 등록되는 컨테이너 이미지에 대해 보안적인 문제가 있는지 스캔해주는 기능 등 다양한 기능을 제공한다.
<br><br> 컨테이너 이미지를 로컬환경에서 도커 컨테이너 저장소에 저장하려면 docker push라는 명령을 사용하는데 여기서 GCR을 컨테이너 이미지 저장소로 사용할 것이기 때문에 GCR에 대한 인증이 필요하다. 인증은 한번만 해놓으면 되는데 %`gcloud auth configure-docker`명령을 이용하면 인증 정보가 로컬 환경에 자동으로 저장된다.
<br>인증이 완료되었다면 docker push명령을 이용해 이미지를 GCR에 저장한다.
`docker push gcr.io/terrycho-sandbox/hello-node:v1`
<br><br>명령어를 실행하면 GCR에 hello-node이미지가 v1태그로 저장된다.
이미지가 GCR에 잘 저장되었는지 확인하기 위해 구글 클라우드 콘솔에 Container Registry 메뉴에서 Images라는 메뉴에 들어가보자.
### ReplicationController등록
컨테이너 이미지가 등록되었으면 이 이미지를 이용해서 Pod를 생성해보자. Pod생성은 Replication Controller를 생성하여 rc가 Pod생성 및 컨트롤을 하도록 한다.
rc 생성을 위한 .yaml파일을 만든다.
```
apiVersion: v1
kind: ReplicationController
metadata:
  name: hello-node-rc
spec:
  replicas: 3
  selector:
    app: hello-node
  template:
    metadata:
      name: hello-node-pod
      labels:
        app: hello-node
      spec:
        containers:
        - name: hello-node
          image: gcr.io/terrycho-sandbox/hello-node:v1
          imagePullPolicy: Always
          ports:
          - containerPort: 8080
```
hello-node-rc라는 이름으로 rc를 생성하는데 replica를 3으로 해서 총 3개의 pod를 생성하도록 한다. 템플릿 부분에 컨테이너 스펙에 컨테이너 이름은 hello-node로 하고 이미지는 앞서 업로드한 gcr.io/terrycho-sandbox/hello-node:v1를 이용해 컨테이너를 만들도록 한다. 컨테이너의 포트는 8080을 오픈한다. 템플릿 부분에서 app이라는 이름의 라벨을 생성하고 그 값을 hello-node로 지정했다. 이 라벨은 나중에 서비스에 의해 외부로 서비스될 pod들을 선택하는데 사용된다.
<br><br>여기서 imagePullPolicy: Always라고 설정한 부분이 있는데, 이는 Pod를 만들때마다 매번 컨테이너 이미지를 확인해서 새 이미지를 사용하도록 하는 설정이다. 컨테이너 이미지는 한번 다운로드 되면 노드에 저장이 되어 있게 되고, 사용이 되지 않는 이미지중 오래된 이미지는 kublet이 가비지 컬렉션 정책에 따라 이미지를 삭제하게된다. 문제는 노드에 이미 다운되어있는 이미지가 있을 경우 컨테이너 생성시 노드에 이미 다운로드 되어있는 이미지를 사용한다. 컨테이너 레포지토리에 같은 이름으로 이미지를 업데이트 하거나 심지어 그 이미지를 삭제하더라도 노드에 이미지가 이미 다운로드 되어있으면 다운로드된 이미지를 사용ㅇ하기 때문에 업데이트 부분이 반영되지 않는다. 이를 방지하기 위해 imagePullPolicy를 : Always로 해주면 컨테이너 생성시마다 이미지 리파지토리를 검사해서 새 이미지를 가지고 오기 때문에 업데이트된 내용을 제대로 반영할 수 있다.
<br> %`kubectl create -f hello-node-rc.yaml`명령어를 실행해서 rc와 pod를 생성한다.
아직 서비스를 붙이지 않았기 때문에 pod들은 외부 ip를 이용해서 서비스가 불가능하다. 쿠버네티스 클러스터 내부의 pod를 이용하여 내부ip간 통신해보기 위해 pod에서 pod를 호출해보자. kubectl get pods로 pods들의 이름을 확인할 수 있고, kubdectl describe pod [pod명]명령을 이용하면 해당 pod의 상세정보를 볼 수 있다. hello-node-rc-2hpgg pod의 cluster ip를 확인하면 10.20.1.27인것을 확인할 수 있다. 
<br><br>kubectl exec 명령을 이용하면 쉘 명령어를 실행할 수 있는데, hello-node-rc-rsdzl pod에서 첫번째 pod인 hello-node-rc-2phgg의 ip인 10.20.1.27의 8080포트로 curl을 이용해 HTTP요청을 보내보면 다음과 같이 정상적으로 응답이 오는걸 볼수있다.
![](https://t1.daumcdn.net/cfile/tistory/9953853D5B25C3AE31)

### 서비스 등록
rc와 pod생성이 끝났으면 이제 서비스를 생성해서 pod들을 외부 ip로 서비스 해보자
서비스를 위한 .yaml파일을 만든다
```
apiVersion: v1
kind: Service
metadata:
  name: hello-node-svc
spec:
  selector:
     app: hello-node
  ports:
     - port: 80
       protocol: TCP
       targetPort: 8080
  type: LoadBalancer
```
selector부분에 app: hello-node 로 지정하여 pod들 중 라벨의 키가 app이고 값이 hello-node인 pod들만 모아 서비스에 연결하도록 지정했다. 다음 서비스의 포트는 80으ㅡ로 지정하였고 pod의 port는 8080으로 지정했다.
![](https://t1.daumcdn.net/cfile/tistory/99F90E345B25C3AE1D)
서비스가 배포되면 다음과 같은 구조가 된다. %`kubectl create -f hello-node-svc.yaml` 명령을 이용하면 서비스가 생성된다.
<br>생성된 서비스의 외부 ip를 얻기 위해 kubectl get svc명령을 실행해본다.
IP가 할당된걸 확인할 수 있다.

### RC 테스트
rc는 pod의 상태를 체크하다가 문제가 있으면 다시 pod를 기동해주는 기능을 한다. 테스트를 위해 강제로 모든 pod를 제거해보자. `kubectl delete pod --all`을 이용. 다시 `kubectl get pod`으로 pod을 확인해보면 3개의 pod가 제거되고 새롭게 3개의 pod가생성된것을 확인할 수 있다.
운영중에 탄력적으로 pod의 개수를 조정할 수 있는데 kubectl scale명령을 이용하면 된다. `kubectl scale --replicas=[size] rc/[rc명]`으로 사용.

### 자원정리
테스트가 끝났으면 서비스, rc, pod를 삭제해보자
- 서비스 삭제는 kubectl delete svc --all
- rc 삭제는 kubectl delete rc --all
- pod 삭제는 kubectl delete pod --all

을 사용한다. 삭제시 주의할 점은 pod를 삭제하기 전에 먼저 rc를 삭제해야 한다. 아니면 pod가 삭제된 후 rc에 의해 다시 새로운 pod가 생성될 수 있다.
