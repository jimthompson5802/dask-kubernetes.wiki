# Overview

* Kanban for current status can be found [here](https://github.com/jimthompson5802/dask_kubeflow/projects/1).  Two releases planned:
  * `0.2.0-dev0` (Completed)
  * `0.2.0-dev1` Once this completes, should be in position to submit PR to DASK project. (Completed)
  * `0.2.0-dev2` Resolve access to dask scheduler ui issue including use of `dask-labextension` and code clean up. (Active)

* Development occurring on [`enable-kubeflow`](https://github.com/jimthompson5802/dask-kubernetes/tree/enable-kubeflow) branch.

* Added `kubeflow` section to `dask-kubernetes`'s `kubenetes.yaml` template file.

* Added boolean parameter (`kubeflow`) to `KubeCluster` class to indicate whether `kubeflow` is active or not.  Default value is `False`. 

* A possible race condition exists between creating custom `istio` objects, such as `EnvoyFilter` and using DASK k8s objects such as the Scheduler pod.  Currently using a simple time delay (5 seconds) after defining `EnvoyFilter` to allow the object to be fully operational.   Without this delay, DASK client/workers attempt to connect to scheduler and a timeout error occurs.  Need to look for alternative coordination mechanism that will not be affected by workload.
  * Removed time delay, unable to generate timeout exception.  Will need to monitor this.  UPDATE: Does not occur all the time but seems to be occur during first time download of docker image after a cluster is created.

* Test DASK Labextension.  Does not work yet.  Tried several fixes: 
  * such as defining an `EnvoyFilter` just for the scheduler dashboard UI.  Did not work.
  * tested in vanilla docker container with docker image `jupyter/scipy-notebook`.  Although DASK works, the labextension does not work.  This should eliminate `k8s` and `kubeflow` as root cause.
  * Opened [issue](https://github.com/dask/dask-labextension/issues/222) with the project.  UPDATE:  Extension partially working.  See cited issue for resolution.  Able to use extension to start and monitor cluster.  However, extension does not recognize "remote" clusters.

* Enabled external DASK scheduler UI service. Given `dask-kubernetes` current design for cluster naming, using the scheduler UI requires accounting for the dynamic cluster names.  This solution is OK for current testing but not long-term sustainable.  Best solution is `dask-labextension`.


* Renamed scheduler and dashboard port, `comm` to `tcp-comm` and `dashboard` to `http-dashboard`) to comply with `istio` convention.  Need to test on vanilla k8s cluster to ensure no adverse regressions.