# Scope of Change
Add support to create `istio` resources required to facilitate communications among client-scheduler-worker pods in a `kubeflow` enabled kubernetes cluster.  Change centered around updating the `Scheduler` class and the kubernetes YAML template file.

Expect to address these issues:
* https://github.com/dask/dask-kubernetes/issues/197
* https://github.com/dask/dask-kubernetes/issues/361

## Data Structures

* Added `kubeflow` section to `dask-kubernetes`'s `kubenetes.yaml` template file.
  * Boolean flag `enable_kubeflow_support` indicates to run-time whether `kubeflow` specific code should be executed.
  * Add `kubeflow` specific templates
    * `scheduler-envoyfilter-template`:  `istio` `EnvoyFilter` resource
    * `scheduler-ui-service-template`: `k8s` `Service` resource used in conjunction with the `VirtualService` resource
    * `scheduler-virtual-service-template`:  `istio` `VirtualService` resource

* Added boolean parameter (`kubeflow`) to `KubeCluster` class to indicate whether `kubeflow` is active or not.  Default value is `False`. 

* Renamed scheduler and dashboard port, `comm` to `tcp-comm` and `dashboard` to `http-dashboard`) to comply with `istio` convention.  Need to test on vanilla k8s cluster to ensure no adverse regressions.

* Added constants: `ISTIO_API_GROUP`, `ISTIO_API_VERSION_ENVOYFILTER` and `ISTIO_API_VERSION_VIRTUALSERVICE` used in creating the `istio` custom resource objects.

## Code Changes
* Updated `core.KubeCluster` constructor `__init__()` to enable support for `kubeflow`.
* Added these internal methods to the `core.Scheduler` class:
  * `_create_kubeflow_resources()` if `kubeflow.enable_kubeflow_support == True` creates the k8s resources required to support `kubeflow` when Dask Scheduler object is created.
  * `_delete_kubeflow_resources()` removes `kubeflow` resources when Dask Scheduler object is terminated.

# Limitations:

## `dask-labextension`
`dask-labextension` works with a "local cluster" the extension creates.  However, does not work with `LocalCluster` or `KubeCluster` created clusters.
* Using `curl` able to access both `LocalCluster` and `KubeCluster` scheduler dashboard services from within the namespace.

## Scheduler Dashboard UI Access
* Enabled external DASK scheduler UI service. Given `dask-kubernetes` current design for cluster naming, using the scheduler UI requires accounting for the dynamic cluster names.  
* Unable to access `KubeCluster` using the browser with the `VirtualService` defined URI.
* Using `kubectl port-forward` able to access the `KubeCluster` scheduler dashboard with a browser.

# Development Environment
* `k3d` kubernetes cluster with `k8s 1.21.x`
* `kubeflow 1.4`
* `istio 1.9`
