###################################
#   Author: Syed Haider Abbas
#   Version:    1.0.1
#   Updated:   December 7, 2026
###################################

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

# kubectl apply -f two-tier-app-service.yml
# kubectl get service --namespace two-tier-app-namespace

Important, below we can see service type is NodePort 

# kubectl get service --namespace two-tier-app-namespace

NAME                        TYPE            CLUSTER-IP          EXTERNAL-IP         PORT(S)               AGE
two-tier-app-service   NodePort      10.104.172.252         <none>        80:30007/TCP          42s

To access NodeJS application
http://k8s-worker-external-ip-address:30007 

We need to open inbound traffic for Port # 30007 in our security group on EC2 

Types of service
    -   Node port
    -   Cluster IP 
    -   Load Balancer 

        targetPort: 3000 # Pod port
        port: 80 # Node port
        nodePort: 30007 # external users will access application.


Next we will add MongoDB as backend database.


