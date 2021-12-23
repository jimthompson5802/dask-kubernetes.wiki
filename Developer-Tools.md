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
  && pip install -e dask-kubernetes \
  && pushd dask-kubernetes \
  && git config credential.helper 'cache --timeout=7200' \
  && git checkout enable-kubeflow \
  && popd \
  && git clone https://github.com/jimthompson5802/dask_kubeflow \
  && pushd dask_kubeflow \
  && git config credential.helper 'cache --timeout=7200' \
  && popd
```
```
pip install jupyter-server-proxy

# install for dask jupyterlab extension (assume JL 3+)
pip install dask-labextension
```

## VSCode Extensions
* GIT Extension Pack
* Bookmarks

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

# Command to monitor/clean-up DASK related k8s objects
```
# helper commands to monitor and clean up dask related objects
alias clean_dask='echo ">>pods:" && kubectl delete pod -l app=dask \
  && echo -e "\n>>services:" && kubectl delete svc -l app=dask \
  && echo -e "\n>>envoyfilter:" && kubectl delete envoyfilter -l app=dask \
  && echo -e "\n>>virtualservice:" && kubectl delete virtualservice -l app=dask'
 

alias show_dask='echo ">>pods:" && kubectl get pod -l app=dask \
  && echo -e "\n>>services:" && kubectl get svc -l app=dask \
  && echo -e "\n>>envoyfilter:" && kubectl get envoyfilter -l app=dask \
  && echo -e "\n>>virtualservice:" && kubectl get virtualservice -l app=dask'

```

# Testing and Debugging Tools

## Jupyterlab in a vanilla docker container
* port 8888: Notebook Server
* port 8787: DASK Scheduler Dashboard
```
docker run -p 8888:8888 -p 8787:8787 -e JUPYTER_ENABLE_LAB=yes  jupyter/scipy-notebook

```