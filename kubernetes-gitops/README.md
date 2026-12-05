# ДЗ: GitOps — ArgoCD
## 1. Установка ArgoCD через Helm

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm upgrade --install argocd argo/argo-cd \
  --version 10.20.4 \
  --namespace argocd --create-namespace \
  -f values.yaml
```

- `global.nodeSelector` — только ноды с label `node-role.kubernetes.io/infra`
- `global.tolerations` — toleration для обхода taint `node-role.kubernetes.io/infra:NoSchedule`

## 2. Project Otus

Манифест: [project.yaml](project.yaml)

- Source-репозиторий: `https://github.com/Kuber-2026-08OTUS/sergio21sem_repo.git`
- Destination: in-cluster (`https://kubernetes.default.svc`)
- Имя проекта в Kubernetes — `otus`

## 3. Приложение kubernetes-networks

Манифест: [app-networks.yaml](app-networks.yaml)

- Source: репозиторий ДЗ, путь `kubernetes-networks`
- Namespace: `homework` (создаётся через `CreateNamespace=true` и манифестом `namespace.yaml`)
- Проект: `otus`
- Sync policy: **manual** (синхронизация только вручную через UI/`argocd app sync`)
- В `deployment.yaml` добавлены `nodeSelector` на infra-ноды и toleration для обхода taint
- Служебный файл `cd.kubeconfig` (kind: Config с токеном) исключён из синка

## 4. Приложение helm-hw (kubernetes-templating)

Манифест: [app-helm-hw.yaml](app-helm-hw.yaml)

- Source: путь `kubernetes-templating/helm-hw` — самостоятельно разработанный чарт
- Namespace: `homework-helm` (отличный от первого приложения; в чарте namespace
  управляется value `namespace`, он переопределён в Application)
- Проект: `otus`
- Sync policy: **Auto** (`automated: {prune: true, selfHeal: true}`)
- `replicaCount: 2` — количество реплик переопределяется в конфигурации Application
  (в values.yaml чарта значение по умолчанию — 3)
- Зависимость redis вендорена в `charts/redis-20.13.4.tgz`
  (`helm dependency build`), т.к. ArgoCD не скачивает зависимости сам

### Приложение манифестов

```bash
kubectl apply -f kubernetes-gitops/project.yaml
kubectl apply -f kubernetes-gitops/app-networks.yaml
kubectl apply -f kubernetes-gitops/app-helm-hw.yaml
```
