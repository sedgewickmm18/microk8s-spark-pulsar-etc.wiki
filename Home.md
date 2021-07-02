### Introduction

You can find a longer tutorial [here](https://levelup.gitconnected.com/spark-on-kubernetes-3d822969f85b), it explains what kubernetes is and why installing Spark on kubernetes is a good idea.

### Installing microk8s

On Ubuntu 20.10 we can skip the first 3 items of the tutorial mentioned above. Just type in 

```
sudo snap install microk8s --classic
```

wait a bit, and run `microk8s status` to find out if the cluster is ready.

Now enable services like intra-cluster name resolution, dashboard, storage and ingress with

```
microk8s enable dns dashboard storage ingress
```

Again wait a bit until you can access the dashboard.

See also [Installing microk8s on Ubuntu](https://ubuntu.com/tutorials/install-a-local-kubernetes-with-microk8s#2-deploying-microk8s)

