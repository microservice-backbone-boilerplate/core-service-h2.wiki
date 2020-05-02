# preparations
1. describe high-level architecture, and decide a or b?
  - [a] create describe.yaml and service.yaml files or [b] use kubectl commands
    - ui
    - api
    - web
    - db (replication.yaml and volume.yaml etc..)
2. create image w/ Dockerfile, then deploy image to 
   - ${docker-user-name}/<image-name> or 
   - gcr.io/${project-id}/<image-name>

# executions
first, you need a kubernetes cluster. 
1. (node)      gcloud container clusters create <clusterName>
   - cluster N
     - node K=N*maxNodes
       - pod 1..M (depending on workloads)
         - service 1   

2. (pod 1)     kubectl run <appName> —-image=<image-url>
3. (pod M)     kubectl scale deployment <appName> —-replicas=M 
4. (service)   kubectl expose deployment <appName> —-port=8080 —-type=LoadBalancer  

