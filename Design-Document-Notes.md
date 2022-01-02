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


# Limitations:
## Intermittent Timeout Exception
A possible race condition exists between creating custom `istio` objects, such as `EnvoyFilter` and using DASK k8s objects such as the Scheduler pod.  Rare intermittent timeout exception when connecting to  DASK Scheduler.  Does not occur all the time but occurrences seem to happen on first connection in a newly created cluster.  Maybe be related to delay in downloading dask images.

## `dask-labextension` and Scheduler UI Access
* Test DASK Labextension.  Does not work yet.  Tried several fixes: 
  * such as defining an `EnvoyFilter` just for the scheduler dashboard UI.  Did not work.
  * tested in vanilla docker container with docker image `jupyter/scipy-notebook`.  Although DASK works, the labextension does not work.  This should eliminate `k8s` and `kubeflow` as root cause.
  * Opened [issue](https://github.com/dask/dask-labextension/issues/222) with the project.  UPDATE:  Extension partially working.  See cited issue for resolution.  Able to use extension to start and monitor cluster.  However, extension does not recognize "remote" clusters.

* Enabled external DASK scheduler UI service. Given `dask-kubernetes` current design for cluster naming, using the scheduler UI requires accounting for the dynamic cluster names.  This solution is OK for current testing but not long-term sustainable.  Best solution is `dask-labextension`.


