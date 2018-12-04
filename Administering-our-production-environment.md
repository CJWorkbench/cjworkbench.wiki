
## Setting up Kubernetes, or deploying
See [here](https://github.com/CJWorkbench/cjworkbench/wiki/Administering-with-Kubernetes)

## List running pods
`kubectl -n production get pods` or `kubectl -n staging get pods`

## Reboot a server
To reboot a server, from the [Google Cloud project console](https://console.cloud.google.com/kubernetes/workload?project=cj-workbench&workload_list_tablesize=50), navigate to the _pod_ (not _deployment_) that is having problems, and delete the _pod_ (not the _deployment_)

To reboot the Wordpress database, `gcloud compute ssh [wordpress]; systemctl restart apache2; systemctl restart mysql`

## Viewing logs
Go to the [deployment page on Google Cloud Console](https://console.cloud.google.com/kubernetes/deployment/us-central1-b/workbench/staging/frontend-deployment?project=cj-workbench&tab=overview&deployment_overview_active_revisions_tablesize=50&duration=PT1H&pod_summary_list_tablesize=20) and click "container logs"

Or to view at the console, `kubectl -n production logs -f [container id]`

To view many containers that run in the same pod, e.g. all web servers, `kubectl -n production logs -f -lapp=frontend-app`

## Changing environment variables
Environment variables are set per-pod in individual yaml files, e.g. [frontend-deployment.yaml](https://github.com/CJWorkbench/cjworkbench/blob/master/deploy/kubernetes/frontend-deployment.yaml)

To view current values, you can do `kubectl -n production exec -it frontend-deployment-644866b6d4-fcmh7 env` for a particular pod.

Many environment variables are secrets, which can be set through kubectl like this: `kubectl edit secret cjw-intercom-secret --namespace production` or [through Google Cloud console](https://console.cloud.google.com/kubernetes/secret/us-central1-b/workbench/production/cjw-intercom-secret?project=cj-workbench&tab=details)

