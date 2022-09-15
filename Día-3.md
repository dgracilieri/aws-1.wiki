#  Día 3

![Servicio de Seguridad AWS](https://github.com/iperfex-team/aws-module1/blob/main/dia3/aws-security-service.png)

Con AWS, obtendrá el control y la confianza que necesita para administrar su negocio de manera segura con el entorno de computación en la nube más flexible y seguro disponible en la actualidad. Como cliente de AWS, se beneficiará de los centros de datos de AWS y de una red diseñada para proteger su información, identidades, aplicaciones y dispositivos. Con AWS, puede mejorar su capacidad para cumplir con los requisitos básicos de seguridad y cumplimiento, como la localidad, la protección y la confidencialidad de los datos con nuestros servicios y características integrales.

AWS le permite automatizar las tareas de seguridad manuales para que pueda cambiar su enfoque a escalar e innovar su negocio. Además, solo paga por los servicios que utiliza. Todos los clientes se benefician de que AWS sea la única nube comercial cuyas ofertas de servicios y la cadena de suministro asociada han sido examinadas y aceptadas como lo suficientemente seguras para cargas de trabajo que necesitan garantizar alto estándares de seguridad.

## 1.1 IAM

Trabajaremos en la creación de identidades de AWS IAM . AWS IAM Identity incluye usuarios de IAM, grupos de usuarios de IAM y roles de IAM. Además, trabajaremos en la creación de la política de IAM, un objeto en AWS que, cuando se asocia con una identidad o recurso, define sus permisos.


Las actividades para esta práctica serán
* Crear instancias etiquetadas.
* Crear política de IAM para adjuntar al grupo de usuarios de IAM
* Crear grupo de usuarios de IAM cursodia3-group
* Crear usuario de IAM cuyo nombre se cursodia3-usercoloca cursodia3-group

### Creación de instancias

![Roles](https://github.com/iperfex-team/aws-module1/blob/main/dia3/iam_user_roles_group.png)

Aquí debemos crear dos instancias t2.micro para que sean cubiertas por la capa gratuitas o bien utilizar instancias previamente existentes y agregar las etiquetas tal cual la imagen anterior.

### Políticas

Al definir la política para los permisos de AWS, puede crear y editar en el editor visual o JSON. En esta práctica de laboratorio, utilizaremos el método JSON. Describa brevemente el permiso a continuación, esta política permite todas las acciones para EC2 etiquetadas como Env-dev. Además, permite acciones relacionadas con la descripción para todas las instancias de EC2. Pero niega la acción de crear y eliminar etiquetas para evitar que los usuarios modifiquen las etiquetas arbitrariamente. Tenga en cuenta que el efecto de denegación tiene prioridad sobre el efecto de permiso.

###Codigo Politica IAM

`{"Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ec2:*",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "ec2:ResourceTag/Env": "dev"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "ec2:Describe*",
            "Resource": "*"
        },
        {
            "Effect": "Deny",
            "Action": [
                "ec2:DeleteTags",
                "ec2:CreateTags"
            ],
            "Resource": "*"
        }
    ]}`

**Version**: Usaremos la siguiente versión 2012-10-17.

**Statement**: Puede incluir más de una Statement en una política.

**Sid**(opcional): Es opcional el el ID del statement.

**Effect**: Para indicar que la política permite o deniega el acceso. Negar tiene prioridad.

**Principal**: Si crea una política basada en recursos, debe indicar la cuenta, el usuario, el rol o el usuario federado al que le gustaría permitir o denegar el acceso. Si está creando una política de permisos de IAM para asociarla a un usuario o rol, no puede incluir este elemento. El principal está implícito como ese usuario o rol.

**Action**: Una lista de acciones que la política permite o deniega.

**Resource**: Si crea una política de permisos de IAM, debe especificar una lista de recursos a los que se aplican las acciones. Si crea una política basada en recursos, este elemento es opcional. Si no incluye este elemento, el recurso al que se aplica la acción es el recurso al que se adjunta la política.

**Condition Block**(optional): Especificar las circunstancias bajo las cuales la política otorga permiso


### Grupos

* Haga clic en Grupos de usuarios en el lado izquierdo de la consola de IAM y luego haga clic en el botón Crear grupo ubicado en la parte superior de la esquina derecha.

* Escriba dev-group para Nombre del grupo de usuarios y seleccione DevPolicy en Adjuntar políticas de permisos: sección opcional.

### Usuarios

* Haga clic en Usuarios en el lado izquierdo de la página y luego haga clic en el botón Agregar usuarios.

* Escriba dev-user en Nombre de usuario y permite dos tipos de acceso, tanto acceso programático como acceso a la consola de administración de AWS. Y luego, seleccione Contraseña personalizada y escriba la contraseña que desee. Finalmente, desmarque Requerir la función de restablecimiento de contraseña para una acción rápida. En el mundo real, se recomienda activar el restablecimiento de contraseña. Haga clic en Siguiente: botón Permisos.

* Haga clic en el botón Crear usuario para agregar un usuario.

### [Video creacion Politicas , Grupos y Usuarios](https://youtu.be/1J8vYsPTrHg) 



## 1.2 Cifrado.

### Parameter Store.

* Ingresar a la cuenta de AWS y en el buscador de recursos ingresar System Manager.

![PS0](https://github.com/iperfex-team/aws-module1/blob/main/dia3/parameterstore0.png)

* Seleccionar en la pestaña izquierda la opción Parameter Store.

![PS1](https://github.com/iperfex-team/aws-module1/blob/main/dia3/parameterstore1.png)

* Seleccionar el boton de la derecha **Create Parameter**

![PS2](https://github.com/iperfex-team/aws-module1/blob/main/dia3/paramterstore2.png)

## [Video Creación Parameter Store](https://youtu.be/HJFWAEgcJEM)

### Secret Manager.

Los arquitectos de seguridad buscan reducir el acceso a los secretos de texto sin formato por parte de sus equipos de aplicaciones.
 
Los desarrolladores quieren un mecanismo para recuperar secretos de forma segura sin tener que codificar credenciales en su aplicación. 

También quieren asegurarse de que la rotación de secretos no afectará la disponibilidad de la aplicación. Los equipos de cumplimiento quieren mecanismos para monitorear la seguridad de los secretos y alinearse con las mejores prácticas o políticas. 

Finalmente, el SOC quiere mecanismos para responder a acciones no autorizadas o erróneas sobre secretos. En este taller, implementará una aplicación sin servidor de muestra con funciones de AWS Lambda que se conectan a una base de datos de Amazon RDS. Probará la recuperación programática de las credenciales de la base de datos de AWS Secrets Manager e implementará el control de acceso basado en atributos (ABAC) mediante etiquetas. 

Supervisará el estado de cumplimiento de los secretos mediante AWS Config. Posteriormente rotará los secretos dentro de AWS Secrets Manager y probará el acceso a la aplicación. Finalmente, probará los intentos de eliminar la política de recursos de secretos para recuperar secretos en texto sin formato de AWS Secrets Manager. Los asistentes utilizarán la respuesta impulsada por eventos de AWS Event Bridge para implementar flujos de trabajo de respuesta a incidentes que rotarán el secreto, restaurarán la política de recursos, alertarán al SOC y denegarán el acceso al infractor.

## Escenario

Está trabajando en una empresa que se está moviendo hacia el almacenamiento de sus credenciales en AWS Secrets Manager. En lugar de aplicaciones que usan credenciales codificadas, los desarrolladores usarán Secrets Manager para recuperar las credenciales de la base de datos para conectarse a la base de datos.

Asumiremos que los requisitos de seguridad de la organización establecen:

* Todos los secretos deben cifrarse en reposo con claves administradas por el cliente
* Todos los intentos de recuperación o modificación de secretos por parte de usuarios no autorizados deben notificar a los administradores y al SOC.
* Active la automatización de la respuesta a incidentes para rotar el secreto y reducir el perfil de privilegios del usuario no autorizado.

## Arquitectura

![SM0](https://github.com/iperfex-team/aws-module1/blob/main/dia3/secretManagerArq.png)

[Video Creacion Secret Manager](https://youtu.be/kPXUZhJWVuk)

### Cifrado S3.

[Video cifrado S3](https://youtu.be/obmdgTt3gGY)

## 1.3 Redes.

### VPC Endpoint

Los servicios de punto de enlace de la VPC se basan en la tecnología AWS PrivateLink, que simplifica la seguridad de los datos compartidos entre aplicaciones basadas en la nube al eliminar la exposición de los datos a la Internet pública. AWS PrivateLink proporciona conectividad privada entre VPC, servicios de AWS y aplicaciones locales.

Si bien podemos optar por proporcionar conectividad a una aplicación a través de Transit Gateway, puede haber ocasiones en las que deseemos compartir nuestra aplicación con clientes externos.

Algunos escenarios comunes en los que es posible que desee utilizar:

* Aplicación en una VPC que no tiene acceso VPN o TGW a otras VPCS.
* Aplicación en una VPC que tiene direcciones IP superpuestas con la VPC con la que desea compartirla
* Compartir una aplicación con consumidores externos en otras cuentas de AWS (incluso a través de MarketPlace)
* Límite las reglas de firewall para el acceso a una aplicación en las instalaciones utilizando Privatelink como único punto de acceso para todas las VPC en una región
En esta práctica de laboratorio nos centraremos en el caso de uso número 3) anterior.

![vpce](https://github.com/iperfex-team/aws-module1/blob/main/dia3/vpcendpoint.png)

## [Video Creacion VPC Endpoint](https://youtu.be/5g6moSaKbhs)

### VPC Peering

Una interconexión de VPC es una conexión de red entre dos VPC que le permite enrutar el tráfico entre ellas mediante direcciones IPv4 privadas o direcciones IPv6. Las instancias en cualquiera de las VPC pueden comunicarse entre sí como si estuvieran dentro de la misma red. Puede crear una interconexión de VPC entre sus propias VPC o con una VPC en otra cuenta de AWS. Las VPC pueden estar en diferentes regiones (también conocido como interconexión de VPC entre regiones).

¿Por qué tendría que usar la interconexión de VPC si tengo Transit Gateway?

Si bien para la mayoría de los casos de uso, los clientes eligen proporcionar conectividad entre VPC a través de Transit Gateway, puede haber algunos casos en los que la interconexión de VPC sea más adecuada:

Clientes con solo dos, tres o muy pocas VPC y sin planes de ampliarlas.

Múltiples aplicaciones en una VPC que no tienen acceso VPN o TGW a otras VPCS.

La necesidad de ancho de banda adicional para aplicaciones de alto rendimiento. Si bien Transit Gateway proporciona más de 40 Gbps por zona de disponibilidad, el emparejamiento de VPC dentro de las mismas regiones es casi ilimitado, solo limitado por los límites de ancho de banda de los servicios e instancias individuales. es decir, podría tener 100 instancias de i3.8xlarge con 10 Gbps cada una hablando con 100 instancias i3.8xlarge en otra VPC. A través de la interconexión de VPC, podrían ejecutarse casi a una velocidad de línea entre sí. Nota: cada flujo TCP está limitado a 5 Gbps, por lo que para lograr > 5 Gbps necesita tener múltiples flujos entre dos hosts.

En este laboratorio, interconectaremos nuestras VPC NP1 y NP2 y ejecutaremos una prueba rápida entre un par de instancias mediante la interconexión de VPC en lugar de usar Transit Gateway:

![peer](https://github.com/iperfex-team/aws-module1/blob/main/dia3/vpcendpoint.png)

* En la Consola de administración de AWS, elija Servicios y luego seleccione VPC.

* En el menú de la izquierda, desplácese hacia abajo y seleccione Peering Connections. Peering Connections nos permite conectar dos VPC, incluso en otras cuentas de AWS. Nos centraremos en la región local, pero también puede crear interconexión de VPC entre regiones.

* En el panel principal, haga clic en el botón Crear conexión de emparejamiento.

* En la página Crear conexión de emparejamiento: asigne a su conexión una etiqueta de nombre de conexión de emparejamiento, seleccione su VPC NP1-your-stack para VPC (solicitante), mantenga la cuenta y la región en los valores predeterminados y seleccione NP2-your-stack VPC para VPC (aceptador) .

* Verá los rangos de CIDR para cada uno de ellos. La interconexión no tendrá éxito si hay una superposición de CIDR de IP entre las dos VPC.

![peer1](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer-1.png)

* Haga clic en el botón Crear conexión de emparejamiento en la parte inferior de la página.

* Debería obtener una página de éxito, haga clic en Aceptar.

![peer2](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer_2.png)

* En el panel principal, verifique que tenga marcada la casilla junto a la línea de emparejamiento y, en el botón Acciones, seleccione Aceptar solicitud.

![peer3](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer-3.png)

* En el panel principal, la línea de conexión de interconexión ahora debería mostrarse Activa en la columna Estado.

![peer4](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer-4.png)

* Como último paso, debemos configurar el enrutamiento en ambos extremos para que el tráfico destinado a la VPC interconectada se enrute efectivamente a través de la interconexión de VPC.

* Configuración del enrutamiento de VPC: subredes privadas NP1

* En la Consola de administración de AWS, elija Servicios y luego seleccione VPC.

* En el menú de la izquierda, desplácese hacia abajo y seleccione Tablas de rutas. Las tablas de rutas están asociadas con las subredes. En este caso, estamos interesados ​​en las subredes privadas NP1 y la tabla de rutas asociada con esas dos subredes.

* En el panel principal, escriba un filtro NP1 y marque la casilla junto al elemento de línea NP1-Stack_Name-Private Route Table. Asegúrese de seleccionar la tabla de rutas privadas para la VPC NP1

![peer5](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer5.png)

* En el botón Acciones, seleccione Editar rutas. Vamos a agregar una ruta solo a las dos subredes privadas NP2

* En el panel Editar rutas, haga clic en el botón Agregar ruta y agregue la siguiente entrada:

* Destino: 10.17.0.0/16
* Destino: Seleccione Peering Connection y, en la lista desplegable, seleccione la conexión de peering (solo debe ser una en el laboratorio)

* Además, elimine la ruta predeterminada 0.0.0.0/0 para asegurarse de que no usemos Transit Gateway

* Haz clic en Guardar rutas en la parte inferior derecha.

![peer6](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer6.png)

**Configuración del enrutamiento de VPC: subredes privadas NP2**

* En la Consola de administración de AWS, elija Servicios y luego seleccione VPC.

* En el menú de la izquierda, desplácese hacia abajo y seleccione Tablas de rutas. Las tablas de rutas están asociadas con las subredes. En este caso, estamos interesados ​​en las subredes privadas NP2 y la tabla de rutas asociada con esas dos subredes.

* En el panel principal, escriba un filtro NP2 y marque la casilla junto al elemento de línea NP2-Stack_Name-Private Route Table. Asegúrese de seleccionar la tabla de rutas privadas para la VPC NP2

![peer7](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer7.png)

* En el botón Acciones, seleccione Editar rutas. Vamos a agregar una ruta solo a las dos subredes privadas NP1

* En el panel Editar rutas, haga clic en el botón Agregar ruta y agregue la siguiente entrada:

* Destino: 10.16.0.0/16
* Destino: Seleccione Peering Connection y, en la lista desplegable, seleccione la conexión de peering (solo debe ser una en el laboratorio)

* Además, elimine la ruta predeterminada 0.0.0.0/0 para asegurarse de que no usemos Transit Gateway

* Haz clic en Guardar rutas en la parte inferior derecha.

![peer8](https://github.com/iperfex-team/aws-module1/blob/main/dia3/peer8.png)
## 1.4 Route53.

### [Crear Registros](https://youtu.be/iU_rTXimhwQ)

### [Crear ruteo](https://youtu.be/cI__BwOXH5Q)

## 1.5. Información adicional

[Immersion Days IAM](https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/30-iam)

[Politicas de IAM](https://catalog.workshops.aws/iam-policy-types/en-US)

[Evaluacion de Politicas de IAM](https://catalog.us-east-1.prod.workshops.aws/workshops/6dc3124a-6bd4-46eb-b5c4-be438a82ba3d/en-US)

[Workshops VPC Peering](https://catalog.workshops.aws/networking/en-US/intermediate/6-vpc-peering/20-vpc-peering-request)

[Overview de los distintos tipos de firewall de AWS](https://www.youtube.com/watch?v=LEWiheGnfXI&t=3081s)

[VPN Profundización de conceptos](https://www.youtube.com/watch?v=v_JZCZo7D18)