## Finding a Pod’s Cluster IP

To find the cluster IP address of a Kubernetes pod, use the kubectl get pod command on your local machine, with the option -o wide. This option will list more information, including the node the pod resides on, and the pod’s cluster IP.

$>kubectl get pod -o wide

![](https://github.com/airtonGit/wiki-kubernetes/blob/master/temp.png)