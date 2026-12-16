# ДЗ: Отладка distroless-контейнеров (kubectl debug)

Манифест: [nginx-distroless-pod.yaml](nginx-distroless-pod.yaml)

## 1. Pod с distroless nginx

```bash
kubectl apply -f nginx-distroless-pod.yaml
kubectl get pod nginx-distroless -o wide   # запомнить IP и NODE
```

## 2. Эфемерный контейнер (PID namespace контейнера nginx)

```bash
kubectl debug -it nginx-distroless --image=nicolaka/netshoot \
  --profile=netadmin --target=nginx -c debugger -- bash
```

Проверка (видны процессы nginx):

```bash
ps aux
kubectl get pod nginx-distroless -o jsonpath='{.spec.ephemeralContainers[*].targetContainerName}'   # nginx
```

## 3. ФС отлаживаемого контейнера из эфемерного

```bash
ls -la /proc/1/root/etc/nginx
```

## 4. tcpdump

```bash
tcpdump -nn -i any -e port 80
```

Трафик из второго терминала:

```bash
kubectl run curl-test --rm -i --restart=Never --image=curlimages/curl -- \
  curl -s -o /dev/null http://<POD_IP>:80
```

## 5. Отладочный под на ноде + логи пода

```bash
NODE=$(kubectl get pod nginx-distroless -o jsonpath='{.spec.nodeName}')
POD_UID=$(kubectl get pod nginx-distroless -o jsonpath='{.metadata.uid}')
kubectl debug node/$NODE -it --image=busybox:1.36
```

Внутри пода:

```bash
chroot /host
cat /var/log/pods/default_nginx-distroless_${POD_UID}/nginx/0.log | tail -n 10
```

## Артефакты

- `outputs/ls-etc-nginx.txt` — вывод ls -la /etc/nginx
- `outputs/tcpdump.txt` — вывод tcpdump
- `outputs/pod-logs-on-node.txt` — логи пода с ноды

## Очистка

```bash
kubectl delete pod nginx-distroless
```
