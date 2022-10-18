#  Día 5
# 1.1. Laboratorio Docker 

## Instalación de VM con un sistema operativo Ubuntu Server.
* Descarga [Descarga](https://releases.ubuntu.com/22.04.1/ubuntu-22.04.1-live-server-amd64.iso?_ga=2.152062846.690437659.1664647910-1020373922.1664647910)
* Nota. Al crear la máquina virtual debe tener como mínimo 2 core cpu y la configuración de red en adaptador puente.
* [Descarga Virtualbox](https://www.virtualbox.org)
[Instalacion Ubuntu Server](https://www.youtube.com/watch?v=Rfpas4n_0DE)
* Instalación de Docker.
Desinstalación de versiones antiguas de docker del sistema operativo.

`sudo apt-get remove docker docker-engine docker.io containerd runc`

Actualización de los repositorios del sistema operativo e instalación de dependencias necesarias.

`sudo apt-get remove docker`

`docker-engine docker.io containerd runc`

Actualización de los repositorios del sistema operativo e instalación de dependencias necesarias.

`sudo apt-get update` 

`apt-get install ca-certificates curl gnupg lsb-release`

Agregamos la Key del repositorio de docker para ubuntu.

`sudo mkdir -p /etc/apt/keyrings`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`


Agregamos el repositorio.

`echo \ "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

Actualización de los repositorios del sistema operativo e instalación de docker.

`sudo apt-get update` 

`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin`

Habilitación del servicio de docker.

`sudo systemctl enable docker` 

`sudo systemctl start docker`
## Comandos Básicos
* Descargar una imagen

`docker pull`

* Compilar imagen a partir del Dockerfile.

`docker build -t nginx-rocky .`

* Ver la imagen creada.

`docker images`

* Ver docker

`docker ps`

`docker ps -a`

* Ejecutar un contenedor.

`docker run -d -it --name centos01 centos`

* Ejecutar comandos dentro de un docker.

`docker exec -it centos01 /bin/bash`

`docker exec -it centos001 bash -c "ping 172.19.0.2"`

`docker exec -it centos01 ls /`

* Parar un contenedor

`docker stop centos01`

`Iniciar un contenedor` 

`docker start centos01`

* Reiniciar un contenedor

`docker restart centos01`

* Ver la información de un contenedor

`docker inspect centos01`

* Información del servicio de Docker.

`docker info`

* Listar volúmenes creados

`docker volume ls`

* Crear un volumen

`docker volume create docker`

* Eliminar un volumen

`docker volume rm docker`

* Creación contenedor con MySql

`docker run -d --name mysql01 -e MYSQL_ROOT_PASSWORD=1234567890 -p 3306:3306  mysql` 

`docker exec -it mysql01 mysql -u root -p`

`show databases;`

`create database docker;`

`show databases;`

* Eliminar contenedor MySql

`docker rm -f mysql01`

`docker run -d --name mysql01 -e MYSQL_ROOT_PASSWORD=1234567890 -p 3306:3306  mysql `

`show databases;`

* Volúmenes de host

`docker rm -f mysql01`

`mkdir mysql`

`docker run -d --name mysql01 -e MYSQL_ROOT_PASSWORD=1234567890 -v /root/docker/volumenes/mysql:/var/lib/mysql -p 3306:3306  mysql`

`docker exec -it mysql01 mysql -u root -p`

`show databases;`

`create database docker;`

`show databases;`

`quit;`

`docker rm -f mysql01`

* Volúmenes de Anonymous
* Elimina todos los contenedores --- Cuidado :(

`docker rm -fv $(docker ps -aq)`

`docker run -d --name mysql01 -e MYSQL_ROOT_PASSWORD=1234567890 -v /var/lib/mysql -p 3306:3306  mysql`

`docker exec -it mysql01 mysql -u root -p`

`docker rm -f mysql01`

* Volúmenes nombre dos.

`docker volume create docker`

`docker run -d --name mysql01 -e MYSQL_ROOT_PASSWORD=1234567890 -v docker:/var/lib/mysql -p 3306:3306  mysql`

`docker exec -it mysql01 mysql -u root -p`

`show databases;`

`create database docker;`

`show databases;`

`quit;`

`docker rm -f mysql01`

* Compartir Volúmenes entre contenedores. Hora - Nginx

`docker build -t hora .`

`docker images`

`docker volume create share`

`docker volume ls`

`docker run -d -v share:/opt --name hora hora`

`docker exec -it hora /bin/bash`

`docker run -d --name nginx -v share:/usr/share/nginx/html -p 8080:80 nginx`

`docker exec -it nginx /bin/bash`

* Volúmenes dangling

`docker volume rm $(docker volume ls -f dangling=true -q)`


* DOCKER NETWORK
* Listar las redes 

`docker network ls`

* Crear una Red

`docker network create net01`

* Eliminar una Red

`docker network rm net01`

* Crear una Red especificando algunos parámetros

`docker network create --driver=bridge --subnet=192.19.0.0/24 net01 `

* Inspeccionando una Red.

`docker network inspect net01`

* Crear un contenedor a una red específica.

`docker run -it -d --name centos02 centos`

`docker run -it -d --name centos03 centos`

`docker exec -it centos02 ping ip-contenedor`

`docker run -it -d --name  centos02 --network net01 centos`

`docker inspect centos02`

* Conectar un contenedor a una red específica.

`docker exec -it centos02 ping ip-contenedor`

`docker network connect net01 centos02`

`docker exec -it centos02 ping centos03`

`docker exec -it centos03 ping centos02`

* Desconectar un contenedor a una red específica.

`docker network disconnect net01 centos02`

`docker exec -it centos02 ping centos03`

`docker exec -it centos03 ping centos02`

#Lab entre varios contenedores.
Imagen.
docker run -dit --network host --name app nginx
## DOCKER COMPOSE
# Explicacion.
version:
services:
volume:
network:


# 1.2 Laboratorio Kubernetes

# Tool Kubernetes

##  Descarga del binario
`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

## Instalación
`sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`

## Validación  de la instalación
`kubectl version --client`
[Más información](https://kubernetes.io/docs/tasks/tools)

# Instalación MiniKube

## Descargamos el binario de minikube
`curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux -amd64`

## Realizamos la instalación del binario de minikube
`sudo install minikube-linux-amd64 /usr/local/bin/minikube`

## Ver estado del minikube
`minikube status`

## Configuramos el drive de minikube con docker
`minikube config set driver docker`

## Agregar al usuario al grupo docker para poder ejecutar minikube
`sudo usermod -aG docker $USER && newgrp docker`

## Iniciar el minikube con drive docker
`minikube start`

[Más información](https://kubernetes.io/docs/tasks/tools,https://minikube.sigs.k8s.io/docs/drivers/docker)

## Comandos básicos minikube

### Estado del cluster de minikube
`minikube status`

### Iniciar el cluster de minikube
`minikube start`

### Detener el cluster de minikube
`minikube stop`

### Eliminar el cluster de minikube
`minikube delete`

## Lab Minikube
[lab](https://kubernetes.io/es/docs/tutorials/hello-minikube/)

# 1.3. Laboratorio ECS
## AWS ECR
A continuación se describirán los pasos necesarios para insertar una imagen de contenedor en Amazon ECR por primera vez utilizando la CLI de Docker y la AWS CLI.

Para mayor información pueden consultar este [link](https://docs.aws.amazon.com/es_es/AmazonECR/latest/userguide/getting-started-cli.html)

##  Crear Imagen Docker
 
### Instalación Cliente AWS CLI

* Ejecutar el siguinete comando para su instalacion `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`
* Descomprimir `unzip awscliv2.zip`
* Ejecutar el instalador `sudo ./aws/install`

Para mayor información consultar [link](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

### Instalar Docker EC2
* Actualizar paquetes `sudo yum update -y`
* Instalar paquetes de docker `sudo amazon-linux-extras install docker`
* Iniciar servicio `sudo service docker start`
* Agregue usuario `sudo usermod -a -G docker ec2-user`

Para mayor Detalle consulte [link](https://docs.aws.amazon.com/es_es/AmazonECR/latest/userguide/getting-started-cli.html)
### Crear Imagen
* Crear archivo de imagen `touch Dockerfile`
Editar el archivo `vi Dockerfile`

`FROM ubuntu:18.04`

`# Install dependencies`
`RUN apt-get update && \`
`apt-get -y install apache2`

`# Install apache and write hello world message`
`RUN echo 'Hello World!' > /var/www/html/index.html`

`# Configure apache`
`RUN echo '. /etc/apache2/envvars' > /root/run_apache.sh && \`
`echo 'mkdir -p /var/run/apache2' >> /root/run_apache.sh && \`
`echo 'mkdir -p /var/lock/apache2' >> /root/run_apache.sh && \ `
`echo '/usr/sbin/apache2 -D FOREGROUND' >> /root/run_apache.sh && \`
`chmod 755 /root/run_apache.sh``

`EXPOSE 80`

`CMD /root/run_apache.sh`

* Cree la imagen `docker build -t hello-world .`
* Ejecute docker images para comprobar que la imagen se haya creado correctamente.  `docker images --filter reference=hello-world`
* Ejecute la imagen `docker run -t -i -p 80:80 hello-world`
# 1.2 Laboratorio Kubernetes
### 1.3. Crear repositorio ECR

[Video Crear repositorio ECR](https://youtu.be/xm7CsKQpg6Q)

### Subir Imagen Creada

[Video como subir creada](https://youtu.be/QOS5k6V8tWY)

## 1.4. Crear Cluster ECS
### Crear Cluster

[Video Creacion Cluster](https://youtu.be/5yiksM58BRo)

### Crear Task Definition

[Video Creacion Task Definition](https://youtu.be/K4T5oN-Se10)

### Validar

[Video Validacion Creacion tarea](https://youtu.be/LAuB-QUepfI)

## 1.5. Información adicional

[ECS Workshops](https://ecsworkshop.com/)

[EkS Workshops](https://eksworkshop.com/)

[Introduccion a contenedores](https://github.com/iperfex-team/aws-module1/blob/main/dia5/Module%200%20-%20Introduction.pptx)

[Docker](https://github.com/iperfex-team/aws-module1/blob/main/dia5/Module%201%20-%20Introduction%20to%20containers%20and%20Docker.pptx)

[ECR](https://github.com/iperfex-team/aws-module1/blob/main/dia5/Module%202%20-%20Introduction%20to%20Amazon%20ECR.pptx)

[ECS y Fargate](https://github.com/iperfex-team/aws-module1/blob/main/dia5/Module%203%20-%20Introduction%20to%20Amazon%20ECS%20and%20AWS%20Fargate.pptx)

[EKS](https://github.com/iperfex-team/aws-module1/blob/main/dia5/Module%205%20-%20Introduction%20to%20Amazon%20EKS.pptx)
