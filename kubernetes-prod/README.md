# Домашнее задание: ручная установка кластера Kubernetes с помощью kubeadm и его обновление

Актуальная версия Kubernetes на момент выполнения — **1.38.0**, поэтому кластер разворачиваем на **1.37.4**
(на один minor ниже) и затем обновляем до **1.38.0**.

## 1. Создание ВМ в YC

Создаём 4 ВМ (1 master + 3 worker), 2 vCPU / 8 GB RAM, Ubuntu 24.04. ВМ должна иметь доступ в интернет (NAT).

```bash
# Задаём переменные
YC_SUBNET_ID=<id-подсети>          # yc vpc subnet list
YC_ZONE=ru-central1-a
K8S_INSTALL_VERSION=1.37.4          # версия на одну ниже актуальной
K8S_TARGET_VERSION=1.38.0            # последняя актуальная версия

# Master
yc compute instance create \
  --name master --hostname master \
  --zone ${YC_ZONE} \
  --platform standard-v3 --cores 2 --memory 8G \
  --create-boot-disk-image-family ubuntu-2404-lts --boot-disk-size 30G \
  --network-interface subnet-id=${YC_SUBNET_ID},nat-ip-version=ipv4 \
  --ssh-key ~/.ssh/id_ed25519.pub

# Workers
for i in 1 2 3; do
  yc compute instance create \
    --name worker-${i} --hostname worker-${i} \
    --zone ${YC_ZONE} \
    --platform standard-v3 --cores 2 --memory 8G \
    --create-boot-disk-image-family ubuntu-2404-lts --boot-disk-size 30G \
    --network-interface subnet-id=${YC_SUBNET_ID},nat-ip-version=ipv4 \
    --ssh-key ~/.ssh/id_ed25519.pub
done
```

## 2. Подготовка узлов (выполнить на **всех** ВМ)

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

## 3. Установка containerd, kubeadm, kubelet, kubectl (на **всех** ВМ)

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
sudo kubeadm join <IP-master>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

## 7. Проверка

```bash
kubectl get nodes -o wide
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

## 9. Обновление worker-нод (последовательно, по одной)

```bash
# На master — выводим ноду из планирования
kubectl drain worker-<N> --ignore-daemonsets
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
kubectl uncordon worker-<N>
```

## 10. Проверка после обновления

```bash
kubectl get nodes -o wide
```
</content>
