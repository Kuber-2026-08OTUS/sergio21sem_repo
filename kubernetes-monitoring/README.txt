СОДЕРЖИМОЕ КАТАЛОГА
-------------------
1. nginx/Dockerfile         - Кастомный образ nginx:1.27-alpine
2. nginx/stub-status.conf   - Сервер метрик на :8080 (location /stub_status,
                              доступ только с localhost)
3. namespace.yaml           - Namespace nginx-monitoring
4. deployment.yaml          - Deployment: nginx + nginx-prometheus-exporter
                              (sidecar, scrape http://localhost:8080/stub_status,
                              метрики на :9113/metrics)
5. service.yaml             - Service (http:80, metrics:9113)
6. servicemonitor.yaml      - ServiceMonitor (порт metrics, interval 15s)

ПЕРЕД ПРИМЕНЕНИЕМ
Заменить USERNAME/nginx-metrics:1.0 в deployment.yaml на имя своего образа.

Сборка и загрузка образа:
docker build -t USERNAME/nginx-metrics:1.0 kubernetes-monitoring/nginx
docker push USERNAME/nginx-metrics:1.0

Установка Prometheus Operator (kube-prometheus-stack):
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

Флаг serviceMonitorSelectorNilUsesHelmValues=false разрешает Prometheus
подхватывать ServiceMonitor'ы без метки helm-релиза (иначе объект из
namespace nginx-monitoring будет проигнорирован).

Применять строго в указанном порядке:
Шаг 1. Создать namespace nginx-monitoring:
kubectl apply -f kubernetes-monitoring/namespace.yaml

Шаг 2. Запустить кастомный nginx с exporter'ом:
kubectl apply -f kubernetes-monitoring/deployment.yaml

Шаг 3. Создать Service: kubectl apply -f kubernetes-monitoring/service.yaml

Шаг 4. Создать ServiceMonitor: kubectl apply -f kubernetes-monitoring/servicemonitor.yaml

ПОРЯДОК ПРОВЕРКИ
1. Поды поднялись: kubectl get pods -n nginx-monitoring
2. Метрики exporter'а: kubectl exec -n nginx-monitoring deploy/nginx-metrics \
   -c nginx-prometheus-exporter -- wget -qO- http://localhost:9113/metrics | grep nginx_
3. ServiceMonitor создан: kubectl get servicemonitor -n nginx-monitoring
4. Цель в Prometheus: kubectl port-forward -n monitoring \
   svc/monitoring-kube-prometheus-prometheus 9090:9090
   (http://localhost:9090/targets — цель serviceMonitor/nginx-monitoring/nginx-metrics/0 в состоянии UP)
5. Запросы в Prometheus: rate(nginx_http_requests_total[5m]), nginx_connections_active
