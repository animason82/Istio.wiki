참고사이트: https://github.com/chanshik/kubernetes-201811-meetup

본 설치는 Max OS 혹은 Linux 에서의 설치를 가정함

# Vagrant Box Image 다운
## vagrant 를 이용하여 VM 을 생성할 때 사용할 Box 다운
## Ubuntu 16.04 혹은 18.04 이미지를 사용 
``$ vagrant box add ubuntu/bionic64``

# VM 네트워크 구성
## 네트워크 구성도
Node | IP | Role
-----|----|-----
k8s-1| 10.254.1.2 | Master
k8s-2| 10.254.1.3 | Worker
k8s-3| 10.254.1.4 | Worker

# Vagrant 로 VM 실행
 

