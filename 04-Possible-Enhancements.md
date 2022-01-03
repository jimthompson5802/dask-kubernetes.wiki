## Work w/in `istio` infrastructure
* [Current code](https://github.com/dask/dask-kubernetes/blob/bf66618346840ccfbd35ab68df7625bf365fd3cc/dask_kubernetes/core.py#L108-L116) fails when `istio` sidecar is injected.  This creates more than one container in the pod.  API call fails not knowing which container log to retrieve.  This necessitates use of disabling istio sidecar injection.   Modify the section of code to retrieve from container named 'dask'.  This could support use of `istio` injection.

* Externalize specification of `EnvoyFilter`, for example, through new user specified config YAML.  This should support org specific security requirements.

* Externalize URI specification for the `VirtualService`.  This will allow user control the syntax of the service name specification.