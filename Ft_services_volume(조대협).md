# 쿠버네티스 볼륨(디스크)
> 쿠버네티스의 디스크 서비스인 볼륨에 대해 알아본다. 볼륨이란 Pod에 종속되는 디스크다. Pod단위이기 때문에 그 Pod에 속해있는 컨테이너가 공유해서 사용할 수 있다.

## 볼륨의 종류
쿠버네티스의 볼륨은 여러가지가 있다. 로컬 디스크, NFS, iSCSI, Fiber Channel과 같은 일반적인 외장 디스크 인터페이스는 물론, GlusterFS나 Ceph와 같은 오픈 소스 파일 시스템, AWS EBS, GCP Persistent디스크와 같은 퍼블릭 클라우드에서 제공되는 디스크, VsphereVolume과 같이 프라이빗 클라우드 솔루션에서 제공하는 디스크 볼륨까지 다양한 볼륨을 지원한다.
<br><br>볼륨타입을 구별해보면 크게 임시디스크, 로컬디스크, 네트워크 디스크로 분류할 수 있다.
- 임시 디스크: emptyDir
- 로컬 디스크: hostPath
- 네트워크 디스크: GlusterFS, gitRepo, NFS, iSCSI, gcePersistentDisk, AWS EBS, azureDisk, Fiber Channel, Secret, VshereVolume

### emptyDir
emptyDir은 Pod가 생성될때 생성되고, Pod가 삭제될 때 같이 삭제되는 임시 볼륨이다.
단, Pod 내의 컨테이너 크래쉬되어 삭제되거나 재시작되더라도 emptyDir의 생명주기는 컨테이너 단위가 아닌 Pod단위이기 때문에 emptyDir은 삭제되지 않고 계속해서 사용가능하다.
<br>생성 당시엔 디스크에 아무 내용이 없기 때문에 emptyDir이라고 한다.
<br>노드에서 할당해주는 디스크에 물리적으로 저장되는데(환경에 따라 노드의 로컬디스크가 될수도, 네트워크 디스크가 될 수도 있다), emptyDir.medium필드에 "Memory"라고 지정해주면 emptyDir의 내용은 물리 디스크 대신 메모리에 저장이 된다. <br>
다음은 하나의 Pod에 nginx와 redis 컨테이너를 기동 시키고, emptyDir볼륨을 생성하여 공유하는 설정이다.
```
apiVersion: v1
kind: Pod
metadata:
  name: shared-volumes
spec:
  containers:
  - name: redis
    image: redis
    volumeMounts:
    - name: shared-storage
      mountPath: /data/shared
  - name: nginx
    image: nginx
    volumeMounts:
    - name: shared-storage
      mountPath: /data/shared
  volumes:
  - name: shared-storage
    emptyDir: {}
```
shared-storage라는 이름으로 emptyDir 기반의 볼륨을 만든 후, nginx와 redis컨테이너의 /data/shared 디렉토리에 마운트 하였다.
<br><br>
Pod를 기동 시킨 후, redis 컨테이너의 /data/shared 디렉토리에 들어가 보면 당연히 아무 파일도 없는 것을 확인할 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/99E63E3E5B1D3F102B)
<br>
이 상태에서 아래와 같이 file.txt파일을 생성하였다.
![](https://t1.daumcdn.net/cfile/tistory/99A048415B1D3F102E)
<br>
다음 nginx컨테이너로 들어가서 /data/shared 디렉토리를 살펴보면 file.txt파일이 있는것을 확인할 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/99F382475B1D3F1033)
<br>
파일은 redis 컨테이너에 생성했지만 같은 pod내의 컨테이너이기 때문에 nginx컨테이너에서도 접근할 수 있음을 알 수 있다.

