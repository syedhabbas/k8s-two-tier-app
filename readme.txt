###################################
#   Author: Syed Haider Abbas
#   Version:    1.0.2
#   Created:   December 7, 2026
#   Updated:   December 24, 2026
###################################

In this project we will create a tier 2 application in NodeJS and MongoDB
Will create kubeadm cluster on k8s-master and k8s-worker nodes on EC2 AWS
Then deploy our application.

Following git repositories are used in this project...!
https://github.com/syedhabbas/k8s-two-tier-app
https://github.com/syedhabbas/tier2


We created Namespace, Pod, Deployment and Service yml files and these are
working properly.

# kubectl get nodes 
# kubectl get pods
# kubectl get pods --namespace kanosh
# kubectl get pods -o wide --namespace kanosh
# kubectl delete pods kanosh-deployment-7d4cbc7d47-bztsw --namespace kanosh
# kubectl scale deployment/kanosh-deployment --namespace kanosh --replicas=5
# kubectl scale deployment/kanosh-deployment --namespace kanosh --replicas=3

To get inside a pod 
# kubectl get pods --namespace kanosh
# kubectl exec -it pods/kanosh-deployment-7d4cbc7d47-bztsw --namespace kanosh -- sh

# kubectl apply -f 2TierAppService.yml

# kubectl get service
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   41h


Important, below we can see service type is NodePort 

# kubectl get service --namespace kanosh
NAME             TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kanosh-service   NodePort   10.108.164.80   <none>        80:30007/TCP   14h

Update Image for nginx 
# kubectl set image deployment/nginx-deployment --namespace kanosh nginx=nginx:1.9.1

Checking the label fo k8s-master and k8s-worker nodes
# kubectl get nodes --show-labels

We update /etc/hosts file for hostname 
# vim /etc/hosts 
# ip-172-31-28-183  worker 
# sudo hostnamectl set-hostname your-new-hostname

# Once PV, PVC is working - test with Following commands 
# kubectl exec pods/storage-test-pod --namespace kanosh -- sh -c 'echo "persisted on worker" > /usr/share/nginx/html/index.html'
# kubectl delete pod storage-test-pod --namespace kanosh
# kubectl apply -f persistentVolume.yml
# kubectl exec -it pods/storage-test-pod --namespace kanosh -- cat /usr/share/nginx/html/index.html

check logs after joining master node 
# sudo journalctl -u kubelet -n 50 --no-pager

Important --> Rolling Update.

When we Update nginx image and if there is an error, some of the containers will keep working is 
quintessential for rolling update.

Deployment --> it allows us to scale up and scale down pods., easy to use.
ReplicaSet --> it don't allow us to scale up or scale down pods.
DaemonSet --> It will make sure every worker node will get at least one pod. 
StatefulSet --> keep a state 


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



We connected mongodb, with mongodb.yml file., which is a working yml file for EC2 - k8s-master and k8s-worker nodes
We had to recreate NodeJS image with platform specific command, In NodeJS we had to mention mongodb URL for cloud/Atlas

# docker build --platform linux/amd64 -t tier2:latest .
# docker tag tier2-app:latest syedhabbas/tier2:latest
# docker login -u syedhabbas
# docker push syedhabbas/tier2:latest 

We also mentioned mongodb URI, with cluster path as mentioned below in mongodb.yml file.
MONGO_URI: "mongodb+srv://username:password@cluster0.ocvwaar.mongodb.net/mydb?retryWrites=true&w=majority"


=============== Steps to follow if worker node reboots and Ip-address changed =====================

1. Drain and remove the old node (on the master/control plane)
    kubectl drain <WORKER_NODE_NAME> --ignore-daemonsets --delete-emptydir-data
    kubectl delete node <WORKER_NODE_NAME>

2. Reset the worker node (on the worker)
    sudo kubeadm reset
    sudo rm -rf /etc/kubernetes/kubelet.conf /etc/kubernetes/pki/ca.crt /var/lib/kubelet/* $HOME/.kube/config

    note -- > If kubeadm reset hangs on container cleanup, 
    restart your container runtime (containerd, cri-o, or docker) and re-run it
3. 
    sudo systemctl daemon-reload
    sudo systemctl restart kubelet

4. Generate a fresh join command (on the master) and rejoin (on the worker)
    # On master
        kubeadm token create --print-join-command

    # On worker
        sudo kubeadm join <MASTER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>

=============Steps to Update hostname in AWS EC2 for PV, PVC Configuration =====================

In AWS EC2 uses hostname as ip-x-x-x-x so we need to Configure kubelet with following arguments

1. Configure kubeadm with the AWS cloud provider flag so the kubelet registers with the exact AWS node name. 
    Add --cloud-provider=external to /etc/default/kubelet on both master and worker node. 
    KUBELET_EXTRA_ARGS="--cloud-provider=external"

2.  Restart the kubelet and re-join or re-initialize the node

    # sudo systemctl daemon-reload
    # sudo systemctl restart kubelet

===========================================================================
===== Still working on =====
Next we are working on username/password security., how to hide it in yml file.
Will continue from persistent volumes PV and persistent volumes claim PVC 
