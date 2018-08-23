To deploy, see [here](https://github.com/CJWorkbench/cjworkbench/wiki/Administering-with-Kubernetes)

To reboot a server, from the [Google Cloud project console](https://console.cloud.google.com/kubernetes/workload?project=cj-workbench&workload_list_tablesize=50), navigate to the _pod_ (not _deployment_) that is having problems, and delete the _pod_ (not the _deployment_)

## Changing environment variables
Environment variables are set per-pod in individual yaml files, e.g. [frontend-deployment.yaml](https://github.com/CJWorkbench/cjworkbench/blob/master/deploy/kubernetes/frontend-deployment.yaml)

Many environment variables are secrets, which can be set through kubectl like this: `kubectl edit secret cjw-intercom-secret --namespace production` or [through Google Cloud console](https://console.cloud.google.com/kubernetes/secret/us-central1-b/workbench/production/cjw-intercom-secret?project=cj-workbench&tab=details)