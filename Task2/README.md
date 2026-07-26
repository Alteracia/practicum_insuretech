# Динамическое масштабирование контейнеров
## Разворачиваем кластер Kubernetes
```shell
minikube start
```
```shell
minikube addons enable metrics-server
```
## Применяем манифесты развертывания, сервиса и масштабирования
```shell
kubectl apply -f deployment.yaml
```
```shell
kubectl apply -f service.yaml
```
```shell
kubectl apply -f hpa.yaml
```
## Тестирование
### Мониторинг кластера
```shell
minikube dashboard
```
### Открываем порт приложения наружу
```shell
kubectl port-forward svc/scaletest-app 8080:80
```
### Запускаем нагрузочный тест
```shell
locust -f locustfile.py
```
![Результат](dashboard.png)