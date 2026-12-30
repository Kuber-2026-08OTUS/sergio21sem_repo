# Домашнее задание: ручная установка кластера Kubernetes с помощью kubeadm и его обновление

Актуальная версия Kubernetes на момент выполнения — **1.38.0**, поэтому кластер разворачиваем на **1.37.4**
(на один minor ниже) и затем обновляем до **1.38.0**.

## 1. Создание ВМ в Selectel

Создаём 4 ВМ (1 master + 3 worker), 2 vCPU / 8 GB RAM, Ubuntu 26.04. ВМ должна иметь доступ в интернет (NAT).

```
➜  ~ source ~/Downloads/rc.sh
Please enter your OpenStack Password: 
➜  ~ openstack server list   
+--------------------------------------+-------------+--------+------------------------------------------+-------------------------+------------+
| ID                                   | Name        | Status | Networks                                 | Image                   | Flavor     |
+--------------------------------------+-------------+--------+------------------------------------------+-------------------------+------------+
| fea309b0-7171-4256-a8bd-c3b6cf36d1c0 | k8s-worker3 | ACTIVE | Cara-network=192.168.0.5, 213.148.1.112  | Ubuntu 26.04 LTS 64-bit | SL1.2-8192 |
| 950068b1-e6af-480d-85bd-dd003f54f723 | k8s-master1 | ACTIVE | Cara-network=192.168.0.4                 | Ubuntu 26.04 LTS 64-bit | SL1.2-8192 |
| 13f9b894-cb9d-438e-881c-58aa3dcb5095 | k8s-worker2 | ACTIVE | Cara-network=192.168.0.2, 213.148.11.226 | Ubuntu 26.04 LTS 64-bit | SL1.2-8192 |
| 748586d5-fa4e-4350-be30-9195c7d9aeaa | k8s-worker1 | ACTIVE | Cara-network=192.168.0.3, 213.148.3.131  | Ubuntu 26.04 LTS 64-bit | SL1.2-8192 |
+--------------------------------------+-------------+--------+------------------------------------------+-------------------------+------------+
```

## 2. Подготовка узлов (выполняется на всех ВМ)

```bash
# На каждом узле задаём версии
K8S_INSTALL_VERSION=1.37.4
K8S_TARGET_VERSION=1.38.0

# Отключаем swap
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

# Включаем загрузку модулей ядра
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# Включаем маршрутизацию и проверку трафика в bridged-сетях
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

## 3. Установка containerd, kubeadm, kubelet, kubectl (на всех ВМ)

```bash
# containerd
sudo apt-get update && sudo apt-get install -y containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd && sudo systemctl enable containerd

# Репозиторий pkgs.k8s.io
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /" | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update

# Пакеты фиксированной версии (суффикс смотрим в apt-cache madison kubeadm)
sudo apt-get install -y kubelet=${K8S_INSTALL_VERSION}-1.1 kubeadm=${K8S_INSTALL_VERSION}-1.1 kubectl=${K8S_INSTALL_VERSION}-1.1
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

## 4. Инициализация master-ноды

```bash
sudo kubeadm init \
  --kubernetes-version v${K8S_INSTALL_VERSION} \
  --pod-network-cidr=10.244.0.0/16

# Настройка kubectl
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Команда join для воркеров (сохранить вывод)
kubeadm token create --print-join-command
```

## 5. Установка Flannel

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

## 6. Подключение worker-нод

```bash
# Выполнить на каждой worker-ноде (команда из шага 4)
sudo kubeadm join 192.168.0.4:6443 --token rw62dh.uugqk48hsdm58bke --discovery-token-ca-cert-hash sha256:f375d3ee0a5348981839c50690d07ab5f87b81643eb5a1679b9cace3a59581c7
```

## 7. Проверка

```bash
root@k8s-master1:~# kubectl get nodes -o wide
NAME          STATUS     ROLES           AGE     VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION             CONTAINER-RUNTIME
k8s-master1   NotReady   control-plane   6m42s   v1.37.4   192.168.0.4   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker1   NotReady   <none>          74s     v1.37.4   192.168.0.3   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker2   NotReady   <none>          28s     v1.37.4   192.168.0.2   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker3   NotReady   <none>          16s     v1.37.4   192.168.0.5   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
```

