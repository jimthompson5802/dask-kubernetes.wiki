# Overview
Development performed on MacOS using [`k3d`](https://k3d.io) for the `k8s` cluster.  Setup instructions found [here](https://github.com/jimthompson5802/k3d-kubeflow-setup).

# Modify istio-ingressgateway to LoadBalancer
```
kubectl patch svc istio-ingressgateway -n istio-system -p '{"spec":{"type":"LoadBalancer"}}'
```
To change back to NodePort
```
kubectl patch svc istio-ingressgateway -n istio-system -p '{"spec":{"type":"NodePort"}}'
```

# Monitor size of state.db used by `k3s` server
```
 docker exec -it k3d-kubeflow-server-0 ls -lh /var/lib/rancher/k3s/server/db
```

# scratchpad
```
k-get vs dex -n auth -o jsonpath='{.spec.gateways[0]}'
```