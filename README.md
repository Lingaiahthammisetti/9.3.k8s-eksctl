* Before starting EKS Cluster, we will install eksctl, kubectl and aws configure.

* Repo created for installing EKS Cluster and deleting EKS Cluster.

# Note: When you create an EKS cluster with eksctl, it generates a kubeconfig file that kubectl uses to connect to the cluster.
```
eksctl create cluster --config-file=eks.yaml
```
```
aws eks update-kubeconfig --region us-east-1 --name expense
```
```
eksctl delete cluster --config-file=eks.yaml
```


