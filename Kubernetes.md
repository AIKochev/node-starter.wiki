## Basic Minikube Commands

`minikube status`

`minikube start`

`minikube dashboard`

`minikube service first-app` -> minikube creates an external IP for us to access our services

## _kubectl_ commands - managing the kubernetes cluster

`kubectl create deployment first-app --image=_repo_/node-starter:1`

`kubectl expose deployment first-app --type=LoadBalancer --port 8080`

**--type can be:**
  - ClusterIP (default) -> Creates an address that does not change, but it's cluster internal
  - NodePort -> exposes this via the IP of the worker node, which makes it accessible from the outside
  - LoadBalancer -> creates a load balancer in the infrastructure of our cluster, exposes an unique IP and balances the incoming traffic to all pods, which are part of the service.

`kubectl scale deployment/first-app --replicas=3`

`kubectl set image deployment/first-app node-starter=alexkochev/node-starter:v2`

Kubernetes has rolling updates, so if you change the image to a new one (a newer version) it will start a new pod and try to launch it. But if the image is invalid then that new pod will be stuck. We can rollback that deployment and fix whatever we need to fix, before trying the update.

`kubectl rollout status deployment/first-app`

`kubectl rollout undo deployment/first-app`

`kubectl rollout history deployment/first-app`

`kubectl rollout history deployment/first-app --revision=1` -> get a more detailed view of a specific rollout

`kubectl rollout undo deployment/first-app --to-revision=1` -> returns the app to a specific previous revision


