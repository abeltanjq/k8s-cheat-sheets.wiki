# List multiple k8s object at a time
* `kubectl -n <namespace> get pod,svc,deployments`
  * main command here is "get". svc = service
  * use **commas** to list k8s **objects (pod, svc etc)**.
    * As compared to instances of the objects eg. `pod-sdf676sdf`, `pod-iuo758jkh`. For that use spaces like "Delete multiple pods" below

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
* `kubectl -n <namespace> delete pod1 pod2 pod3`
  * use spaces between pod names to list individual instance of a pod
### See Logs of a pod
* `kubectl -n <namespace> logs <pod name>`

# Secrets
### Value of a secret
* `kubectl -n <namespace> get secret <secret name> -o jsonpath="{.data.<One of the KEYs in secret>}" | base64 --decode`
### Edit secret - via vi editor mode
* `kubectl -n <namespace> edit secret <secret name>
  * edit the secret like in vim
## Migrating secrets between clusters / namespaces
### Export secrets
* `kubectl -n <namespace> get secret <secret name> -o yaml > <secret file name>.yaml
### Import / apply secrets
* `kubectl -n <namespace> apply -f <secret file name>.yaml

# Contexts
Switching of context is required when you have different clusters in different regions.
### See all contexts
* `kubectl config get-contexts`.
  * Notice "-n <namespace>" is **omitted**.