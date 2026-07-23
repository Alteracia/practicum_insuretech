```shell
minikube start
```
```shell
minikube addons enable metrics-server
```
```shell
kubectl apply -f deployment.yaml
```
```shell
kubectl apply -f service.yaml
```
```shell
kubectl apply -f hpa.yaml
```
```shell
minikube dashboard
```
```shell
kubectl port-forward svc/scaletest-app 8080:80
```
```shell
locust -f locustfile.py
```
