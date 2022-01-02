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
* Over time cpu utilization on `server-0` node becomes excessive for idle cluster, i.e., only system components running, no user work.  Grows from about 100% (newly created `kubeflow` cluster ) to over 400%.  Work-around is to recreate cluster and re-install kubeflow.
  * Possible [root cause](https://github.com/k3s-io/k3s/issues/1575#issuecomment-613078214), need verification.  UPDATE: tried `vacuum` command, did not help.

# Random Notes
## Build sqlite3 command 
### Note: use of sqlite3 did not resolve high cpu utilization on idle cluster.  Keeping this for reference purposes only.
### Ubuntu docker container to build sqlite3
```
docker run --rm -it ubuntu:20.04 /bin/bash
```

### Run in ubuntu container
```
# get required build tools
apt-get update
apt-get install -y build-essential unzip wget file

# retrieve sqlite source code
wget https://www.sqlite.org/2021/sqlite-amalgamation-3370100.zip
unzip sqlite-amalgamation-3370100.zip

# build  cli
gcc -DSQLITE_THREADSAFE=0 shell.c sqlite3.c -static -s   -o sqlite3
```
After building the `sqlite3` binary, download from ubuntu container to MBP then upload to `k3d-kubeflow-server-0` container to compress `state.db`
```
sqlite3 /var/lib/rancher/k3s/server/db/state.db
sqlite> vacuum;
sqlite> .quit
```