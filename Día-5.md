#  Día 5

# 1.1. Pre requisitos

A continuación se describirán los pasos necesarios para insertar una imagen de contenedor en Amazon ECR por primera vez utilizando la CLI de Docker y la AWS CLI.

Para mayor información pueden consultar este [link](https://docs.aws.amazon.com/es_es/AmazonECR/latest/userguide/getting-started-cli.html)

## 1.2. Crear Imagen Docker
 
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
