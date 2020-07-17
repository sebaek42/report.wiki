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

  