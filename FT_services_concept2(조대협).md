#쿠버네티스 개념이해!
용어랑 컨셉이 가장 헷갈린다. 크게 오브젝트 두개의 개념에서 출발한다. 각각을 살펴본다
## 마스터와 노드
클러스터 전체를 관리하는 컨트롤러로서 마스터가 존재. 컨테이너가 배포되는 머신인 노드가 존재한다.
## 오브젝트
기본 오브젝트와, 기본 오브젝트를 생성하고 관리하는 추가적인 기능을 가진 컨트롤러. 오브젝트의 스펙설정이외에 추가정보인 메타 정보들로 구성이 된다.
<br>즉, 기본 오브젝트, 컨트롤러, 설정 및 메타정보 파일 = 오브젝트!
### 오브젝트 스펙
오브젝트는 모두 오브젝트의 특성을 기술한 오브젝트 스펙으로 정의가 된다. 스펙 정의는 2가지 방법이 있는데, 하나는 커맨드라인을 통해 오브젝트를 생성할 때 인자로 값을 전달하여 정의하는 것이고, 다른 방법은 스펙을 정의하는 yaml혹은 json파일을 제작하는것이다.
### 기본 오브젝트
쿠버네티스에 의해 배포 및 관리되는 가장 기본적인 오브젝트는 Pod, Service, Volume, Namespace 4가지가 있다. 이들은 컨테이너화되어 배포되는 애플리케이션의 워크로드를 기술한다.
<br>Pod는 컨테이너화 된 애플리케이션! Volume은 디스크. Service는 로드밸런서, Namespace는 패키지명 정도라고 생각하면 된다.
####Pod
Pod는 가장 기본적인 배포단위. 컨테이너를 포함하는 단위다. 쿠버네티스의 특징중 하나가 컨테이너를 개별적으로 하나씩 배포하는게 아니라 Pod라는 단위로 배포하는데, 이 Pod에는 하나 이상의 컨테이너를 포함한다. 기본 오브젝트는 오브젝트 스펙을 정의하는 yaml파일로 설정해줄 수 있는데, 다음이 간단한 Pod를 정의하는 오브젝트 스펙이다.
`apiVersion:v1`
`kind: Pod`
`metadata:`
 `name: nginx`
`spec:`
 `containers:`
 `-name: nginx`
 `image: nginx:1.7.9`
 `ports:`
 `-containerPort: 8090`

- apiVersion은 스크립트를 실행하기 위한 쿠버네티스 API 버전이다.
- kind에는 리소스의 종류를 정의하는데, Pod를 정의하려고 하기 때문에 Pod라고 넣는다.
- metadata는 이 리소스의 각종 메타 데이터를 넣는데, 라벨이나 리소스의 이름등 각종 메타데이타를 넣는다.
- spec은 리소스에 대한 상세한 스펙(이름, 이미지, 포트)을 정의한다. Pod는 컨테이너를 가지고 있기 때문에 container를 정의한다. 위 예에선, '이름'은 nginx, '도커이미지' nginx:1.7.9, '포트'는 8090을 오픈한다.

pod안에 한개 이상의 컨테이너를 가지고 있을 수 있다고 했는데 왜 개별적으로 하나씩 컨테이너를 배포하지 않고 여러개의 컨테이너를 Pod단위로 묶어 배포할까?
- Pod내의 컨테이너는 IP와 Port를 공유한다. 두개의 컨테이너가 하나의 Pod를 통해 배포될때 localhost:[포트넘버]를 통해 통신이 가능하다. 예를 들어, A컨테이너가 8080 B가 7001포트로 배포되었을때 B에서 A를 호출할때는 localhost:8080으로 호출할수 있고 반대의 경우 localhost:7001로 호출할 수 있다.
- Pod내에 배포된 컨테이너간엔 디스크 볼륨을 공유할 수 있다. 즉, 애플리케이션이 올라간 컨테이너와, 해당 애플리케이션의 로그를 수집하는 프로그램을 다른 컨테이너에 올려두고 그 둘을 같은 Pod에 올리게 되면, 둘은 같은 디스크 볼륨을공유하기 때문에 다른 컨테이너의 정보를 읽어올 수 있다.
>이같은 패턴을 마이크로 서비스 아키텍쳐, 사이드카 패턴이라고 한다.

