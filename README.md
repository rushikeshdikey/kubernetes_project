# kubernetes_project
A java application having a tomcat webserver and mysql database pods using namespace, configMap, secret, persistentVolume, service, label, selector and replicaset.

Pre-requisites:
---------------
1. Install 'kubectl'
2. Install 'minikube'
3. Before working on this project make sure you have setup single node cluster and it is running.

Pod creation & project setup
----------------------------
Go to the directory where you have kept all your yaml files.

1. 1st create the images out of the Dockerfiles `Dockerfile-mysql` & `Dockerfile-tomcat`.
```
docker build -t mysql:latest -f /path/to/dockerfile/Dockerfile-mysql .
docker build -t tomcat:latest -f /path/to/dockerfile/Dockerfile-tomcat .
```
2. Create a namespace where you want to run your pod
```
kubectl create -f namespaceDefinition.yml
```
3. Create configMap
```
kubectl create -f configmap-mysql.yml
```

4. Create secret to secure the DB credentials
```
kubectl create -f secret-mysql.yml
```

5. Create *persistent volume* and *persistent volume claim*
```
kubectl create -f mysql-pv.yml
```

6. Now create pods using *replicaset*
**Note:** The service and replicaset are added in one yaml file
```
kubectl create -f replicasetDefinition-tomcat.yml
kubectl create -f replicasetDefinition-mysqldb.yml
```
