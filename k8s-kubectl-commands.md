# List multiple k8s object at a time
* `kubectl -n <namespace> get pod,svc,deployments`
  * main command here is "get". svc = service
  * use **commas** to list k8s **objects (pod, svc etc)**.
    * As compared to instances of the objects eg. pod-12312, pod-123123. For that use commas like "Delete multiple pods" below

# Pods
### List all pods:
* `kubectl -n <namespace> get pods`. 
### Get info on pods:
* `kubectl -n <namespace> describe pod <pod name>`.
  * `<pod name>` can be retrieved from `get pods` command.
### Run bash / "ssh" into the pod
The correct description is [Get a Shell to a Running Container](https://kubernetes.io/docs/tasks/debug-application-cluster/get-shell-running-container/)
* `kubectl -n <namespace> exec -it <pod name> -- /bin/bash`
  * **Note:** The double dash (--) separates the arguments you want to pass to the command from the kubectl arguments.
### Delete Multiple Pods:
* `kubectl -n <namespace> delete pod1 pod2 pod 3`
  * use spaces between pod names to list individual instance of a pod