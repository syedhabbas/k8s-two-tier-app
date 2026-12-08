
Creator: Syed Haider Abbas
Version:    1.0.1
Date Updated:   December 7, 2026


In this project we will create a tier 2 application in NodeJS and MongoDB
Will create kubeadm cluster on k8s-master and k8s-worker nodes on EC2 AWS
Then deploy our application

We created Namespace, Pod, Deployment and Service yml files and these are
working properly.

# kubectl get nodes 
# kubectl get pods
# kubectl get pods --namespace two-tier-app-namespace
# kubectl get pods -o wide --namespace two-tier-app-namespace
# kubectl delete pods two-tier-app-deployment-85c6cdc848-6ss8n --namespace two-tier-app-namespace
# kubectl scale deployment two-tier-app-deployment --namespace two-tier-app-namespace --replicas=10 

Next we will add MongoDB as backend database.


