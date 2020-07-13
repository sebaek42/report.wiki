# 1단계. 쿠버네티스 실행시키기
먼저 도커를 설치한 후 실행한다. 실행시 화면 우측 상단에 뜨는 도커아이콘 클릭후, preference->Enable kubernetes 한후 어플라이 버튼 체크.
<br>이후 kubectl 명령어를 사용할 수 있게된다. kubectl version, kubectl get pods등..테스트 해볼 수 있음.

# 2단계. 쿠버네티스로 컨테이너 실행시키기
몇가지 방법이 있다. kubectl 명령어로 직접 실행할 수 있고, 컨테이너를 어떻게 실행할지에 대한 상세한 내용을 yaml형식의 파일에 기록해서 사용할 수도 있다. yaml파일을 이용해서 실행하게 되면 버전관리 시스템과 연동해서 해당 컨테이너를 과거엔 어떤사양으로 실행시켰는지 확인할 수 있다는 장점이있다. 
<br>nginx를 컨테이너로 실행시켜 본다면.
<br>```kubectl run nginx --image nginx --port=80```
<br>kubectl명령어를 입력할 때는 kubectl run을 사용하고 실행하려는 컨테이너의 이름을 입력하고 --image옵션에 실행할 컨테이너 이미지를 입력한다. port옵션으로 이 컨테이너가 사용할 포트를 지정한다. 여기서는 nginx라는 이름으로 nginx컨테이너를 실행하도록 했다. 제대로 실행됐는지 확인하기 위해 컨테이너 상태를 확인해본다.
<br>```kubectl get pods```
<br>쿠버네티스에 있는 자원의 현황을 보기위해 가장 많이 사용하는 명령어가 kubectl get이다. get 뒤에 보고싶은 자원과 옵션을 명시해서 현황을 확인할 수 있다. 여기서는 pods를 입력했다. nginx-app-xxxxx로 컨테이너가 생성되고 있는걸 확인할 수 있다. 시간이 지난 후에 running 상태로 컨테이너가 실행된걸 확인할 수 있다. pods는 쿠버네티스 안에서 실행되는 컨테이너들의 모음이다. 쿠버네티스는 컨테이너를 실행할 때 사용하는 가장 작은 단위로 포드를 사용한다. 같은 목적을 지닌 여러개의 컨테이너들을 모아서 하나의 포드로 실행하도록 하고 있다. 포드의 자세한 내용은 뒷부분에 알아보도록 한다. 
<br>쿠버네티스에서는 포드를 실행하기 위해 여러 컨트롤러들을 제공한다. kubectl run으로 포드를 실행시켰을때 기본 옵션은 디플로이먼트 이다. 디플로이먼트를 이용해서 실행중인 포드 수를 늘려보도록 한다. 
<br>```kubectl scale deploy nginx --replicas=2```를 이용해서 포드 개수를 2개로 늘릴수 있다.
<br> 80포트를 이용하도록 설정해서 컨테이너를 띄웠지만 실제로 localhost로 웹브라우저에 접속해보면 사이트에 연결할 수 없다는 메시지가 나온다. 왜냐면 쿠버네티스 내부에서 사용하는 네트워크는 외부와 격리되어 있기 때문이다. 쿠버네티스 내부에 띄운 컨테이너를 외부에서 접근가능하게 하기 위해서는 쿠버네티스의 서비스를 사용해야한다. 서비스를 설정하는 방법은 아래와 같다. 서비스 타입은 ClusterIP, NodePort, LoadBalancer, ExteralName등 4가지가 있다. 서비스 타입에 대한 자세한 내용은 나중에 알아보고, 우선 NodePort를 이용해본다.
<br> ```kubectl expose deployment nginx-app --type=NodePort```
<br> 서비스가 생성되고 ```kubectl get service``` 를 이용해서 서비스가 생성된것을 확인할 수 있다.
<br> 서비스 내용중 Port부분을 보면 80:30362라는 부분이 보인다. 쿠버네티스 내부의 80포트가 30362라는 외부포트와 연결되었다는 의미이다. 이제 브라우저에서 localhost:30362로 접근해보면 nginx페이지가 보이는걸 확인할 수 있다. kubectl describe 명령을 통해 더 상세한 내용 확인 가능하다. 
<br> 다음처럼 입력하면 사용한 자원들이 쿠버네티스에서 지워지는걸 확인할 수 있다.
<br> kubectl delete deployment nginx
<br> kubectl delete service nginx

---

## Mandatory Part 필수 요소
<br/> 1. 서로다른 서비스들의 기본 구조를 세팅해야 한다. 이를 위해선 Kubernetes를 사용해야한다. 
> multi-service cluster를 셋업해야한다. 각각의 서비스들은 지정된 컨테이너에서 실행되어야 한다.

<br> 2. 각각의 컨테이너는 무조건 Alpine Linux를 통해 빌드되어야 하며, 관련된 서비스와 똑같은 이름으로 지어져야 한다.
<br> 3. setup.sh로 인해 호출될 도커파일을 만들어야한다.사용할 이미지는 직접 빌드해야하며 도커헙의 이미지를 끌어사용하는것은 금지되어있다.
<br> 4. 다음은 추가적으로 셋업해야할 것들이다.
> 1) 쿠버네티스 웹 대시보드는 나의 클러스터 관리를 도와줄것이다.
<br> 2) Load Balancer는 내 서비스를 외부에서 접근하는 것을 관리해줌. 내 클러스터로 들어올수 있는 유일한 입구가 될 것임. port들이 서비스와 지속적으로 연결되어있게끔 해야만 한다.
<br> 3) Nginx 서버는 80과 443 port를 보고있게한다. 포트 80은 http가 될 것이고, 이는 301~443포트로 systematic redirection되어 https가 될 것이다. page displayed does not matter
<br> 4) FTPS 서버는 포트 21을 보게 해야 한다.
<br> 5) WordPress 웹사이트는 포트 5050을 보도록 해야하며 MySQL데이터베이스와 연동되어야한다.
<br> 6) WordPress와 MySQL데이터베이스는 분리된 컨테이너에서 실행되어야 한다.
<br> 7) WordPress웹사이트는 administrator와 몇몇 유저를 가질 수 있어야 한다.
<br> 8) PhpMyAdmin은 5000포트를 보고있어야 하며 MySQL데이터베이스와 연동되어야 한다.
<br> 9) Grafana 플랫폼은 3000포트를 보고 있어야 하며 InfluxDB 데이터베이스와 연동되어야 한다.
<br> 10) Grafana 는 내 '모든' 컨테이너들을 모니터링할 것이다. 나는 각 서비스당 하나의 대쉬보드를 생성해야한다.
<br> 11) InfluxDB와 Grafana는 두개의 서로다른 컨테이너에서 실행되어야 한다.
<br> 12) 두 데이터베이스 컨테이너가 크래쉬나 중지될 상황엔 데이터가 persist할 수 있도록 해야한다.
<br> 13) SSH에 로그인함으로써 Nginx컨테이너에 액세스할 수 있어야 한다.
<br> 14) 모든 컨테이너는 내부에 문제가 생겼을경우 재시작 할 수 있어야한다.

### 주의
>Node Port service, Ingress Controller object, kubectl port-forward command 는 사용 금지된다. 내 Load Balancer가 클러스터의 유일한 입구가 되어야 한다!

### 팁
>Cloud Provider가 제공하는 Load Balancer는 무용지물일것이다. 차라리 MetalLB를 뒤져봐라
<br>보안은 중요하다. 노출되면 안되는 서비스는 노출시키지 말아라