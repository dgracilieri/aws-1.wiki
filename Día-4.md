#  Día 4

## 1.1 Crear RDS.

* Abra la consola de servicio de Amazon RDS. Haga clic en Crear base de datos para iniciar el proceso de configuración.

![rds1](https://github.com/iperfex-team/aws-module1/blob/main/dia4/rds/rds1.png)

* En la sección Elegir un método de creación de base de datos, asegúrese de que la opción Creación estándar esté seleccionada. A continuación, en la sección Opciones del motor, elija el tipo de motor PostgreSQL y la versión PostgreSQL 13.4-R1.

![rds2](https://github.com/iperfex-team/aws-module1/blob/main/dia4/rds/rds2.png)

En la sección Plantillas, seleccione Dev-test o Free tier para entornos de pruebas y desarrollo.

![rds3](https://github.com/iperfex-team/aws-module1/blob/main/dia4/rds/rds3.png)

![rds4](https://github.com/iperfex-team/aws-module1/blob/main/dia4/rds/rds4.png)

[[Pre Requistos Crear RDS](https://youtu.be/LqI06nOfGuQ)]

[[Creación RDS](https://youtu.be/EkgaE87BRm8)]

[[Verificación RDS](https://youtu.be/MhHIGLyUG4w)]

## 1.2 Crear Grupo de parámetros.

Los parámetros de la base de datos especifican cómo se configura la base de datos. Por ejemplo, los parámetros de la base de datos pueden especificar la cantidad de recursos, como la memoria, para asignar a una base de datos. Usted administra la configuración de su base de datos asociando sus instancias de base de datos y clústeres de base de datos Multi-AZ con grupos de parámetros. Amazon RDS define grupos de parámetros con configuraciones predeterminadas.

* En el menú de RDS, haga clic en "Grupos de parámetros" en el panel izquierdo o en la pantalla principal de RDS.

![pg1](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg1.png)

* Seleccione el grupo de parámetros 'custom-pg' que acaba de crear usando la casilla de verificación. Vaya a 'acciones de grupo de parámetros' y seleccione 'Editar'.

![pg2](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg2.png)

* En el cuadro de búsqueda de parámetros de filtro, escriba "log_connections".
 
![pg3](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg3.png)

* Haga clic en el menú desplegable de la columna Valores (si es necesario, puede marcar la casilla de la izquierda para activar el menú desplegable Valores).

![pg4](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg4.png)

* Cambie el valor a 1 y haga clic en "Guardar cambios".

![pg5](https://github.com/iperfex-team/aws-module1/blob/main/dia4/PG5.png)

* Borre el cuadro de búsqueda e ingrese "log_min_duration_statement".

![pg6](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg6.png)

* En el cuadro Valores, ingrese 4000.

![pg7](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg7.png)

* Haz clic en Guardar cambios. Tenga en cuenta que si recibe un mensaje de error como "Error al guardar: este grupo de parámetros no se puede modificar porque actualmente se está aplicando a la instancia de base de datos pglab", espere unos minutos y vuelva a intentar la acción de guardar.

![pg9](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg8.png)


* Haga clic en la casilla de verificación del nuevo grupo de parámetros y, en el menú desplegable "Acciones del grupo de parámetros", elija "Comparar". Tenga en cuenta que es posible que deba hacer clic en el grupo de parámetros para volver a la pantalla principal y realizar la comparación.

![pg10](https://github.com/iperfex-team/aws-module1/blob/main/dia4/pg9.png)




## 1.3 Backup.

### Crear backup.

## Backup automático

* Se realiza una copia de seguridad completa de la base de datos inmediatamente después de la creación de la base de datos. Abra la consola de Amazon RDS. Haga clic en el nombre de la instancia que especificó para revelar sus detalles. Luego seleccione la pestaña Mantenimiento y copias de seguridad.

![bkp1](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/backup3.png)

Desplácese hacia abajo hasta la sección de copia de seguridad automatizada y revise los detalles. Tenga en cuenta la ventana de copia de seguridad de la base de datos y el tiempo de restauración más reciente posible. Mire las instantáneas disponibles para la base de datos. También aparece una instantánea automatizada de esa copia de seguridad inicial de la base de datos.

![bkp2](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/backup2.png)

## Modificar Backups

A continuación, cambiaremos la ventana de copia de seguridad a las 5 a. m. (EDT) y estableceremos la retención de la copia de seguridad en 3 días. En la parte superior derecha de la pantalla de detalles de la base de datos, elija el botón Modificar

![bkp3](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/modify0.png)

En la página Instancia de base de datos de Modify, desplácese hacia abajo hasta la sección de copia de seguridad que se encuentra en la sección "Configuración adicional". Con el menú desplegable, cambie el período de retención de la copia de seguridad a 3 días. El período de retención máximo para las copias de seguridad automáticas es de 35 días. Las instantáneas manuales se pueden conservar de forma indefinida. Actualice la ventana de copia de seguridad para que se realice a las 5 a. m. en su zona horaria. Tenga en cuenta que la entrada de la ventana está en UTC, así que planifique en consecuencia

![bkp4](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/manualbackup1.png)

Una vez que haya realizado los cambios apropiados, haga clic en el botón continuar. Confirme las modificaciones en la siguiente pantalla y elija la opción Aplicar inmediatamente. Haga clic en Modificar instancia de base de datos

![bkp5](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/modify.png)

## Manual Snapshots

Además de las copias de seguridad automatizadas de bases de datos, a menudo desea realizar una copia de seguridad explícita de la base de datos, justo antes de una versión importante del software, o para actualizar su entorno de ensayo. Con AWS RDS, estas copias de seguridad se denominan instantáneas manuales. RDS crea una instantánea del volumen de almacenamiento de su instancia de base de datos, haciendo una copia de seguridad de toda la instancia de base de datos y no solo de las bases de datos individuales. Se almacenan en Amazon S3 pero no están en un depósito accesible para el cliente. Con su instancia seleccionada de la lista de bases de datos. Seleccione Acciones -> Tomar instantánea

![bkp6](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/snap.png)

En la pantalla Tomar instantánea de base de datos, ingrese un nombre para su instantánea (por ejemplo, manual-snapshot-rds-pg-labs) y haga clic en Tomar instantánea

![bkp7](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/snap1.png)

A medida que se crea la instantánea, accederá a la página Instantáneas en la consola de AWS RDS. Vayamos a la lista de bases de datos y echemos un vistazo al estado de la instancia. Debería ver su copia de seguridad.

![bkp8](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/manualbackup.png)

## Restore Snapshot

Las copias de seguridad de la base de datos tienen muy poco valor a menos que se puedan usar para restaurar la base de datos. En esta sección, tomaremos la instantánea manual recién creada y restauraremos la base de datos PosgreSQL. Seleccione la instantánea que creó en la sección anterior de la lista y seleccione Acciones -> Restaurar instantánea

![bkp9](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/restore.png)

Complete la página Restaurar instancia de base de datos utilizando los valores predeterminados, excepto el Identificador de instancia de base de datos, donde puede ingresar rds-pg-labs-restore-manual-snapshot , Seleccione db.m6g.large como tipo de instancia y luego seleccione Restaurar instancia de base de datos en la parte inferior de la forma.

![bkp10](https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/restore1.png)

A medida que se inicia la restauración, se le lleva a la lista de bases de datos. Puede monitorear el estado de la restauración y actualizar la lista hasta que el estado de la base de datos restaurada sea Disponible.

[https://github.com/iperfex-team/aws-module1/blob/main/dia4/backup/retore1.png](bkp11)

## 1.4 Monitoreo.
## CloudWatch Logs y Alertas

Cuando creó su base de datos en el primer laboratorio, seleccionó publicar registros en CloudWatch. Tanto la base de datos como los registros de actualización se pueden encontrar en un grupo de registros de CloudWatch asociado con su base de datos.

Abra CloudWatch Logs, ingrese /aws/rds en el cuadro de filtro y presione enter. Seleccione el grupo asociado con su base de datos rds-pg-labs y eche un vistazo al flujo de registro.

### Crear una Alarma
* Volver a la lista de bases de datos Haga clic en la base de datos para ir a la página de detalles. La página de detalles de la base de datos tiene varias pestañas que puede consultar.

![bkp11](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm1.png)

* Ahora vaya a la pestaña Registro y eventos y haga clic en el botón Crear alarma.

![bkp12](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm2.png)

* Cree una nueva alarma como se muestra a continuación. Asegúrese de seleccionar "Enviar notificaciones a una nueva dirección de correo electrónico", defina un nombre de tema e ingrese su dirección de correo electrónico. Asegúrese de seleccionar Uso de CPU, umbral del 15 % y 1 período de evaluación de 1 minuto. Luego haga clic en Crear alarma.

![bkp13](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm3.png)


## Revisión del rendimiento

Ahora que tenemos una carga de trabajo ejecutándose en nuestra base de datos PostgreSQL de AWS RDS, podemos echar un vistazo a las métricas y los paneles disponibles en CloudWatch y profundizar más con Performance Insights. En RDS Console, vaya a la página de detalles de la instancia de la base de datos para su base de datos. Para ver las métricas de CloudWatch, haga clic en la pestaña Supervisión. Explora varios gráficos. (Si acaba de iniciar el comando pgbench, es posible que deba hacer clic en el ícono Actualizar después de aproximadamente 30 segundos para comenzar a ver la actividad).

![bkp14](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm4.png)

Puede hacer clic en el área del gráfico de un gráfico individual para mostrar el gráfico en pantalla completa y obtener acceso a diferentes personalizaciones del gráfico.

![bkp15](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm5.png)

Para ver las métricas de monitoreo mejoradas, haga clic en el botón Monitoreo en el lado derecho de la pantalla y seleccione Monitoreo mejorado y explore varios gráficos.

![bkp16](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm6.png)

Ahora busque el enlace Performance Insights en la consola de RDS. Haga clic con el botón derecho en el enlace y abra Performance Insights en una nueva pestaña del navegador.

![bkp17](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm7.png)

Seleccione su instancia de base de datos y notará que la carga se genera en su instancia de RDS

![bkp18](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm8.png)

Explore diferentes esperas en Performance Insights

![bkp19](https://github.com/iperfex-team/aws-module1/blob/main/dia4/monitoreo/alarm9.png)

## 1.5. Información Adicional

[Inmmersion Days RDS](https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/50-rds)

[Inmmersion Days Aurora](https://catalog.workshops.aws/general-immersionday/en-US/advanced-modules/database)

[Grupo de parametros](https://github.com/iperfex-team/aws-module1/blob/main/dia4/Parameter%20Groups.pptx)

[Seguridad en RDS](https://github.com/iperfex-team/aws-module1/blob/main/dia4/PostgreSQL%20Security.pptx)

[Copias de seguridad](https://github.com/iperfex-team/aws-module1/blob/main/dia4/RDS-PG%20-BackupRestore.pptx)

[Optimizacion ](https://github.com/iperfex-team/aws-module1/blob/main/dia4/Scaling%20and%20Optimization.pptx)

[Monitoreo](https://github.com/iperfex-team/aws-module1/blob/main/dia4/Monitoring%20and%20Performance.pptx)

[HA RDS](https://github.com/iperfex-team/aws-module1/blob/main/dia4/High%20Availability.pptx)

[Historia DB](https://github.com/iperfex-team/aws-module1/blob/main/dia4/History%20and%20How%20it%20Works%20DDB.pptx)

[NO SQL](https://github.com/iperfex-team/aws-module1/blob/main/dia4/NoSQL%20Designs%20DDB.pptx)

[Fundamentos Aurora](https://github.com/iperfex-team/aws-module1/blob/main/dia4/aurora_part1-2_intro_fundamentals.pptx)

[Mejores Prácticas en Aurora](https://github.com/iperfex-team/aws-module1/blob/main/dia4/Aurora%20Best%20Practices%20PPT.pptx)

[Seguridad en Aurora](https://github.com/iperfex-team/aws-module1/blob/main/dia4/aurora_part3_hadr.pptx)

[Monitoreo](https://github.com/iperfex-team/aws-module1/blob/main/dia4/aurora_part4_mgmt_monitor.pptx)

[Optimizacion en Aurora](https://github.com/iperfex-team/aws-module1/blob/main/dia4/aurora_part6_performance.pptx)