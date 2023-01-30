#  Día 1

## 1.1 Crear VPC

### Crear VPC con Asistente.

1.1.1 Iniciando sesión en la consola de Amazon ( web ) abrir la siguiente URL [VPC](https://console.aws.amazon.com/vpc/) o bien en el buscador de recursos de AWS tipear VPC.

1.1.2 Pulsar el botón **Create VPC**

1.1.3 Seleccione **VPC and More**.

1.1.4 Para el caso del laboratorio seleccione **Auto-generate**

1.1.5 Seleccione **No IPv6 CIDR block**

1.1.6 **Tenancy default**.

1.1.7 La sección de customize AZ seleccionamos 2 subnets públicas y 2 subnets privadas.

1.1.8 La sección **Nat Gateways None** dado que este servicio si lo activamos generar costo.

1.1.9 La seccion **VPC endpoints None**

1.1.10 Finalizamos con **Create VPC**

### Crear VPC Manual.

1.1.11 Iniciando sesión en la consola de Amazon ( web ) abrir la siguiente URL [VPC](https://console.aws.amazon.com/vpc/) o bien en el buscador de recursos de AWS tipear VPC.

1.1.12 Pulsar el botón **Create VPC**

1.1.13 Seleccione **VPC only**.

1.1.14 En la sección **Name tag** tipeamos la etiqueta si bien es un valor opcional pero es recomendado por buena práctica colocar un valor que identifique el proyecto.

1.1.15 En la Sección **IPv4 CIDR block** seleccione **IPv4 CIDR manual input** y coloque el direccionamiento de su red.

1.1.16 Seleccione **No IPv6 CIDR block**.

1.1.17 **Tenancy default**.

1.1.18 Finalizamos con **Create VPC**

### Crear usando IaC.

1.1.19 Iniciando sesión en la consola de Amazon ( web ) abrir la siguiente URL [VPC](https://console.aws.amazon.com/cloudformation) o bien en el buscador de recursos de AWS tipear Cloudformation.

1.1.20 Seleccionar Create Stack.

1.1.21 Desde este link descargar el template [VPC](https://github.com/iperfex-team/aws-module1/blob/main/dia1/vpc.yaml)

1.1.22 Seleccionar la opción  **Upload a template file**.

1.1.23 Seleccionar **Next** y colocar el nombre del stack y ambiente, **Next** y por último **Create Stack**.




### Video como [Crear VPC ](https://youtu.be/Fo94oqZ-Mak)

## 1.2 Crear Route Table.

1.2.1 En la opción de **VPC** crear una VPPC Only como se muestra en el video anterior ( es importante que al menos creemos dos subnet para la VPC ).

1.2.2 En la opción **Internet Gateway** seleccionar **Create Internet Gateways** solo debemos indicar el nombre.

1.2.3 Seleccionamos el internet Gateway creado y en acciones seleccionamos **Attach To VPC** seleccionando la VPC recién creada.

1.2.4 Seleccionamos la opción **Route tables** y pulsamos el botón **Create Route table ** solo debemos indicar el nombre.

1.2.5 Pulsamos sobre el ID del RT creado y pulsamos el botón **Edit Routes**

1.2.6 Allí seleccionamos el direccionamiento que vamos a enrutar y le asociamos el internet Gateway creado.

### Video [Crear Route Table](https://youtu.be/PnnbxfWRwQY)

## 1.3 crear EC2.

### Video [Crear instancia EC2 Consola](https://youtu.be/rzD9TnitOpM)

### Video [Crear instancia EC2 IaC](https://youtu.be/-9_-V91KQF8)

### Codigo IaC [Template](https://github.com/iperfex-team/aws-module1/blob/main/dia1/EC2.yaml)
 
## 1.4 Crear Security Group.

### Creado [SG](https://youtu.be/Dl7iCxVungk)

## 1.5 Crear ELB.

1.5.1 Para este ejercicio deberemos desplegar dos instancias EC2 con un servidor apache instalado para lo cual utilizaremos el siguiente template de Cloudformation.

### [Template](https://github.com/iperfex-team/aws-module1/blob/main/dia1/EC2_ELB.yaml)

1.5.2 Desplegar el template como en los puntos anteriores.

1.5.3 Validar que la instancia responda por la ip pública, en caso de no ser así será necesario crear un nuevo grupo de seguridad y asociarlo.

1.5.4 En los recursos **EC2** en la pestaña izquierda en la sección de **Load Balancing** seleccionar **Target Group**

1.5.5 Pulsar el botón **Create Target Group**

1.5.6 Seleccionar **Instances**

1.5.7 En **Target group name** colocar un nombre que lo identifique

1.5.8 En **VPC** en importante seleccionemos la misma VPC en la cual desplegamos nuestras instancias EC2.

1.5.9 En protocolo y puerto dejamos HTTP y puerto 80, las demás opciones por Default y pulsamos **Next**.

1.6.0 Seleccionamos las instancias que estarán en nuestro Target y pulsamos el botón **Incluide as pending Below** y luego pulsamos **Create Target Group**

1.6.1 Volvemos a la sección de **Load Balancing** seleccionar **Load Balancers** y pulsamos el botón **Create Load Balancer** y seleccionamos **Application Load Balancer** y pulsamos **Create**

1.6.2 **Load balancer name** Colocamos un nombre lo que identifique

1.6.3 **Scheme** Seleccionamos **Internet-facing**

1.6.4 **Network mapping** Seleccionamos la VPC y AZ.

1.6.5 **Security groups** Seleccionamos el alguno que tengamos creado o bien podemos crear uno nuevo para el balanceador.

1.6.6 El resto de opciones por Default y pulsamos el botón **Create Load Balancer**

### Creación [ALB](https://youtu.be/jpHPkybAX0E)

### Troubleshooting [ALB 1](https://youtu.be/Dl7iCxVungk)

### Troubleshooting [ALB 2](https://youtu.be/7AKrSf_t2z0)

## 1.6 Crear ASG.

### Creando [ASG 1 ](https://youtu.be/LXJEquZ9fDA)

### Creando [ASG 2 ](https://youtu.be/-lXKU0vC7ew)

### Creando [ASG 3 ](https://youtu.be/Wv_KdqKkKkk)

## 1.7 Crear S3.

### Creando [Bucket S3](https://youtu.be/-2Zt0kDKR7s)

## 1.8 Casos de uso

[Documentacion General](https://github.com/iperfex-team/aws-module1/blob/main/dia1/Module3-Networking-in-AWS%20(1).pptx)

### VPC

[VPC Migraciones](https://www.youtube.com/watch?v=jxvVYRFJCuc)

[Workshops VPC](https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/20-vpc)

### EC2

[Como se apalanco implementar Cloudera en EC2](https://www.youtube.com/watch?v=OspOF5VLEIQ)

[inmersion days EC2](https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/10-ec2)

[Inmersion Days EC2](https://catalog.workshops.aws/general-immersionday/en-US/advanced-modules/compute)

### ELB

[Introduccion ELB](https://www.youtube.com/watch?v=qpHLRc4Qt1E)

[Mejores Practicas ELB ](https://www.youtube.com/watch?v=VIgAT7vjol8)

### ASG

[Inmersion Days ASG](https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/10-ec2/ec2-auto-scaling)

### Introduccion infraestructura

[ Infraestructura ] (https://www.youtube.com/watch?v=oRjgvc31_iw)

[ Redes Basico ] (https://www.youtube.com/watch?v=PrTQaVyew3c)

[ Topologias de redes ] (https://www.youtube.com/watch?v=Y2L_7ewQteI)

[ Redes lan , Wan y Man ] (https://www.youtube.com/watch?v=6C09bIBwWWw)

[ Subneteo ] (https://www.youtube.com/watch?v=LGAMisvrnlw&list=PL-Ml_Z_JW-XvN-lRknroVzL1kKL924dXm)

[ alamcenamiento SAN ] (https://www.youtube.com/watch?v=tWo825XSnVA)

[ Lun ] (https://www.youtube.com/watch?v=i0HoDtM-yIQ)

[ Redes SAN ] (https://www.youtube.com/watch?v=IYiqMkBS3aQ)

[ Raid ] (https://www.youtube.com/watch?v=MZfRxjEGRj4)

[ Linux Basico ] (https://www.youtube.com/watch?v=wUjt1qLs3rU&list=PLG1hKOHdoXktPkbN_sxqr1fLqDle8wnOh)

[ Comandos Basicos ] (https://www.youtube.com/watch?v=0BA4k3jweaE)

[ Bash Basico ] (https://www.youtube.com/watch?v=4_ub6614dwY&t=2s)

[ Power Shell ] (https://www.youtube.com/watch?v=YwGIXXqLDkM&list=PLn98b7UTDjb1h5_LCHXyeJR8nrPeTaSBM)
