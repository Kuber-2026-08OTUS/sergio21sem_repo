СОДЕРЖИМОЕ КАТАЛОГА
-------------------
1. loki-values.yaml      - Loki (grafana-community/loki, Monolithic, S3 бакет YC)
2. promtail-values.yaml  - Promtail (grafana/promtail, DaemonSet на все ноды)
3. grafana-values.yaml   - Grafana (grafana-community/grafana, datasource Loki)

Все компоненты ставятся в namespace observability.
Перед установкой заменить: <BUCKET_NAME>, <ACCESS_KEY_ID>, <SECRET_ACCESS_KEY>
в loki-values.yaml и <ADMIN_PASSWORD> в grafana-values.yaml.

ИНФРАСТРУКТУРА (Yandex Cloud)
1. Managed k8s, 2 пула нод: worker и infra
2. Taint и label на infra-ноду:
kubectl taint node <infra-node> node-role=infra:NoSchedule
kubectl label node <infra-node> node-role=infra
3. S3-бакет Object Storage + статический ключ доступа ServiceAccount
(https://yandex.cloud/ru/docs/iam/operations/sa/create-access-key)

УСТАНОВКА
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install loki grafana-community/loki -n observability --create-namespace -f loki-values.yaml
helm install promtail grafana/promtail -n observability -f promtail-values.yaml
helm install grafana grafana-community/grafana -n observability -f grafana-values.yaml

ПРОВЕРКА
1. kubectl get pods -n observability (loki и grafana - на infra-нодах,
   promtail - на всех нодах)
2. UI: kubectl port-forward -n observability svc/grafana 3000:80
   (http://localhost:3000, admin/<ADMIN_PASSWORD>)
3. Explore -> datasource Loki -> запрос {namespace="observability"}

