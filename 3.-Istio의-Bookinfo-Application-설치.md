1. Istio 를 설치한 디렉토리 (ex: istio-1.1.7/)로 이동
```
vagrant~$ cd ~
vagrant~$ cd istio-1.1.7
```

2. automatic sidecar injection 사용
```
vagrant~$ kubectl label namespace default istio-injection=enabled
```

3. Application 을 배포
```
vagrant~$ kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml
```