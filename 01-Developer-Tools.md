# Setup for development:
## Repos for development
For development install `dask-kubernetes` as an editable package after cloning repo, i.e., `pip install -e dask-kubernetes`
```
# set up for dask-kubernetes development
git clone https://github.com/jimthompson5802/kubeflow_lab \
  && pushd kubeflow_lab/setup \
  && ./set_me_up.sh \
  && git config credential.helper 'cache --timeout=7200' \
  && popd \
  && git clone https://github.com/jimthompson5802/dask-kubernetes \
  && pushd dask-kubernetes \
  && git checkout enable-kubeflow \
  && git config credential.helper 'cache --timeout=7200' \
  && popd \
  && pip install -e dask-kubernetes \
  && git clone https://github.com/jimthompson5802/dask_kubeflow \
  && pushd dask_kubeflow \
  && git checkout enable-kubeflow \
  && git config credential.helper 'cache --timeout=7200' \
  && popd
```

## Install from GitHub
Branch: `enable-kubeflow`
```
pip install git+https://github.com/jimthompson5802/dask-kubernetes.git@enable-kubeflow#egg=dask_kubernetes
```

## Install from built pre-release package
Copy link for a [release](https://github.com/jimthompson5802/dask-kubernetes/releases) and then `pip install` using the link.

## dask-labextension
Install for dask jupyterlab extension (assume JL 3+) must be burned into the jupyter notebook image launched by the user.

Reference: Example of working [`dask-labextension` in Docker container](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/recipes.html#dask-jupyterlab-extension).


## VSCode Extensions
* GIT Extension Pack
* Bookmarks
```
code-server --install-extension donjayamanne.git-extension-pack \
  && code-server --install-extension alefragnani.Bookmarks \
  && pip install -U pylint
```

## VSCode Launch Config for Debugger
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "cwd": "${fileDirname}"
        }
    ]
}
```

# Development Aids
## List not ready pods
```
alias ls-notready='kubectl get pod -A | grep -v Run'
```

## Monitor/clean-up DASK related k8s objects
```
# alias to see dask related resources 
alias show_dask='echo ">>pods:" && kubectl get pod -o wide -l app=dask \
  && echo -e "\n>>services:" && kubectl get svc -l app=dask \
  && echo -e "\n>>envoyfilter:" && kubectl get envoyfilter -l app=dask \
  && echo -e "\n>>virtualservice:" && kubectl get virtualservice -l app=dask \
  && echo -e "\n>>poddistruptionbudget:" && kubectl get pdb'

# alias to manually delete dask related resources
alias clean_dask='echo ">>pods:" && kubectl delete pod -l app=dask \
  && echo -e "\n>>services:" && kubectl delete svc -l app=dask \
  && echo -e "\n>>envoyfilter:" && kubectl delete envoyfilter -l app=dask \
  && echo -e "\n>>virtualservice:" && kubectl delete virtualservice -l app=dask \
  && echo -e "\n>>poddisruptionbudget:" && k-del pdb `k-get pdb -o jsonpath="{.items[*].metadata.name}"`'
 
```

## Setup port-forwards for accessing Scheduler Dashboard UI
Limitation:  Depends on naming convention, single instance of DASK cluster and VirtualService is defined.
```
dask_scheduler_name=`kubectl get vs -l app=dask -ojsonpath='{.items[0].metadata.name}'`
kubectl port-forward -n kubeflow-user svc/${dask_scheduler_name} 9087:8787 &
kubectl port-forward -n kubeflow-user svc/${dask_scheduler_name}-ui 9080:80 &

