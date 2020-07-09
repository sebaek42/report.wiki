# Ft_service
ft_service 는 쿠버네티스를 소개해 줄 것이다. 쿠버네티스를 활용하여 클러스터 매니지먼트하는 법과 배포하는 법을 배우게 될 것이다. 과제를 통해 네트워크를 가상화하고 "클러스터링"하게 될 것이다.

# General instructions
<br/>설정관련한 모든 파일들은 src라는 이름의 디렉토리에 보관해야 한다
<br/>모든 요소들을 셋업 해 줄 setup.sh 라는 스크립트파일을 깃레포의 루트에 위치시켜야 한다
<br>해당 과제는 이전과 최신의 관습을 요구한다. 따라서 도커, 쿠버네티스 등에 대한 문서를 많이 읽기를 추천한다.
<hr>

# Mandatory Part 필수 요소
<br/> 1. 서로다른 서비스들의 기본 구조를 세팅해야 한다. 이를 위해선 Kubernetes를 사용해야한다. 
> multi-service cluster를 셋업해야한다. 각각의 서비스들은 지정된 컨테이너에서 실행되어야 한다.
<br> 각각의 컨테이너는 무조건 Alpine Linux를 통해 빌드되어야 하며, 관련된 서비스와 똑같은 이름으로 지어져야 한다.<br>또한 setup.sh로 인해 호출될 도커파일을 만들어야한다.사용할 이미지는 직접 빌드해야하며 도커헙의 이미지를 끌어사용하는것은 금지되어있다.
<br>다음은 추가적으로 셋업해야할 것들이다.
> 쿠버네티스 웹 대시보드는 나의 클러스터 관리를 도와줄것임.
<br> Load Balancer는 내 서비스를 외부에서 접근하는 것을 관리해줌. 내 클러스터로 들어올수 있는 유일한 입구가 될 것임. port들이 서비스와 지속적으로 연결되어있게끔 해야만 한다.
<br> Nginx 서버는 80과 443 port를 보고있게한다. 포트 80은 http가 될 것이고, 이는 301~443포트로 systematic redirection되어 https가 될 것이다. page displayed does not matter
<br> FTPS 서버는 포트 21을 보게 해야 한다.
<br> WordPress 웹사이트는 포트 5050을 보도록 해야하며 MySQL데이터베이스와 연동되어야한다.
<br> WordPress와 MySQL데이터베이스는 분리된 컨테이너에서 실행되어야 한다.
<br> WordPress웹사이트는 administrator와 몇몇 유저를 가질 수 있어야 한다.
<br> PhpMyAdmin은 5000포트를 보고있어야 하며 MySQL데이터베이스와 연동되어야 한다.
<br> Grafana 플랫폼은 3000포트를 보고 있어야 하며 InfluxDB 데이터베이스와 연동되어야 한다.
<br> Grafana 는 내 '모든' 컨테이너들을 모니터링할 것이다. 나는 각 서비스당 하나의 대쉬보드를 생성해야한다.
<br> InfluxDB와 Grafana는 두개의 서로다른 컨테이너에서 실행되어야 한다.
<br> 두 데이터베이스 컨테이너가 크래쉬나 중지될 상황엔 데이터가 persist할 수 있도록 해야한다.
<br> SSH에 로그인함으로써 Nginx컨테이너에 액세스할 수 있어야 한다.
<br> 모든 컨테이너는 내부에 문제가 생겼을경우 재시작 할 수 있어야한다.

## 주의
>Node Port service, Ingress Controller object, kubectl port-forward command 는 사용 금지된다. 내 Load Balancer가 클러스터의 유일한 입구가 되어야 한다!

## 팁
>Cloud Provider가 제공하는 Load Balancer는 무용지물일것이다. 차라리 MetalLB를 뒤져봐라
<br>보안은 중요하다. 노출되면 안되는 서비스는 노출시키지 말아라