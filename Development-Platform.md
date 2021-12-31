# Overview
Development performed on MacOS using [`k3d`](https://k3d.io) for the `k8s` cluster.  Setup instructions found [here](https://github.com/jimthompson5802/k3d-kubeflow-setup).

# Modify istio-ingressgateway to LoadBalancer
```
kubectl patch svc istio-ingressgateway -n istio-system -p '{"spec":{"type":"LoadBalancer"}}'
```
This should allow access to `k3d` `kubeflow` cluster via browser with URL `http://localhost:8080`.

To change back to NodePort
```
kubectl patch svc istio-ingressgateway -n istio-system -p '{"spec":{"type":"NodePort"}}'
```

# Monitor size of state.db used by `k3s` server
```
 docker exec -it k3d-kubeflow-server-0 ls -lh /var/lib/rancher/k3s/server/db
```

# Usage Notes
* Over time cpu utilization on `server-0` node becomes excessive for idle cluster, i.e., only system components running, no user work.  Grows from 100% to 200% (newly created `kubeflow` cluster ) to over 400%.  Work-around is to retreate cluster and re-install kubeflow.