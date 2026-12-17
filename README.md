# k8s-pr6 — Service типу ClusterIP у Minikube

Практична робота № 6 «Оркестрація контейнерів за допомогою Kubernetes (Minikube)».
Студентка: Жуковська Ірина, група З-41, номер у журналі 14, **варіант 4** — Deployment і Service типу ClusterIP.

## Файли
- `deployment.yaml` — ConfigMap зі сторінкою і Deployment `web-v4` (nginx, 2 репліки)
- `service.yaml` — Service `web-v4-svc` типу **ClusterIP** (порт 80)
- `output.txt` — вивід команд перевірки

## Запуск
```
minikube start --driver=docker
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get deployments,pods,svc -o wide
```

## Перевірка доступності всередині кластера
```
kubectl run test-client --image=busybox:1.36 --rm -i --restart=Never -- wget -qO- http://web-v4-svc
kubectl run test-dns --image=busybox:1.36 --rm -i --restart=Never -- nslookup web-v4-svc.default.svc.cluster.local
```
У ClusterIP немає зовнішнього порту (`EXTERNAL-IP <none>`), тому сервіс відповідає лише подам усередині кластера.
