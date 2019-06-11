참고사이트: https://github.com/chanshik/kubernetes-201811-meetup

본 설치는 Max OS 혹은 Linux 에서의 설치를 가정함

# Vagrant Box Image 다운
* Vagrant 를 이용하여 VM 을 생성할 때 사용할 Box 다운(Ubuntu 16.04 혹은 18.04 이미지를 사용)  
  ```$ vagrant box add ubuntu/bionic64```

# VM 네트워크 구성
* 네트워크 구성도  

Node | IP | Role
-----|----|-----
k8s-1| 10.254.1.2 | Master
k8s-2| 10.254.1.3 | Worker
k8s-3| 10.254.1.4 | Worker

# Vagrant 로 VM 실행
* 다음과 같이 Vagrantfile 을 작성
```
# -*- mode: ruby -*-
# vi: set ft=ruby :
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"
  config.vm.box_check_update = false
  node_subnet = "10.254.1"
 
  (1..3).each do |i|
    config.vm.define "k8s-#{i}" do |node|
      node.vm.hostname = "k8s-#{i}"
      node.vm.network "private_network", ip: "#{node_subnet}.#{i + 1}"
      node.vm.provider "virtualbox" do |vb|
        vb.name = "k8s-#{i}"
        vb.gui = false
        vb.cpus = 2
        vb.memory = "4096"
      end
 
      node.vm.provision "bootstrap", type: "shell", inline: <<-SHELL
        sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
        sudo bash -c 'cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF'
        sudo apt update
        sudo apt install -y docker.io kubelet kubeadm kubectl
        sudo systemctl enable docker.service
        sudo usermod -aG docker vagrant
 
        sudo sed -i '/k8s/d' /etc/hosts
        sudo echo "#{node_subnet}.#{i + 1} k8s-#{i}" | sudo tee -a /etc/hosts
      SHELL
     end
  end
end

``` 

* Vagrant 실행

```$ vagrant up ```

# Kubernetes Cluster 설정
* Kubernetes 에서 사용할 CNI 선택 (Calico CNI 사용: CIDR - 192.168.0.0/16)
## Master Node 초기화
* Master Node(k8s-1)로 ssh 접근

```
$ vagrant ssh k8s-1
```
* 이후 VM 내에서 수행
```
vagrant~$ sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address=10.254.1.2
..
//해당 토큰을 메모장 등에 저장(매번 달라짐): worker node 의 cluster join 시 필요
  kubeadm join 10.254.1.2:6443 --token cmxit0.uisckv14h06e9kbn --discovery-token-ca-cert-hash sha256:fba804358d3584913dec9a64c457a5c5f7a8787982d0d94e2bbf47be4d502aae
//
..
vagrant~$ mkdir -p $HOME/.kube
vagrant~$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
vagrant~$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
## Worker Node 초기화
* Worker Node 에서 Cluster join 수행(k8s-2, k8s-3)

```
vagrant~$ sudo kubeadm join 10.254.1.2:6443 --token cmxit0.uisckv14h06e9kbn --discovery-token-ca-cert-hash sha256:fba804358d3584913dec9a64c457a5c5f7a8787982d0d94e2bbf47be4d502aae
```

## Master Node 에서 Cluster Join 확인
* 생성한 Kubernetes 에 접근하려면 /etc/kubernetes/admin.conf 파일이 필요
* 홈 디렉토리에 복사하고 소유자를 변경한 이후에 **KUBECONFIG** 환경변수에 위치를 지정

```
vagrant~$ sudo cp /etc/kubernetes/admin.conf ./k8s-admin.conf
vagrant~$ sudo chown vagrant:vagrant k8s-admin.conf
vagrant~$ export KUBECONFIG=/home/vagrant/k8s-admin.conf
vagrant~$ echo "export KUBECONFIG=/home/vagrant/k8s-admin.conf" >> .bashrc
```

* node 상태 확인
```
vagrant~$ kubectl get nodes
 
NAME    STATUS     ROLES    AGE     VERSION
k8s-1   NotReady   master   8m48s   v1.12.2
k8s-2   NotReady   <none>   2m31s   v1.12.2
k8s-3   NotReady   <none>   2m28s   v1.12.2
```

## Calico CNI 설치
* **Master Node** 에서 실행
```
vagrant~$ kubectl apply -f https://docs.projectcalico.org/v3.3/getting-started/kubernetes/installation/hosted/rbac-kdd.yaml
vagrant~$ kubectl apply -f https://docs.projectcalico.org/v3.3/getting-started/kubernetes/installation/hosted/kubernetes-datastore/calico-networking/1.7/calico.yaml
```

# Helm 설치
* Helm 은 kubernetes 의 패키지 관리툴임
## Master Node 에서 Helm 설치
```
vagrant~$ curl https://raw.githubusercontent.com/helm/helm/master/scripts/get | bash
```

## Helm 에서 사용할 service account를 생성
* helm 디렉토리 생성
```
vagrant~$ mkdir helm
```
* 다음과 같이 helm 디렉토리 내에 rbac-config.yaml 파일을 작성
```
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tiller
  namespace: kube-system
 
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: tiller
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: tiller
    namespace: kube-system
```
* Kubernetes 에 적용 후 Helm 초기화

```
vagrant~$ kubectl apply -f helm/rbac-config.yaml
 
serviceaccount/tiller created
clusterrolebinding.rbac.authorization.k8s.io/tiller created
 
vagrant~$ helm init --service-account tiller
vagrant~$ helm repo update
```