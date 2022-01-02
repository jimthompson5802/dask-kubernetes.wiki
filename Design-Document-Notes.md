# Summary of Changes

* Added `kubeflow` section to `dask-kubernetes`'s `kubenetes.yaml` template file.
  * Boolean flag `enable_kubeflow_support` indicates to run-time whether `kubeflow` specific code should be executed.
  * Add `kubeflow` specific templates
    * `scheduler-envoyfilter-template`:  `istio` `EnvoyFilter` resource
    * `scheduler-ui-service-template`: `k8s` `Service` resource used in conjunction with the `VirtualService` resource
    * `scheduler-virtual-service-template`:  `istio` `VirtualService` resource

* Added boolean parameter (`kubeflow`) to `KubeCluster` class to indicate whether `kubeflow` is active or not.  Default value is `False`. 

* Renamed scheduler and dashboard port, `comm` to `tcp-comm` and `dashboard` to `http-dashboard`) to comply with `istio` convention.  Need to test on vanilla k8s cluster to ensure no adverse regressions.

* Added these internal methods to the `core.Scheduler` class:
  * `_create_kubeflow_resources()` if `kubeflow.enable_kubeflow_support == True` creates the k8s resources required to support `kubeflow` when Dask Scheduler object is created.
  * `_delete_kubeflow_resources()` removes `kubeflow` resources when Dask Scheduler object is terminated.


* Added constants: `ISTIO_API_GROUP`, `ISTIO_API_VERSION_ENVOYFILTER` and `ISTIO_API_VERSION_VIRTUALSERVICE` used in creating the `istio` custom resource objects.
  * 