### hostPath
hostPath라는 볼륨 타입은 노드의 로컬 디스크 경로를 Pod에 마운트하여 사용한다. 즉, 같은 hostPath에 있는 볼륨은 여러 Pod 사이에서 공유될 수 있다. 또한, Pod가 삭제되더라도 hostPath에 있는 파일들은 삭제되지 않고 다른 Pod가 같은 hostPath를 마운트하게 되면 남아있는 파일을 액세스할 수 있다.
<br><br> 주의할 점은 노드의 hostPath를 사용하는 것이기 때문에, Pod가 재시작하여 다른 노드에서 기동될 경우, 이전 hostPath로는 액세스가 불가능해진다.
<br><br>hostPath는 노드의 파일시스템을 접근하는데 유용한데, 예를 들어 노드의 로그 파일을 읽어 수집하는 로그 에이전트를 Pod로 배포하였을 경우, 이 Pod는 노드의 파일 시스템에 접근해야한다. 이경우 hostPath는 유용하게 사용될 수 있다.
<br><br>아래는 노드의 /tmp 디렉토리를 hostPath를 이용하여 /data/shared 디렉토리에 마운트하여 사용하는 예제이다
```
apiVersion: v1
kind: Pod
metadata:
  name: hostpath
spec:
  containers:
  - name: redis
   image: redis
   volumeMounts:
    - name: terrypath
      mountPath: /data/shared
  volumes:
  - name: terrypath
    hostPath:
      path: /tmp
      type: Directory
```
이 Pod를 배포해서 Pod id를 얻어 보았다.
![](https://t1.daumcdn.net/cfile/tistory/99D4234E5B1D3F1009)
Pod id를 통해 VM을 아래와 같이 확인했다.
![](https://t1.daumcdn.net/cfile/tistory/99258E495B1D3F0F27)
VM에 SSH로 접속해서 /tmp/에 hello.txt파일을 생성했다.
![](https://t1.daumcdn.net/cfile/tistory/99C18F505B1D3F1033)
다음, Pod의 컨테이너에 마운트된 /data/shared디렉토리를 확인해보면 아래와 같이 노드의 /tmp 디렉토리 내용이 그대로 보이는 것을 확인할 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/99F825375B1D3F0F06)

### gitRepo
볼륨 타입중 gitRepo라는 유용한 볼륨 타입이 있어 소개하자면, 생성시 지정된 git 레포지토리의 특정 리비전의 내용은 clone을 이용해 내려 받은 후 디스크 볼륨을 생성하는 방식으로 작동한다. 물리적으론 emptyDir이 생성되고 git 레포지토리의 내용을 clone으로 다운 받는다.
![](https://t1.daumcdn.net/cfile/tistory/99456E335B1D3F0F15)
HTML과 같은 정적 파일이나 Ruby on rails, PHP, node.js와 같은 스크립트 언어 기반의 코드들은 gitRepo볼륨을 이용하여 손쉽게 배포할 수 있다.
```
apiVersion: v1
kind: Pod
metadata:
  name: gitrepo-volume-pod
spec:
  containers:
  - image: nginx:alpine
    name: web-server
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
      readOnly: true
    ports:
    - containerPort: 80
      protocol: TCP
  volumes:
  - name: html
    gitRepo:
      repository: https://github.com/luksa/kubia-website-example.git
      revision: master
      directory: .
```
이 설정은 https://gitjub.com/luksa/kubia-website-example.git의 마스터 리비전을 클론으로 다운받아 /usr/share/nginx/html에 마운트 시키는 설정이다.

## PersistentVolume and PersistentVolumeClaim
일반적으로 디스크 볼륨을 설정하려면 물리적디스크를 생성해야 하고, 이런 물리적 디스크에 대한 설정을 자세하게 이해할 필요가 있다. 쿠버네티스 인프라에 대한 복잡성을 추상화를 통해 간단하게 하고, 개발자들이 손쉽게 필요한 인프라를 설정할 수 있도록 하는 개념을 가지고있다. <br>그래서 <u>인프라에 종속적인 부분은 시스템 관리자가 설정하도록 하고</u> 개발자는 이에 대한 이해 없이 간단히 사용할 수 있도록 디스크 볼륨 부분에 PersistentVolumeClaim(이하 PVC)와 PersistentVolume(이하 PV)라는 개념을 도입하였다.
<br><br>시스템 관리자가 실제 물리 디스크를 생성한 후, 이 디스크를 PersistentVolume 이라는 이름으로 쿠버네티스에 등록한다. 개발자는 Pod를 생성할때, 볼륨을 정의하고, 이 볼륨 정의 부분에 물리적 디스크에 대한 특성을 정의하는 것이 아닌 PVC를 지정하여 관리자가 생성한 PV와 연결한다.
![](https://t1.daumcdn.net/cfile/tistory/9997504A5B1D3F0F05)
시스템 관리자가 생성한 물리디스크를 쿠버네티스 클러스터에 표현한것이 PV이고 Pod의 볼륨과 이 PV를 연결하는 관계가 PVC가 된다. 이때 주의할 점은, 볼륨은 생성된 후에 직접 삭제하지 않으면 삭제되지 않는다. PV의 생명주기는 쿠버네티스 클러스터에 의해서 관리되는 Pod의 생성 또는 삭제에 상관없이 별도로 관리된다. 즉, Pod와 상관없이 직접 생성하고 삭제해야 한다는 뜻!
### PersistentVolume
PV를 물리 디스크로 쿠버네티스에 정의한 예제로, NFS 파일시스템 5G를 pv0003이라는 이름으로 정의했다.
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv0003
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Recycle
  storageClassName: slow
  mountOptions:
    - hard
    - nfsvers=4.1
  nfs:
    path: /tmp
    server: 172.17.0.2
```
PV를 설정하는데 여러 옵션이 있다. 간략히 살펴본다면 다음과 같다
- capacity : 볼륨의 용량을 결정한다. 현재는 storage항목을 통해서만 지정하는데 향휴에는 필요한 IOPS나 Throughput등을 지원할 예정이다.
- volumeMode : volumemode는 Filesystem또는 raw를 설정할 수 있다. 볼륨이 일반파일시스템인지, raw볼륨인지를 정의한다.
- persistentVolumeReclaimPolicy : PV가 연결된 PVC가 삭제된 후 다시 다른 PVC에 의해 재사용이 가능한데, 재사용시 디스크의 내용을 지울지 유지할지에 대한 정책을 설정할수있다. Retain(삭제하지 않고 PV의 내용 유지), Recycle(재사용 가능하되 데이터 내용을 자동으로 삭제한 후 사용된다), Delete(볼륨의 사용이 끝나면 해당 볼륨은 삭제된다). ReclaimPolicy는 모든 디스크에 적용 가능한게 아니라 디스크의 특성에 따라 적용이 가능한 Policy가 있고 적용이 불가능한 Policy가 있다.
- accessModes : Pod에서 PV에 접근할 수 있는 정책을 설정한다. ReadWriteOnce(해당 PV는 하나의 Pod에만 마운트되고 하나의 Pod에만 읽고 쓰기가 가능하다), ReadOnlyMany(여러개의 Pod에 마운트가능하며 여러개의 Pod에서 동시에 읽기가 가능하다. 쓰기는 불가능), ReadWriteMany(여러개의 Pod에 마운트 가능하고 동시에 여러개의 Pod에서 읽고 쓰기가 가능하다) 등, 여러 모드가 있지만 디스크의 특성에 따라 선택적으로 지원된다.

#### PV의 라이프사이클
PV는 생성되면 Available상태가 된다. 이 상태에서 PVC에 바인딩이 되면 Bound상태로 바뀌고 사용되며 바인딩된 PVC가 삭제되면 PV가 삭제되는게 아니라 Released상태가 된다. 
#### PV 생성
PV생성은 yaml파일등을 이용하여 수동으로 생성할 수도 있지만 설정에 따라 필요시마다 자동으로 생성할 수 있게 할 수 있다. 이를 DynamicProvisioning이라고 하는데, 이에대해선 PVC를 설명하면서 같이 설명한다.
#### PersistentVolumeClaim
PVC는 Pod의 볼륨과 PVC를 연결하는 관계 선언이다.
아래 예제는 PVC의 예제이다.
```
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: myclaim
spec:
  accessModes:
   - ReadWriteOnce
  volumeMode: Filesystem
  resources:
    requests:
      storage: 8Gi
  storageClassName: slow
  selector:
    matchLabels:
      release: "stable"
    matchExpressions:
      - {key: environment, operator: Inm values: [dev]}
```
- accessMode, VolumeMode는 PV와 동일
- resources는 PV와 같이 필요한 볼륨의 사이즈 정의함
- selector를 통해 볼륨을 선택할 수 있다. label selector방식으로 이미 생성되어있는 PV중에 label이 매칭되는 볼륨을 찾아서 연결하게 된다.

#### PV/PVC예제
> 예제를 통해 PV를 생성하고 PV를 PVC에 연결한 후 PVC를 Pod에 할당하여 사용하는 방법을 살펴보자. 구글 클라우드 환경을 사용했다.

1. 물리 디스크 생성<br>
먼저 구글 클라우드 콘솔에서 Compute Engine부분에서 아래와 같이 Disks 부분에서 물리 디스크를 생성한다.
![](https://t1.daumcdn.net/cfile/tistory/996F70475B1D3F0F10)
디스크를 pv-demo-disk라는 이름으로 생성하였다. 이때 주의할 점은 디스크의 region과 zone이 쿠버네티스 클러스터가 배포된 region과 zone에 일치해야한다.
<br><br>
2. 생성된 디스크로 PV선언
<br>생성된 디스크를 이용하여 PV를 생성한다. 아래는 PV를 생성하기 위한 yaml파일이다.
'existing-pd.yaml'
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  storageClassName:
  capacity:
    storage: 20Gi
  accessModes:
    - ReadWriteOnce
  gcePersistentDisk:
    pdName: pv-demo-disk
    fsType: ext4
```
PV의 이름은 pv-demo이고, gcePersistentDisk에서 앞서 생성한 pv-demo-disk를 사용하도록 정의했다. 파일을 실행하면 아래와 같이 pv-demo로 PV가 생성된것을 확인할 수 있다.
![](https://t1.daumcdn.net/cfile/tistory/9943034C5B1D3F0F10)
<br>
3. 이제 PVC를 생성한다.
<br>아래는 앞에서 생성한 pv-demo PV를 사용하는 PVC를 생성하는 yaml파일이다. 하나의 Pod에서만 액세스 가능하도록 accessModes를 ReadWriteOnce로 설정했다.
`existing-pvc.yaml`
```
api

  