# print URI for accessing the dask scheduler
echo "http://localhost:7080`k-get vs ${dask_scheduler_name} -ojsonpath='{.spec.http[0].match[0].uri.prefix}'`"
```


# Build Package

## Create Release tag
Create git tag of the form `kubeflow-enablement-0.2.0-dev<9>`, where `<9>` is unique numeric identifier.  Push tag to `origin`.

## Build distribution files
cd to `dask-kubernetes` root directory.  Build both source and binary distributions.  If `build` and `dist` directories exist from prior build, delete the directories. Built packages will be found in `dist` directory.

Execute this command to build package distribution files.
```
python setup.py sdist bdist_wheel
```

## Test distribution files
* Create JupyterNotebook server
* Transfer binary distribution file to notebook server
* Install package with this command:
```
pip install dask_kubernetes-<version-identifier>.whl
```

## Create Release in `origin` repo
* Use tag created for the release
* Specify "Pre-release" indicator.
* Fill Release Notes
* Add "wheel" distribution file to "Release Assets"



# Connect to kubeflow via port-forwarding
## Kubeflow Central Dashboard
```
kubectl port-forward svc/istio-ingressgateway -n istio-system 8080:80 &
```
## DASK Scheduler Dashboard
update with specific <dask-service-name>
```
kubectl port-forward svc/<dask-service-name> -n kubeflow-user  9080:8787 &
```

# Docker Image
To address `dask-labextension` issue, created custom Docker image to use Jupyter notebook and Dask.  See [here](https://github.com/jimthompson5802/dask_kubeflow/tree/enable-kubeflow/docker) for building the docker image.  Use this custom image when running Jupyter Notebook server.

# Testing and Debugging Tools

## Intermittent Timeout Exception
A possible race condition exists between creating custom `istio` objects, such as `EnvoyFilter` and using DASK k8s objects such as the Scheduler pod.  Rare intermittent timeout exception when connecting to  DASK Scheduler.  Does not occur all the time but occurrences seem to happen on first connection in a newly created cluster.  Possibly related to delay in downloading dask images.  Added `timeout=60` to `Client()` object creation.


## Jupyterlab in a vanilla docker container
* port 8888: Notebook Server
* port 8787: DASK Scheduler Dashboard
```
docker run -p 8888:8888 -p 8787:8787 -e JUPYTER_ENABLE_LAB=yes  jupyter/scipy-notebook

```

## Debugging Service Access issues
Accessing the DASK Scheduler dashboard via external browser.  Log message from `istio-ingressgateway` pod in `istio-system` namespace.
```
[2021-12-24T20:10:00.990Z] "GET /apps/kubeflow-user/dask/ HTTP/1.1" 503 NR cluster_not_found - "-" 0 0 1 - "10.42.0.30" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/96.0.4664.110 Safari/537.36" "e0a0f958-8410-913c-92fb-c4129b58d0af" "localhost:8080" "-" - - 127.0.0.1:8080 127.0.0.1:49678 - -
```

## `dask-labextension`
* Based on local testing docker container, port 8787 needs to be exposed for `dask-labextension` to see cluster created by notebook and not created by `dask-labextension`.

## Debugging Jupyter Server Proxy issues
* **KEY LESSON**: `jupyter-server-proxy` package cannot be installed after container starts.  This package must be baked into the image for when `jupyterlab` starts.  This implies `dask-labextension` will need to be baked into the image.

* Do not have to expose the internal port, e.g., 5000
* Can turn off authentication.

```
# sample command to access test service behind proxy
curl -vvL http://127.0.0.1:8888/lab/proxy/5000; echo
```
```
# Sample Flask app
from flask import Flask
app = Flask(__name__)


@app.route('/')
def hello_world():
    return 'Hello World'

app.run()
```

`Dockerfile_jsp`
```
# Start from a core stack version
# docker build -t jupyter/scipy-jsp:latest -f Dockerfile_jsp .
# docker run -it --rm -p 8888:8888 jupyter/scipy-jsp:latest


FROM jupyter/scipy-notebook:latest

# jupyter-server-proxy must be baked into the image
RUN pip install --quiet --no-cache-dir flask jupyter-server-proxy && \
    fix-permissions "${CONDA_DIR}" && \
    fix-permissions "/home/${NB_USER}"

ENTRYPOINT ["jupyter", "lab", "--ip=0.0.0.0"]
```

Test bed for testing Jupyter server proxy w/o authentication required

```
docker run --rm -p 8888:8888 \
  -e JUPYTER_ENABLE_LAB=yes \
  --name jupyterlab \
  jupyter/scipy-jsp:latest --ServerApp.token='' --ServerApp.password=''
```

Test bed for testing Jupyter server proxy w authentication required

```
docker run --rm -p 8888:8888 \
  -e JUPYTER_ENABLE_LAB=yes \
  --name jupyterlab \
  jupyter/scipy-jsp:latest
```

## Debugging `istio`
Using the [`istio` sample application](https://istio.io/latest/docs/setup/getting-started/) to debug service access. 

Due to `k3d` container implementation, using these port mappings:
* host 8081 to `k3d` port 80 on load balancer

Using "Other Platforms" instructions for setting access through loadbalancer.  However, set these environment variables this way:
* `export INGRESS_HOST=localhost`
* `export INGRESS_PORT=8081`  

### istio kiali dashboard
To install, cd to istio directory
```
kubectl apply -f samples/addons
kubectl rollout status deployment/kiali -n istio-system

```

To show dashboard
```
istioctl dashboard kiali

```
