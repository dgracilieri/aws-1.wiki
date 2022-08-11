#  Día 2

## 1.1 Crear Monitoreo Cloudwatch.

### Navegando por Cloudwatch

### Video [introduccion Cloudwatch y Cloudtrail](https://youtu.be/EJ0iSca9-bQ)


### Métricas.

### Métricas standard y detalladas

1.1.1 ### video [Introduccion a metricas standard o basicas](https://youtu.be/YV-gpP9iZa4)

1.1.2 Recomendación para Generar trafico crear una instancia EC2 ( utilizar los template del dia 1 )

1.1.3 yum install stress

1.1.4 stress --cpu 10

1.1.5 Ingresar a Cloudwatch Metric.

1.1.6 Seleccionar Namespace EC2.




### Métricas Custom

1.1.7 Este código utilizaremos para construir una lambda que
    
    `import boto3
 
    def lambda_handler(event, context):
    cloudwatch = boto3.client('cloudwatch')

    country = event['country']
    color = event['color']
    num_purchased = event['num_purchased']

    cloudwatch.put_metric_data(
        MetricData=[
            {
                'MetricName': 'Widgets Purchased',
                'Dimensions': [
                    {
                        'Name': 'Country',
                        'Value': country
                    },
                    {
                        'Name': 'Color',
                        'Value': color
                    }
                ],
                'Unit': 'None',
                'Value': float(num_purchased)
            }
        ],
        Namespace='Tests'
    )

    return {
        'statusCode': 200,
        'body': 'metric published'}`


### [Video metricas Custom](https://youtu.be/xyvFqul16ws)

### [Video implementacion 2](https://youtu.be/anw4ZgvDdQY)

### Alarmas.

###[Video de implementacion](https://youtu.be/mEfeiamGyRA)

### Filtros.

###[Video de implementacion](https://youtu.be/cjM3PgVFTfI)

### Agentes.

1.1.10 Documentacion de [Cloudwatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-EC2-Instance.html)

1.1.11 Template para [Despliegue de instancia EC2](https://github.com/iperfex-team/aws-module1/blob/main/dia1/EC2_ELB.yaml)

1.1.13 [Video implementacion](https://youtu.be/iHtZO2gSn5g)

1.1.14 Comandos de despliegue

###Comandos agent Cloudwatch

##Instalacion Apache

sudo yum install httpd

sudo su 

echo "Hola Mundo" > /var/www/http/index.html

systemctl start httpd

##Instalacion agente cloudwatch

sudo yum install amazon-cloudwatch-agent

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard 

##Iniciar colección de logs

##SSM 

##Nombre del SSM

AmazonCloudWatch-linux

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c ssm:configuration-parameter-store-name -s

##Manual

##Nombre file

mkdir -p /usr/share/collectd/

touch /usr/share/collectd/types.db

/opt/aws/amazon-cloudwatch-agent/bin/config.json

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:configuration-file-path -s

### Log group.

###[Video implementacion](https://youtu.be/houo7sXdKGU)

### Tableros.

###[Video implementacion](https://youtu.be/NoR3tKk18IM)

## 1.2 Crear Cloudtrail.

###[Video de implementacion](https://youtu.be/1uUD0WQO23k)

## 1.3 Crear monitoreo VPC Flow Logs.

###[Video de implementacion](https://youtu.be/JljNeDNZ8Ew)

## 1.4 Información Adicional

[Información adicional de consulta](Monitoring_and_Logging_on_AWS (1).pptx)

[Inmersion Days Cloudwatch](https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/40-monitoring)

[Workshops avanzado observabilidad](https://catalog.workshops.aws/observability/en-US)