## 8. Обновление master-ноды до 1.38.0

```bash
# Подключаем репозиторий новой версии (на всех узлах)
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.38/deb/ /" | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update

# На master
sudo apt-mark unhold kubeadm kubelet kubectl
sudo apt-get install -y kubeadm=${K8S_TARGET_VERSION}-1.1
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v${K8S_TARGET_VERSION}

# Обновляем kubelet и kubectl на master
kubectl drain master --ignore-daemonsets
sudo apt-get install -y kubelet=${K8S_TARGET_VERSION}-1.1 kubectl=${K8S_TARGET_VERSION}-1.1
sudo systemctl restart kubelet
kubectl uncordon master
sudo apt-mark hold kubelet kubeadm kubectl
```
# Результат
```
root@k8s-master1:~# kubectl get nodes -o wide
NAME          STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION             CONTAINER-RUNTIME
k8s-master1   Ready    control-plane   21m   v1.38.0   192.168.0.4   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker1   Ready    <none>          15m   v1.37.4   192.168.0.3   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker2   Ready    <none>          14m   v1.37.4   192.168.0.2   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker3   Ready    <none>          14m   v1.37.4   192.168.0.5   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
```

## 9. Обновление worker-нод (последовательно, по одной)

```bash
# На master — выводим ноду из планирования
root@k8s-master1:~# kubectl drain k8s-worker1 --ignore-daemonsets
node/k8s-worker1 cordoned
Warning: ignoring DaemonSet-managed Pods: kube-flannel/kube-flannel-ds-b85gb, kube-system/kube-proxy-pqzmt
evicting pod kube-system/coredns-5bd47d7fd4-2xd5r
pod/coredns-5bd47d7fd4-2xd5r evicted
node/k8s-worker1 drained
root@k8s-master1:~# kubectl get nodes -o wide
NAME          STATUS                     ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION             CONTAINER-RUNTIME
k8s-master1   Ready                      control-plane   22m   v1.38.0   192.168.0.4   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker1   Ready,SchedulingDisabled   <none>          17m   v1.37.4   192.168.0.3   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker2   Ready                      <none>          16m   v1.37.4   192.168.0.2   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker3   Ready                      <none>          16m   v1.37.4   192.168.0.5   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
```

```bash
# На обновляемой worker-ноде (репозиторий v1.38 подключить как в шаге 8)
sudo apt-mark unhold kubeadm kubelet kubectl
sudo apt-get install -y kubeadm=${K8S_TARGET_VERSION}-1.1
sudo kubeadm upgrade node
sudo apt-get install -y kubelet=${K8S_TARGET_VERSION}-1.1 kubectl=${K8S_TARGET_VERSION}-1.1
sudo systemctl restart kubelet
sudo apt-mark hold kubelet kubeadm kubectl
```

```bash
# На master — возвращаем ноду в планирование
root@k8s-master1:~# kubectl uncordon k8s-worker1
node/k8s-worker1 uncordoned
root@k8s-master1:~# kubectl get nodes -o wide
NAME          STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION             CONTAINER-RUNTIME
k8s-master1   Ready    control-plane   24m   v1.38.0   192.168.0.4   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker1   Ready    <none>          18m   v1.38.0   192.168.0.3   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker2   Ready    <none>          18m   v1.37.4   192.168.0.2   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker3   Ready    <none>          17m   v1.37.4   192.168.0.5   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
```

## 10. Проверка после обновления

```bash
root@k8s-master1:~# kubectl get nodes -o wide
NAME          STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION             CONTAINER-RUNTIME
k8s-master1   Ready    control-plane   26m   v1.38.0   192.168.0.4   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker1   Ready    <none>          21m   v1.38.0   192.168.0.3   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker2   Ready    <none>          20m   v1.38.0   192.168.0.2   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
k8s-worker3   Ready    <none>          20m   v1.38.0   192.168.0.5   <none>        Ubuntu 26.04.1 LTS   7.0.0-56-generic (amd64)   containerd://2.2.2
```
