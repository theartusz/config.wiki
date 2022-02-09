# Kubernetes
- list all contexts
```
kubectl config get-contexts
```
- delete context from config
```
kubectl config delete-context <context-name>
```
- port forward
```
kubectl -n <namespace> port-forward svc/<svc name> <svc port>:<local port>
```
- test if user has access to perform specific action
```
kubectl auth can-i create deployments --as bob --namespace developer
```
- change name og kubectl context
```
kubectl config rename-context old-name new-name
```
- create generic secret
```
k create secret generic <secret-name> --from-literal=<key>=<value>
```
- spin up pod with busybox image which includes curl, log into it and delete after you     exit the pod
```
kubectl run curl-pod --image=radial/busyboxplus:curl -i --tty --rm
```
- go into pod and start bash shell
```
kubectl exec --stdin --tty <pod-name> -- /bin/bash
```
- connnect to node from debug pod - [microsoft documentation](https://docs.microsoft.com/en-us/azure/aks/ssh)
## Test sql database (azure) from pod
- create pod with sqlcmd installed
```
kubectl run -it sqlcmd --image=mcr.microsoft.com/mssql-tools
```
- send command to login to the sql database 
```
sqlcmd -S credit-ability-u-db-server.database.windows.net,1433 -d credit-ability-u-stacc-api-db -U stacc-db-api-user -P <skrivpassordher>
```
## Do a TCP dump from a Kubernetes node or Pod
1. start pod to debug node
```
kubectl debug nodes/<NODE-NAME> -it --image=mcr.microsoft.com/aks/fundamental/base-ubuntu:v0.0.11
```
2. install tcpdump
```
apt install tcpdump
```
3. start capturing images 
```
tcpdump -i eth0 tcp -w captured_packets.pcap
```
4. stop the capturing process manually
```
ctrl + c
```
  
## getting secret from kubernetes resource
```
k get secrets/alertmanager-slack-webhook -n=zeebe -o=json | jq -r '.data.webhookUrl' | base64 -d
```
or
```
k get secrets/alertmanager-slack-webhook -n=zeebe -o=yaml | yq e '.data.webhookUrl' - | base64 -d
```
or
```
kubectl get secret <secret name> -o jsonpath="{.data.<secret key>}" | base64 -d
```
  
# Alertmanager

- alertmanagerconfig is specific for each namespace
    
- the config files from each namespace are than merged together by config handler
    
- to access the alertmanager config file run:
```
k get alertmanagerconfig -n=<namespace> -o=yaml
```
    
- alertmanager matches alerts with routes based on labels:
    alertmanager:
    
    ```yaml
    - receiver: zeebe-slack-tmp-grafana-testalerts-default
        group_by:
        - job
        match:
          namespace: zeebe
          severity: critical
    ```
    
    alert:
    
    ```yaml
    labels:
      job: zeebe-cluster
      severity: critical
    ```

# Prometheus
- example of prometheus cpu usage:
```
sum(rate(container_cpu_usage_seconds_total{container!="",pod="prometheus-prometheus-operator-kube-p-prometheus-0"}[5m]))by(pod)
```
- example of prometheus memory usage:
  ``
- helmchart values for limits in prometheus: 
    ```yaml
	prometheus:
      prometheusSpec:
        resources:
          limits:
            memory: 3000Mi
            cpu: 500m
          requests:
            memory: 1500Mi
            cpu: 300m
	```
## disable monitoring of kube-scheduler
[aks-monitoring-with-prometheus](https://atouati.com/posts/2019/12/aks-monitoring-with-prometheus/)
On managed cloud services (like AKS, GKE and EKS) some targets (kube-scheduler, kube-controller-manager...) are hidden by the provider. To desable the alerts one must edit the default values when installing prometheus.
Example:
```yaml
# Forcing Kubelet metrics scraping on http 
kubelet:
  enabled: true
  serviceMonitor:
    https: false
# Disabling scraping of Master Nodes Components
kubeControllerManager:
  enabled: false
kubeScheduler:
  enabled: false
kubeEtcd:
  enabled: false
kubeProxy:
  enabled: false
```
## calculating burn rate
burn rate = (SLO budget consumption x SLO period) / alerting window size

14.4 = (0.02 x 30 days x 24 hours) / 1 hour 
- to consume 2% of SLO budget in 1 hour one needs burn rate of 14.4 