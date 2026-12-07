СОДЕРЖИМОЕ КАТАЛОГА
-------------------
1. crd.yml                  - CustomResourceDefinition mysqls.otus.homework
                              (kind: MySQL, версия v1, объект уровня namespace)
2. rbac.yml                 - Namespace otus-crd, ServiceAccount + ClusterRole
                              + ClusterRoleBinding
                              (полные права на доступ к API-серверу)
3. operator-deployment.yml  - Deployment оператора
                              (образ roflmaoinmysoul/mysql-operator:1.0.0,
                               работает под ServiceAccount mysql-operator)
4. mysql-object.yml         - Кастомный ресурс kind: MySQL
                              (валидный пример для применения)

Все namespaced-объекты (ServiceAccount, Deployment оператора, ресурс MySQL
и создаваемые им ресурсы) находятся в namespace otus-crd.

Применять строго в указанном порядке:
Шаг 1. Создать CRD (появится новый тип объекта MySQL):
kubectl apply -f kubernetes-operators/crd.yml

Шаг 2. Создать namespace otus-crd, ServiceAccount, ClusterRole и ClusterRoleBinding:
kubectl apply -f kubernetes-operators/rbac.yml

Шаг 3. Запустить оператора: kubectl apply -f kubernetes-operators/operator-deployment.yml

Шаг 4. Создать кастомный ресурс MySQL: kubectl apply -f kubernetes-operators/mysql-object.yml

ПОРЯДОК ПРОВЕРКИ
1. CRD создался: kubectl get crd mysqls.otus.homework
2. Оператор работает: kubectl get pods -n otus-crd -l app=mysql-operator
3. Виден новый тип ресурса: kubectl api-resources | grep mysqls
4. Кастомный ресурс создан: kubectl get mysql -n otus-crd
