### Задание 1. Установить кластер k8s с 1 master node

1. Подготовка работы кластера из 5 нод: 1 мастер и 4 рабочие ноды.
2. В качестве CRI — containerd.
3. Запуск etcd производить на мастере.
4. Способ установки выбрать самостоятельно.

------

**Решение**

```bash
# настроен master с kubelet kubeadm kubectl  CRI containerd
# контейнеры coredns не запускались
1 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling
# добавлен патч
kubectl -n kube-system patch deployment coredns --type=json -p='[{"op": "add", "path": "/spec/template/spec/tolerations", "value": [{"key": "node-role.kubernetes.io/control-plane", "operator": "Equal", "value": "true", "effect": "NoSchedule"}, {"key": "node-role.kubernetes.io/master", "operator": "Equal", "value": "true", "effect": "NoSchedule"}, {"key": "node-role.kubernetes.io/etcd", "operator": "Equal", "value": "true", "effect": "NoExecute"}, {"key": "CriticalAddonsOnly", "operator": "Exists", "effect": "NoSchedule"}]}]'
# для запуска новых, удалил старые поды
kubectl delete pods -n kube-system -l k8s-app=kube-dns
# через join по токену добавлены предустановленные по базовой инструкции ( пакеты: k8s, containerd. dns, containerd, sysctl ) workers
# чтобы обновление не сломали кластер на master и workers выполнен
apt-mark hold kubelet kubeadm kubectl
```

![](https://github.com/user-attachments/files/28808794/1.bmp)
