참고: https://istio.io/docs/setup/kubernetes/download/

**Master Node(k8s-1) 에서 실행**

1. Istio 다운로드
```
vagrant~$ curl -L https://git.io/getLatestIstio | ISTIO_VERSION=1.1.7 sh -
vagrant~$ cd istio-1.1.7
vagrant~$ export PATH=$PWD/bin:$PATH
```  
2. Repository 추가
```
vagrant~$ helm repo add istio.io https://storage.googleapis.com/istio-release/releases/1.1.7/charts/
```
3. Helm Service Account 생성
```
vagrant~$ kubectl apply -f install/kubernetes/helm/helm-service-account.yaml
```
4. Tiller 초기화
```
vagrant~$ helm init --service-account tiller
```
5. istio-init 설치 
```
vagrant~$ helm install install/kubernetes/helm/istio-init --name istio-init --namespace istio-system
```

6. Istio CRD 확인(값이 53 출력되는 지 확인)
```
vagrant~$ kubectl get crds | grep 'istio.io\|certmanager.k8s.io' | wc -l
53
```

7. Configuration profile 선택 후 istio chart 설치 
* bookinfo application 설치를 위해 **demo** 선택
```
vagrant~$ helm install install/kubernetes/helm/istio --name istio --namespace istio-system --values install/kubernetes/helm/istio/values-istio-demo.yaml
```
8. 설치 확인
* 선택한 profile 에 의해 배포된  k8s 서비스 들을 확인
```
vagrant~$ kubectl get svc -n istio-system
```
* k8s pod 들의 상태 확인(running 상태 인지 확인)
```
vagrant~$ kubectl get pods -n istio-system
```