#### Volume
Pod가 기동할 때 디폴트로 컨테이너마다 로컬 디스크를 생성해서 기동되는데 로컬 디스크의 경우, 컨테이너가 리스타트되거나 새로 배포될 때마다 Pod의 설정에 따라 새롭게 정의되어 배포되기 때문에 기록되어있던 내용이 유실될 수 있다. 결국 데이터를 영속적으로 저장해둘 공간이 필요해지는데 이런 행태의 스토리지를 '볼륨'이라고 한다. 컨테이너의 외장 디스크로 생각하면 된다. Pod가 기동할 때 컨테이너에 마운트 해서 사용한다. 
![](https://t1.daumcdn.net/cfile/tistory/99FC343C5B02D9C810)
>웹 서버를 배포하는 Pod가 위와 같다고 가정해본다. 웹서비스를 서비스하는 Web server 컨테이너. 컨텐츠의 내용인 /htdocs를 업데이트하고 관리하는 content mgmt컨테이너. 로그 메시지를 관리하는 Logger컨테이너.
- Webserver컨테이너는 htdocs디렉토리의 컨테이너를 서비스하고, logs디렉토리에 웹 엑세스 기록을 작성한다.
- Content컨테이너는 htdocs디렉토리의 컨텐트를 업데이트하고 관리한다.
- Logger컨테이너는 logs디렉토리의 로그를 수집한다.

이경우 htdocs라는 컨텐츠 디렉토리는 Webserver와 content컨테이너가 공유해서 사용해야하고, logs디렉토리는 Webserver와 Logger컨테이너가 공유해야한다. 이렇게 서로 다른 컨테이너간 공유해서 사용해야할 디렉토리가 있을 경우 '볼륨'을 사용할 수 있다.
<br>htdocs와 logs볼륨을 각각 생성 -> htdocs볼륨은 Webserver, content mgmt컨테이너에 마운트해서 공유, logs볼륨은 Webserver, Logger컨테이너에서 공유하도록 하면 된다.

#### Service
Pod와 볼륨을 이용해서 컨테이너들을 정의한 후, Pod를 서비스로 제공할때! 하나의 Pod로 서비스하는경우는 드물고 여러개의 컨테이너가 들어간 여러개의 Pod를 서비스하되 이를 '로드밸런서'를 이용해서 '하나의 IP와 포트로 묶어 서비스를 제공'한다.
<br>Pod의 경우, 동적으로 생성되고 장애가 생기면 자동으로 리스타트 되며 동시에 그 IP가 바뀌기 때문에, 로드밸런서에서 Pod의 목록을 각각의 IP 주소로 작성하긴 어렵다. 그리고 오토 스케일링으로 인해 Pod가 동적으로 추가 혹은 삭제되기 때문에 이렇게 추가/삭제된 Pod의 목록을 로드밸런서가 유연하게 선택해 줘야한다. 그래서 사용되는 것이 '라벨'과 '라벨 셀렉터'라는 개념이다.
<br>서비스를 정의할 때, 어떤 Pod를 서비스로 묶을 것인지 정의하는데, 이를 정의하는것이 '라벨 셀렉터'이다. 각 Pod를 생성할 때, '메타데이터 정보 부분'에 라벨을 정의할 수 있다. 서비스는 '라벨 셀렉터'에서 <u>특정 라벨을 가지고 있는 Pod만 선택해서</u> 서비스에 묶게 된다. 즉, Pod의 스펙을 정의하는 yaml파일에서, 컨테이너의 이름, 이미지, 포트를 정의할 수 있고 추가적으로 해당 Pod의 라벨을 정의해서 추후에 서비스할 때, 서비스가 필요로 하는 라벨들을 라벨셀렉터가 모아 하나의 클러스터를 이룰수 있게 해주는 것이다!
<br>서비스를 정의할 때, 어떤 Pod를 서비스로 묶어낼 것인지 정의하는데 이를 yaml에서 설정한 라벨대로 라벨 셀렉터가 찾아 모아 그 Pod간에만 로드밸런싱을 통하여 외부로 서비스를 제공하는 것이다.
![](https://t1.daumcdn.net/cfile/tistory/99B11D475B02D9C802)
>이를 스펙으로 정의해보면
`kind: Service`
`apiVersion: v1`
`metadata:`
 `name: my-service`
`spec:`
 `selector:`
  `app: myapp`
 `ports:`
 `-protocol: TCP`
 `port: 80`
 `targetPort: 9376`
- 리소스 종류는 Service기 때문에 kind는 service로 지정.
- 스크립스를 실행할 api버젼은 v1
- 메타데이타 서비스이름은 my-service
- spec 부분에 서비스에 대한 스펙을 정의. selector에 app:은 myapp인 Pod만 선택, 포트는 TCP이용하되 서비스는 80포트로 서비스, 서비스의 80포트의 요청을 9376포트로 연결해서 서비스를 제공!

#### Namespace
네임스페이스는 한 쿠버네티스 클러스터내의 논리적인 분리단위라고 볼 수 있다. Pod, service는 네임스페이스 별로 생성, 관리 될 수 있고, 사용자의 권한 역시 이 네임 스페이스 별로 나눠서 부여할 수 있다. 즉, 하나의 클러스터 내에, 개발/운영/테스트환경이 있을 때, 클러스터를 개발/운영/테스트 3개의 네임 스페이스로 나눠서 운영할 수 있다. 
- 네임스페이스별로 사용자의 권한을 다르게 설정할 수 있다.
- 네임스페이스별로 리소스의 할당량을 지정할 수 있다. 
- 네임 스페이스별로 Pod, Service등을 나눠서 관리할 수 있다.

주의 할 점은, 네임스페이스는 논리적인 분리 단위이지 물리적이나 기타 장치를 통해서 환경을 분리 한 것이 아니다. 다른 네임 스페이스간의 Pod라도 통신은 가능하다. 물론 네트워크 정책을 이용하여 네임 스페이스간의 통신을 막을 수 있지만 높은 수준의 분리 정책을 원하는 경우 쿠버네티스 클러스터 자체를 분리하는 것을 권장한다. 
![](https://t1.daumcdn.net/cfile/tistory/999A364D5B02D9C834)

#### Label
앞서 설명했듯, 라벨은 쿠버네티스의 리소스(Pod)를 선택해서 서비스를 꾸릴때 사용된다. 각 리소스는 라벨을 가질 수 있고 라벨 검색 조건에 따라 특정 라벨을 가지고 있는 리소스만을 선택할 수 있다. 이렇게 라벨을 선택하여 특정 리소스만 배포하거나 업데이트할 수 있고, 라벨로 선택된 리소스만  Service에 연결하거나, 네트워크 접근 권한을 부여하는 등의 행위를 할 수 있다. <u>라벨은 메타데이타 섹션에 키/값 쌍으로 정의 가능하며, 하나의 리소스에는 하나의 라벨이 아니라 여러개의 라벨을 동시에 적용할 수 있다.</u> 
`metadata: {`
 `labels: {`
 `key1: value1,`
 `key2: value2`
 `}`
`}`
> 셀렉터를 사용하는 방법은 오브젝트 스펙에서 selector라고 정의하고 라벨 조건을 적어 놓으면 된다. 쿠버네티스에선 두가지 셀렉터를 제공하는데, 기본적으로 Equality based selector, Set based selector가 있다. Equality based selector는 같냐 다르냐와 같은 '조건'을 이용하여 리소스를 선택하는 방법으로
- environment = dev
- tier != frontend
식으로 등가 조건에 따라서 리소스를 선택한다.<br>
이보다 향상된 셀렉터는 set based selector로, 집합의 개념을 사용한다.
- environment in (production, qa) -> environment가 production 또는 qa인 경우
- tier notin(frontend, backend) -> tier가 frontend, backend둘다 아닌 경우의 리소스를 선택하는 방법이다.

다음은 my-service라는 이름의 서비스를 정의한 것으로, 셀렉터에서 app: myapp을 정의하여 Pod의 라벨 app이 myapp인 것만 골라서 해당 서비스에 바인딩하여 9376포트로 서비스하는 예제이다.<br>
`kind: Service`
`apiVersion: v1`
`metadata:`
 `name: my-service`
`spec:`
 `selector:`
  `app: myapp`
 `ports:`
 `- protocol: TCP`
 `port: 80`
 `targetPort: 9376`

### 컨트롤러
pod, volume, service, namespace이 4가지 기본 오브젝트로 애플리케이션을 설정하고 배포하는 것이 가능한데, 이를 좀 더 편하게 관리하기 위해 쿠버네티스는 '컨트롤러'라는 개념을 사용한다.
<br>컨트롤러는 기본 오브젝트들을 생성하고 관리하는 역할을 한다. 컨트롤러는 Replication Controller, Replication Set, DaemonSet, Job, StatefulSet, Deployment등이 있다. 각각의 개념을 살펴보자.

#### Replication Controller
Replication controller는 Pod를 관리해주는 역할을 한다. 지정된 숫자로 Pod를 기동 시키고 관리한다.
Replication Controller(이하 RC)는 크게 3가지 파트로 구성된다. Replica의 수, Pod selector, Pod template 3가지.
- Replica 수: RC에 의해 관리되는 Pod의 수. 그 숫자만큼 Pod의 수를 유지하도록 한다. 3이면 3개의 pod만 띄우도록 하고, 이보다 Pod가 모자라면 새로운 Pod를 띄우고 숫자가 많으면 남는 Pod를 삭제한다.
- Pod Selector: 라벨을 기반으로 하여 RC가 관리할 Pod를 가지고 오는데 사용한다.
- Pod template: Pod를 추가로 기동할 때, 어떻게 Pod를 만들지, Pod에 대한 정보(도커 이미지, 포트, 라벨 등)가 필요한데 이를 Pod template라는 부분에 정의한다.
 
![](https://t1.daumcdn.net/cfile/tistory/99D817375B02D9C805)
주의 할 점은 이미 돌고 있는 Pod가 있는 상태에서 RC 리소스를 생성하면 그 Pod의 라벨이 RC의 라벨과 일치하다면 새롭게 생성된 RC의 컨트롤을 받게 된다. 만약 해당 Pod들이 RC에서 정의한 replica 수 보다 많으면, replica 수에 맞게 추가분의 pod를 삭제하고, 모자르면 template에 정의된 pod정보에 따라 새로운 Pod를 생성하는데, 기존에 생성되어 있는 pod가 template에 정의된 스펙가 다를지라도 그 Pod는 삭제되지 않는다. 
<br>예를 들어, 기존 아파치 엔진으로 기동중인 pod가 있는 상태에서 RC의 템플릿을 nginx로 pod를 제작하도록 설정한다 하더라도 아파치 엔진 기반의 pod는 삭제되지 않는다.
![](https://t1.daumcdn.net/cfile/tistory/99C0CA475B02D9C701)
> 이 예제는 nginx라는 이름의 RC를 정의한 것으로, label이 app:nginx인 Pod들을 관리하고, 3개의 Pod가 항상 운영되도록 설정한다. Pod는 app:nginx라는 라벨을 가지면서 이름이 nginx이고 nginx이미지를 사용해서 생성하고 컨테이너 포트는 80번 포트를 이용해서 서비스를 제공한다.

#### ReplicaSet
ReplicaSet은 Replication Controller의 새 버전이라고 생각하면 된다. 큰 차이는 없지만, Replication Controller는 Equality기반 Selector를 이용하는데 반해, Replica Set은 집합 기반의 Selector를 이용한다.

#### Deployment
디플로이먼트는 RC와 RS의 좀 더 상위 추상화 개념이다. 실제 운영에서는 ReplicaSet이나 Replication Controller 를 바로 사용하는 것보다 좀 더 추상화된 Deployment 를 사용하게 된다.
<br>Deployment를 이해하기 위해선 쿠버네티스에서 디플로이먼트없이 어떻게 배포가 이뤄지는지에 대해 이해하면 된다.
<br>다음과 같은 Pod와 RC 가 있다고 하자.
![](https://t1.daumcdn.net/cfile/tistory/99D87C415B02D9C70F)
