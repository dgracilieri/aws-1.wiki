# Desplegar una aplicación web con Minikube

Para el tutorial voy a usar de ejemplo una aplicación propia de gestión de catálogos de cursos que desarrollé para probar un pequeño framework que implementé. La tengo alojada en GitHub y se puede obtener con:

## 1 Aplicación utilizada 

`git clone https://github.com/diyipol/framework.git`

## 2 Creación del despliegue con la base de datos

`minikube start --cpus 4 --memory 7680`

Una vez que tengamos minikube arrancado vamos a crear el PersistentVolume con el PersistentVolumeClaim al que se conectará la base de datos. Para no perder la información cada vez que paremos minikube, debemos crear el volumen en alguno de los siguientes directorios:
* /data
* /var/lib/minikube
* /var/lib/docker

Creamos catalogocursos-mysql-pv.yaml

`kind: PersistentVolume`
 `apiVersion: v1`
 `metadata:``
   `name: catalogocursos-mysql-pv-volume`
   `labels:`
     `type: local``
 `spec:`
   `storageClassName: manual`
   `capacity:`
     `storage: 5Gi`
   `accessModes:`
     `- ReadWriteOnce`
   `hostPath: path: "/data/catalogocursos-mysql-pv"`
`---`
 `apiVersion: v1`
 `kind: PersistentVolumeClaim`
 `metadata:`
   `name: catalogocursos-mysql-pv-claim`
 `spec:`
   `storageClassName: manual`
   `accessModes:`
     `- ReadWriteOnce`
   `resources:`
     `requests:`
       `storage: 5Gi`

## 3 Seguidamente desplegamos en kubernetes:
`kubectl create -f catalogocursos-mysql-pv.yaml`
## 4 Mostramos la información del PersistentVolume creado

`kubectl describe pv

Name:            catalogocursos-mysql-pv-volume
Labels:          type=local
Annotations:     pv.kubernetes.io/bound-by-controller=yes
Finalizers:      [kubernetes.io/pv-protection]
StorageClass:    manual
Status:          Bound
Claim:           default/catalogocursos-mysql-pv-claim
Reclaim Policy:  Retain
Access Modes:    RWO
Capacity:        5Gi
Node Affinity:   
Message:         
Source:
    Type:          HostPath (bare host directory volume)
    Path:          /data/catalogocursos-mysql-pv
    HostPathType:  
Events:            `

## 5 Lo siguiente que vamos a hacer es crear el servicio catalogocursos-mysql-svc.yaml
`apiVersion: v1
kind: Service
metadata:
    name: catalogocursos-mysql-service
spec:
    type: NodePort
    selector:
        app: catalogocursos-mysql-service
    ports:
      - name: my-sql
        port: 3306`
Establecemos «type: NodePort» para poder conectarnos a la base de datos desde algún cliente fuera del clúster.
## 6 Por último creamos el despliegue catalogocursos-mysql-deployment.yaml para que se conecte con el servicio y el PersistentVolumeClaim anteriormente creados:
`apiVersion: apps/v1 
kind: Deployment
metadata:
  name: catalogocursos-mysql-deployment
spec:
  selector:
    matchLabels:
      app: catalogocursos-mysql-service
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: catalogocursos-mysql-service
    spec:
      containers:
      - image: mysql:5.7.23
        name: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: root
        - name: MYSQL_DATABASE
          value: cursos_autentia
        ports:
        - containerPort: 3306
          name: mysql
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-persistent-storage
        persistentVolumeClaim:
          claimName: catalogocursos-mysql-pv-claim`
## 7 Desplegamos las app
`kubectl create -f catalogocursos-mysql-svc.yaml`

`kubectl create -f catalogocursos-mysql-deployment.yaml`
## 8 Validamos estado del deploy
`kubectl get pods `
## 9 Cuando ya esté en estado «Running» podemos pedirle a minikube la url para conectarnos a la base de datos desde cualquier cliente externo:
`minikube service catalogocursos-mysql-service --url`
Ya con cualquier cliente de base de datos como DBeaver podremos acceder a la base de datos en la url y puerto que nos devuelva. En este ejemplo en particular, para que la aplicación catálogo de cursos funcione, tenemos que pasar el parche db_schema.sql que se encuentra en la carpeta sql del proyecto, teniendo en cuenta que la base de datos ya tiene que estar creada.
## 10 Creación del despliegue con la aplicación web
Lo primero que vamos a hacer es generar la imagen docker con el war desplegado en el tomcat para usar en kubernetes. Generamos primero un war con el perfil kubernetes. En este caso, en esta aplicación, el perfil cambia la url de conexión de base de datos, para que pueda conectar con la que acabamos de crear de forma que la url de conexión quede del tipo:

jdbc:mysql://catalogocursos-mysql-service:3306/cursos_autentia

Generamos el war:

`mvn clean package -Pkubernetes`
## 11 Ahora creamos el Dockerfile con el que tenemos que construir la imagen
`FROM tomcat:9.0.13-jre8-alpine
MAINTAINER Pablo Betancor Lugo

ADD ./cursosautentia.war /usr/local/tomcat/webapps/

CMD ["catalina.sh", "run"]`
## 12 Necesitamos construir la imagen de forma que esté accesible desde minikube. Para poder trabajar con el daemon de docker desde el host mac/linux es necesario usar el comando docker-env
`eval $(minikube docker-env)`
## 13 Construimos la imagen y queda dentro del catálogo de imágenes del Docker que corre dentro de Minikube:
`docker build -t cursosautentia .`
## 14 Creamos el servicio catalogocursos-webapp-svc.yaml:
`apiVersion: v1
kind: Service
metadata:
    name: catalogocursos-webapp-service
spec:
    type: NodePort
    selector:
        app: catalogocursos-webapp-service
    ports:
      - name: tomcat
        port: 8080`
## 15 Creamos el despliegue catalogocursos-webapp-deployment.yaml teniendo en cuenta que en el pod spec debemos poner el mismo nombre de la imagen con el que la construimos (por ejemplo cursosautentia) y establecer «imagePullPolicy» a «Never», para que kubernetes no intente descargar la imagen.
`apiVersion: apps/v1 
kind: Deployment
metadata:
  name: catalogocursos-webapp-deployment
spec:
  selector:
    matchLabels:
      app: catalogocursos-webapp-service
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: catalogocursos-webapp-service
    spec:
      containers:
      - image: cursosautentia:latest
        name: cursosautentia
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
          name: cursosautentia`
## 16 Desplegamos 
`kubectl create -f catalogocursos-webapp-svc.yaml`
`kubectl create -f catalogocursos-webapp-deployment.yaml`
## 17 Comprobamos que todos los objetos se han creado:
`kubectl get all -l app=catalogocursos-webapp-service`



