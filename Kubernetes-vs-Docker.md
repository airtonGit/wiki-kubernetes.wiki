## Kubernetes vs Docker

| swarm | kubernetes|
|-------|-----------|
| docker service list | kubectl get pods |
| docker service logs service-name | kubectl logs deployment-name container-name |
| docker exec -it container-id command | kubectl exec -it pod-name -- command |
|   | kubectl describe pod-name |
