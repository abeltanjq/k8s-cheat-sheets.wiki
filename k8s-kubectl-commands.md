# List multiple k8s object at a time
* `kubectl -n <namespace> get pod,svc,deployments`
  * main command here is "get". svc = service
  * use **commas** to list k8s **objects (list of instances)**.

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
