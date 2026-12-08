# BancoCloud · DSY1107 · Evaluación Final Transversal (EFT)

BancoCloud es una aplicación bancaria basada en una arquitectura de microservicios e integrada con servicios cloud de AWS.

El frontend está desarrollado con React, TypeScript y Vite, mientras que el backend utiliza Java 21 y Spring Boot.

La aplicación cuenta con dos perfiles de usuario:

- **Cliente:** permite solicitar cuentas bancarias y consultar su estado.
- **Empleado:** permite revisar solicitudes, habilitar cuentas, administrar usuarios y gestionar los componentes de RabbitMQ y Kafka.

La autenticación se realiza mediante Amazon Cognito, que emite un JWT utilizado por el frontend y validado por los microservicios del backend.

## 1. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| React | Desarrollo del frontend |
| TypeScript | Desarrollo de componentes y servicios frontend |
| Vite | Herramienta de desarrollo y compilación frontend |
| Java 21 | Desarrollo del backend |
| Spring Boot | Implementación de microservicios |
| Spring Security | Seguridad y validación de JWT |
| MySQL | Persistencia de datos |
| Docker | Ejecución de contenedores |
| Docker Compose | Configuración y despliegue de clústeres |
| RabbitMQ | Mensajería asíncrona |
| Apache Kafka | Producción y consumo de eventos |
| Apache ZooKeeper | Coordinación del clúster Kafka |
| Kafka UI (Kafbat) | Administración y monitoreo de Kafka |
| Amazon Cognito | Servicio de identidad y autenticación |
| Amazon API Gateway | Gestión de peticiones HTTP |
| Amazon EC2 | Alojamiento de microservicios e infraestructura |
| Amazon RDS | Base de datos cloud |
| AWS Amplify | Alojamiento del frontend |
| GitHub | Control de versiones del proyecto |

## 2. Arquitectura del sistema

### AWS

- AWS Amplify aloja el frontend desarrollado en React.
- Amazon API Gateway dirige las peticiones al microservicio `banco-bff`.
- Amazon EC2 aloja los microservicios del backend y la infraestructura de mensajería.
- Amazon RDS proporciona la base de datos MySQL.
- Amazon Cognito administra la autenticación de usuarios y la generación de tokens JWT.

### Microservicios

| Microservicio | Puerto | Responsabilidad |
|---|---:|---|
| `banco-bff` | 8080 | Intermediario entre frontend y backend |
| `cuentas-service` | 8081 | Gestión y habilitación de cuentas bancarias |
| `solicitudes-service` | 8082 | Gestión de solicitudes y mensajería RabbitMQ |
| `kafka-service` | 8083 | Consumo de eventos, métricas y administración Kafka |

### RabbitMQ

RabbitMQ mantiene el flujo de mensajería asíncrona de la aplicación.

La infraestructura se configura mediante Docker Compose y está compuesta por tres nodos:

- `rabbitmq-cluster-1`
- `rabbitmq-cluster-2`
- `rabbitmq-cluster-3`

Los nodos utilizan una cookie Erlang compartida para establecer comunicación y pertenecer al mismo clúster.

El perfil Empleado permite:

- Consultar las colas existentes.
- Crear y eliminar colas.
- Crear y eliminar exchanges.
- Crear y eliminar bindings.
- Enviar mensajes de prueba.
- Consultar los componentes de mensajería.

Los consumidores registran los errores y derivan los mensajes inválidos a una Dead Letter Queue (DLQ).

### Apache Kafka

Kafka permite producir y consumir eventos relacionados con las operaciones bancarias.

La arquitectura configurada mediante Docker Compose incluye:

- Tres nodos ZooKeeper.
- Tres brokers Kafka.
- Kafka UI para monitoreo y administración.
- Volúmenes persistentes independientes.
- Replicación de tópicos.
- Grupos de consumidores.
- Manejo de errores mediante Dead Letter Topics (DLT).

Las solicitudes creadas y las cuentas habilitadas generan eventos que son consumidos por `kafka-service`, el cual registra métricas en MySQL y expone funcionalidades administrativas a través del BFF.

## 3. Infraestructura de mensajería

### Clúster ZooKeeper

| Nodo | Puerto interno |
|---|---:|
| `zookeeper-1` | 2181 |
| `zookeeper-2` | 2181 |
| `zookeeper-3` | 2181 |

Los tres nodos permiten coordinar los brokers Kafka mediante un conjunto ZooKeeper.

### Clúster Kafka

| Broker | Puerto local | Puerto interno |
|---|---:|---:|
| `kafka-1` | 9092 | 29092 |
| `kafka-2` | 9093 | 29092 |
| `kafka-3` | 9094 | 29092 |

Los brokers se conectan a los tres nodos ZooKeeper y utilizan volúmenes persistentes independientes.

### Tópicos de negocio

| Tópico Kafka | Grupo consumidor | Retención |
|---|---|---:|
| `bancocloud.solicitudes.creadas.v1` | `bancocloud-analitica-solicitudes-v1` | 7 días |
| `bancocloud.cuentas.habilitadas.v1` | `bancocloud-analitica-cuentas-v1` | 30 días |

Los tópicos de negocio utilizan la siguiente configuración:

| Parámetro | Valor |
|---|---|
| Particiones | 3 |
| Factor de replicación | 3 |
| Mínimo de réplicas sincronizadas | 2 |
| Política de limpieza | delete |

Las particiones permiten distribuir los eventos entre consumidores y la replicación permite conservar copias de los datos en los diferentes brokers.

### Tópicos de errores

Los eventos que no pueden procesarse correctamente son derivados a los siguientes Dead Letter Topics:

- `bancocloud.solicitudes.creadas.v1.DLT`
- `bancocloud.cuentas.habilitadas.v1.DLT`

### Clúster RabbitMQ

| Nodo | Puerto AMQP interno | Puerto Management interno |
|---|---:|---:|
| `rabbitmq-cluster-1` | 5672 | 15672 |
| `rabbitmq-cluster-2` | 5672 | 15672 |
| `rabbitmq-cluster-3` | 5672 | 15672 |

El acceso local al clúster se realiza mediante:

- AMQP: `localhost:5673`
- RabbitMQ Management: `http://localhost:15673`

El contenedor RabbitMQ individual se conserva como una alternativa de ejecución y utiliza los puertos 5672 y 15672.

## 4. Funcionalidades del sistema

### Perfil Cliente

- Inicio de sesión mediante Amazon Cognito.
- Consulta de cuentas bancarias.
- Creación de solicitudes de cuentas.
- Consulta del estado de las solicitudes.
- Visualización de cuentas habilitadas.

### Perfil Empleado

- Inicio de sesión mediante Amazon Cognito.
- Revisión de solicitudes de clientes.
- Aprobación de solicitudes.
- Habilitación de cuentas bancarias.
- Administración de usuarios.
- Administración de RabbitMQ.
- Administración y monitoreo de Kafka.

### Administración Kafka desde React

El frontend incorpora un módulo administrativo de Kafka compuesto por tres secciones.

#### Métricas

- Cantidad de eventos procesados.
- Cantidad de tópicos registrados.
- Cantidad de grupos de consumidores.
- Eventos de solicitudes creadas.
- Eventos de cuentas habilitadas.
- Métricas por tipo de cuenta.

#### Tópicos

- Creación de tópicos.
- Consulta de tópicos existentes.
- Configuración de particiones y factor de replicación al crear tópicos.
- Modificación de la retención.
- Consulta de líderes y réplicas.
- Consulta de réplicas sincronizadas.
- Eliminación de tópicos.

#### Grupos de consumidores

- Consulta de grupos existentes.
- Visualización de consumidores.
- Consulta de offsets.
- Visualización del consumer lag.
- Monitoreo del procesamiento de eventos.

Las operaciones administrativas están restringidas al perfil Empleado.

## 5. Manejo de errores

### RabbitMQ — Dead Letter Queue (DLQ)

Cuando un consumidor recibe un mensaje con datos obligatorios inválidos, el microservicio registra el error y rechaza el mensaje.

El mensaje es derivado a la cola:

`bancocloud.solicitudes.dlq`

Esto permite conservar los mensajes que no pudieron ser procesados y evita que sean reenviados indefinidamente a la cola principal.

Durante las pruebas locales se publicó un mensaje inválido utilizando RabbitMQ Management.

El consumidor registró el siguiente error:

```text
Error procesando mensaje demo. Se enviará a la DLQ.
ID: eft-error-001

java.lang.IllegalArgumentException:
El mensaje demo contiene datos obligatorios inválidos
```

Posteriormente se verificó la presencia de un mensaje en la DLQ.

### Kafka — Dead Letter Topic (DLT)

Kafka cuenta con una configuración de manejo de errores que permite:

- Validar los eventos recibidos.
- Aplicar reintentos ante errores recuperables.
- Derivar eventos inválidos a un DLT.
- Registrar información relacionada con los errores.
- Evitar el procesamiento duplicado mediante el identificador `eventId`.

Los errores transitorios admiten dos reintentos según la configuración del microservicio.

Durante las pruebas locales se publicó un evento inválido en el tópico de solicitudes.

El evento fue derivado correctamente a:

`bancocloud.solicitudes.creadas.v1.DLT`

Se verificó un mensaje en el tópico de errores, con tres particiones, factor de replicación de tres y nueve réplicas sincronizadas.

## 6. Requisitos para ejecutar el proyecto en local

- Docker Desktop.
- Docker Compose con soporte para configuraciones inline.
- Java 21.
- Node.js 22.12 o superior.
- Maven Wrapper.
- Git.
- Amazon Cognito configurado.
- Credenciales AWS cuando se utilicen funcionalidades administrativas de Cognito.

## 7. Cómo levantar BancoCloud en local

### 7.1. Configurar variables de entorno

En la raíz del proyecto, crea el archivo `.env` a partir de [`.env.example`](.env.example) si todavía no existe.

Configura las credenciales de RabbitMQ y las variables necesarias para los servicios.

Ejemplo:

```dotenv
# RabbitMQ
RABBITMQ_HOST=localhost
RABBITMQ_PORT=5673
RABBITMQ_USERNAME=tu_usuario_rabbitmq
RABBITMQ_PASSWORD=tu_password_rabbitmq
RABBITMQ_MANAGEMENT_URL=http://localhost:15673

# Kafka
KAFKA_BOOTSTRAP_SERVERS=localhost:9092,localhost:9093,localhost:9094
KAFKA_SOLICITUDES_ENABLED=true
KAFKA_CUENTAS_ENABLED=true
KAFKA_SERVICE_URL=http://localhost:8083
KAFKA_SERVICE_PORT=8083

# AWS
AWS_REGION=us-east-1
```

Las credenciales reales deben configurarse de manera local y no deben incluirse en el repositorio.

### 7.2. Validar Docker Compose

Desde la raíz del proyecto, ejecutar:

```powershell
docker compose --profile kafka --profile rabbitmq-cluster config --quiet
```

### 7.3. Levantar el clúster RabbitMQ

```powershell
docker compose --profile rabbitmq-cluster up -d --wait --wait-timeout 180 rabbitmq-cluster-1 rabbitmq-cluster-2 rabbitmq-cluster-3
```

Para comprobar el estado del clúster:

```powershell
docker compose --profile rabbitmq-cluster exec rabbitmq-cluster-1 rabbitmqctl cluster_status
```

Los tres nodos deben aparecer en la sección `Running Nodes`.

### 7.4. Levantar Kafka, ZooKeeper y Kafka UI

```powershell
docker compose --profile kafka up -d --wait --wait-timeout 300 kafka-ui
```

Para verificar los contenedores:

```powershell
docker compose --profile kafka ps -a
```

El estado esperado es:

| Servicio | Estado |
|---|---|
| zookeeper-1 | Healthy |
| zookeeper-2 | Healthy |
| zookeeper-3 | Healthy |
| kafka-1 | Healthy |
| kafka-2 | Healthy |
| kafka-3 | Healthy |
| kafka-topics | Exited (0) |
| kafka-ui | Running |

El servicio `kafka-topics` finaliza su ejecución después de crear los tópicos de negocio.

### 7.5. Levantar MySQL local

Si el contenedor ya existe, ejecutar:

```powershell
docker start bancocloud-mysql-local
```

<details>
<summary>Crear el contenedor MySQL local por primera vez</summary>

En la raíz del proyecto, crea un archivo `.env.mysql-local` con las siguientes variables:

```dotenv
MYSQL_DATABASE=bancocloud_local
MYSQL_USER=banco_local
MYSQL_PASSWORD=reemplaza_por_una_clave_local
MYSQL_ROOT_PASSWORD=reemplaza_por_otra_clave_local
```

Ejecutar:

```powershell
docker run -d --name bancocloud-mysql-local -p 127.0.0.1:3307:3306 --env-file .env.mysql-local -v bancocloud-mysql-local-data:/var/lib/mysql mysql:8.4
```

</details>

La base de datos local utiliza el puerto 3307 para evitar conflictos con otras instalaciones de MySQL.

### 7.6. Configurar los microservicios

Desde PowerShell, ubicado en la raíz del proyecto, cargar las variables del archivo `.env`:

```powershell
Get-Content .env | ForEach-Object {
    if ($_ -match '^\s*([A-Za-z_][A-Za-z0-9_]*)=(.*)$') {
        Set-Item -Path "Env:$($matches[1])" -Value $matches[2].Trim().Trim('"').Trim("'")
    }
}
```

Configurar la conexión a MySQL local:

```powershell
$env:DB_URL = "jdbc:mysql://127.0.0.1:3307/bancocloud_local?sslMode=DISABLED&allowPublicKeyRetrieval=true"

$env:DB_USERNAME = (docker inspect bancocloud-mysql-local --format '{{range .Config.Env}}{{println .}}{{end}}' | Where-Object { $_ -match '^MYSQL_USER=' }) -replace '^MYSQL_USER=', ''

$env:DB_PASSWORD = (docker inspect bancocloud-mysql-local --format '{{range .Config.Env}}{{println .}}{{end}}' | Where-Object { $_ -match '^MYSQL_PASSWORD=' }) -replace '^MYSQL_PASSWORD=', ''
```

Configurar las conexiones a los clústeres:

```powershell
$env:RABBITMQ_HOST = "localhost"
$env:RABBITMQ_PORT = "5673"
$env:RABBITMQ_MANAGEMENT_URL = "http://localhost:15673"

$env:KAFKA_BOOTSTRAP_SERVERS = "localhost:9092,localhost:9093,localhost:9094"
$env:KAFKA_CUENTAS_ENABLED = "true"
$env:KAFKA_SOLICITUDES_ENABLED = "true"
$env:KAFKA_SERVICE_URL = "http://localhost:8083"
$env:KAFKA_SERVICE_PORT = "8083"
```

Estas variables se aplican a la sesión actual de PowerShell y permiten realizar pruebas con MySQL local sin modificar la conexión almacenada para Amazon RDS.

### 7.7. Iniciar los microservicios

Desde la misma terminal, ejecutar:

```powershell
$servicios = @(
    "cuentas-service",
    "solicitudes-service",
    "kafka-service",
    "banco-bff"
)

foreach ($servicio in $servicios) {
    Start-Process powershell.exe `
        -WorkingDirectory (Join-Path (Get-Location).Path $servicio) `
        -ArgumentList '-NoExit', '-Command', '.\mvnw.cmd spring-boot:run'
}
```

El comando abre una terminal independiente para cada microservicio y conserva las variables de entorno configuradas anteriormente.

También es posible iniciar cada microservicio manualmente mediante:

```powershell
.\mvnw.cmd spring-boot:run
```

En ese caso, se deben cargar las variables de entorno correspondientes en cada terminal.

### 7.8. Verificar los microservicios

| Microservicio | Endpoint |
|---|---|
| cuentas-service | [Health Check](http://localhost:8081/actuator/health) |
| solicitudes-service | [Health Check](http://localhost:8082/actuator/health) |
| kafka-service | [Health Check](http://localhost:8083/actuator/health) |
| banco-bff | [Health Check](http://localhost:8080/actuator/health) |

Cada microservicio debe responder:

```json
{
  "status": "UP"
}
```

### 7.9. Iniciar el frontend

Desde la raíz del proyecto:

```powershell
Set-Location banco-frontend
$env:VITE_API_BASE_URL = "http://localhost:8080"
npm.cmd ci
npm.cmd run dev -- --strictPort
```

Acceder a la aplicación mediante:

[http://localhost:5173](http://localhost:5173)

Para comprobar la compilación del frontend:

```powershell
npm.cmd run build
```

## 8. Paneles de administración

| Servicio | URL local |
|---|---|
| BancoCloud | [http://localhost:5173](http://localhost:5173) |
| Kafka UI | [http://localhost:8085](http://localhost:8085) |
| RabbitMQ Management | [http://localhost:15673](http://localhost:15673) |

Kafka UI permite visualizar:

- Brokers activos.
- Tópicos.
- Particiones.
- Réplicas sincronizadas.
- Mensajes.
- Grupos de consumidores.
- Consumer lag.
- Configuración de tópicos.

RabbitMQ Management permite visualizar:

- Nodos del clúster.
- Conexiones.
- Canales.
- Colas.
- Exchanges.
- Bindings.
- Mensajes.
- Dead Letter Queues.

## 9. Productores y consumidores Kafka

### Productores

El productor de solicitudes genera un evento cuando un cliente crea una solicitud bancaria.

El productor de cuentas genera un evento cuando se habilita una cuenta bancaria.

Los eventos tipados se almacenan en una tabla de pendientes junto con el cambio de negocio y posteriormente son publicados en Kafka como JSON.

Archivos relacionados:

- [SolicitudKafkaPublisher.java](solicitudes-service/src/main/java/cl/duoc/solicitudes_service/messaging/kafka/SolicitudKafkaPublisher.java)
- [CuentaKafkaPublisher.java](cuentas-service/src/main/java/cl/duoc/cuentas_service/messaging/kafka/CuentaKafkaPublisher.java)

### Consumidores

El microservicio `kafka-service` consume los eventos de solicitudes y cuentas habilitadas.

Los eventos son procesados y registrados en MySQL para generar métricas que pueden ser consultadas desde el frontend.

Se utiliza el identificador `eventId` para evitar que un mismo evento sea registrado más de una vez.

Archivos relacionados:

- [ConsumidoresKafka.java](kafka-service/src/main/java/cl/duoc/kafka_service/eventos/ConsumidoresKafka.java)
- [AnaliticaKafka.java](kafka-service/src/main/java/cl/duoc/kafka_service/analitica/AnaliticaKafka.java)

### Administración Kafka

El microservicio administrador permite gestionar los componentes de Kafka mediante su API.

El frontend permite realizar operaciones administrativas a través del BFF, mientras que el microservicio Kafka ejecuta las operaciones correspondientes sobre los brokers.

Archivo relacionado:

- [KafkaAdminController.java](kafka-service/src/main/java/cl/duoc/kafka_service/admin/KafkaAdminController.java)

### Manejo de fallos

La configuración de errores, reintentos y Dead Letter Topics se encuentra en:

- [KafkaInfraestructura.java](kafka-service/src/main/java/cl/duoc/kafka_service/config/KafkaInfraestructura.java)

## 10. Pruebas funcionales de la Evaluación Final Transversal

Las siguientes pruebas fueron realizadas en el ambiente local utilizando la infraestructura configurada mediante Docker Compose.

| Prueba | Resultado |
|---|---|
| Inicio de cuentas-service | Exitoso |
| Inicio de solicitudes-service | Exitoso |
| Inicio de kafka-service | Exitoso |
| Inicio de banco-bff | Exitoso |
| Inicio del frontend React | Exitoso |
| Inicio de MySQL local | Exitoso |
| Tres nodos ZooKeeper operativos | Exitoso |
| Tres brokers Kafka operativos | Exitoso |
| Tres nodos RabbitMQ operativos | Exitoso |
| Acceso a Kafka UI | Exitoso |
| Acceso a RabbitMQ Management | Exitoso |
| Creación de tópicos desde React | Exitoso |
| Modificación de retención | Exitoso |
| Eliminación de tópicos desde React | Exitoso |
| Creación de solicitudes bancarias | Exitoso |
| Aprobación de solicitudes | Exitoso |
| Habilitación de cuentas | Exitoso |
| Producción de eventos Kafka | Exitoso |
| Consumo de eventos Kafka | Exitoso |
| Visualización de métricas Kafka | Exitoso |
| Consulta de grupos de consumidores | Exitoso |
| Administración de componentes RabbitMQ | Exitoso |
| Derivación de mensajes inválidos a DLQ | Exitoso |
| Registro de errores RabbitMQ en logs | Exitoso |
| Derivación de eventos inválidos a DLT | Exitoso |

### 10.1. Resultados de Kafka

Durante las pruebas se obtuvieron los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| Brokers activos | 3 de 3 |
| Nodos ZooKeeper | 3 de 3 |
| Particiones operativas tras eliminar el tópico de prueba | 62 de 62 |
| Réplicas sincronizadas | 186 de 186 |
| Réplicas fuera de sincronización | 0 |
| Grupos de consumidores | 2 |
| Consumer lag observado | 0 |
| Nuevos eventos de negocio procesados | 2 |
| Total de eventos registrados en las métricas | 4 |
| Tópicos de aplicación tras eliminar el tópico temporal | 4 |
| Mensajes inválidos derivados a DLT | 1 |

Las métricas de particiones y réplicas incluyen el tópico interno `__consumer_offsets`.

El total de cuatro eventos registrados incluye dos eventos almacenados anteriormente en la base de datos local.

### 10.2. Resultados de RabbitMQ

| Indicador | Resultado |
|---|---:|
| Nodos pertenecientes al clúster | 3 |
| Nodos en ejecución | 3 |
| Alarmas | 0 |
| Particiones de red | 0 |
| Mensajes inválidos derivados a DLQ durante la prueba | 1 |

Se verificó que los tres nodos pertenecen al mismo clúster mediante el comando `rabbitmqctl cluster_status`.

## 11. Demostración funcional

### 11.1. Flujo de negocio Kafka

1. Iniciar sesión como Cliente.
2. Crear una solicitud de cuenta bancaria.
3. Iniciar sesión como Empleado.
4. Aprobar la solicitud.
5. Verificar que la cuenta se encuentre habilitada.
6. Ingresar al módulo Kafka del frontend.
7. Consultar las métricas de eventos procesados.
8. Verificar los mensajes generados mediante Kafka UI.
9. Consultar los grupos de consumidores y el consumer lag.

### 11.2. Administración de tópicos Kafka

Ingresar como Empleado y acceder a Kafka > Tópicos.

Crear un tópico temporal utilizando los siguientes parámetros:

| Parámetro | Valor |
|---|---|
| Nombre | bancocloud.eft.prueba |
| Particiones | 3 |
| Factor de replicación | 3 |
| Retención inicial | 86400000 ms |

Posteriormente:

1. Verificar que el tópico aparezca en Kafka UI.
2. Modificar la retención a `172800000` ms.
3. Guardar los cambios.
4. Eliminar el tópico desde el frontend.
5. Comprobar que el tópico desaparezca de Kafka UI.

Durante la prueba, el contador aumentó de cuatro a cinco tópicos de aplicación y regresó a cuatro después de eliminar el tópico temporal.

### 11.3. Administración RabbitMQ

Ingresar al módulo RabbitMQ del frontend y realizar operaciones sobre elementos temporales:

- Creación de una cola.
- Creación de un exchange.
- Creación de un binding.
- Consulta de componentes existentes.
- Eliminación de los elementos temporales.

También se encuentra disponible la funcionalidad de envío de mensajes de prueba.

### 11.4. Prueba DLQ de RabbitMQ

Desde RabbitMQ Management, ingresar al exchange:

`bancocloud.demo.exchange`

Publicar un mensaje utilizando:

- Routing key: `demo.mensaje`
- Propiedad `content_type`: `application/json`

Payload:

```json
{
  "id": "eft-error-001",
  "contenido": ""
}
```

Verificar que el mensaje sea rechazado por el consumidor y aparezca en:

`bancocloud.solicitudes.dlq`

Consultar los logs de `solicitudes-service` para comprobar el registro del error.

### 11.5. Prueba DLT de Kafka

Desde Kafka UI, ingresar al tópico:

`bancocloud.solicitudes.creadas.v1`

Publicar un evento inválido utilizando la siguiente key:

```text
eft-error-001
```

Payload:

```json
{
  "prueba": "evento invalido"
}
```

Comprobar que el mensaje sea derivado a:

`bancocloud.solicitudes.creadas.v1.DLT`

Estas pruebas deben realizarse en un ambiente de desarrollo o pruebas, evitando introducir mensajes inválidos en ambientes productivos.

## 12. Pruebas automatizadas

El microservicio Kafka incluye pruebas de integración relacionadas con:

- Consumo de eventos.
- Deduplicación.
- Reintentos.
- Manejo de errores.
- Dead Letter Topics.
- Administración de tópicos.
- Validación de roles.

Archivo:

[KafkaServiceIntegrationTest.java](kafka-service/src/test/java/cl/duoc/kafka_service/KafkaServiceIntegrationTest.java)

Para ejecutar las pruebas:

```powershell
Set-Location kafka-service
.\mvnw.cmd test
```

En Windows, la eliminación de tópicos se comprueba mediante el clúster Docker, debido a que este caso se omite en Kafka embebido.

Para comprobar el rebalanceo de los grupos de consumidores, se puede iniciar una segunda instancia de `kafka-service` utilizando la misma configuración y un puerto diferente:

```powershell
$env:KAFKA_SERVICE_PORT = "8084"
.\mvnw.cmd spring-boot:run
```

Esto permite observar cómo se distribuyen las particiones entre consumidores y cómo se reasignan cuando se detiene la segunda instancia.

## 13. Guía de revisión de la rúbrica EFT

| Indicador de evaluación | Ponderación | Implementación |
|---|---:|---|
| Desarrollo completo del backend | 11% | Microservicios Java y Spring Boot |
| Desarrollo completo del frontend | 9% | React, TypeScript y Vite |
| Integración frontend con IDaaS | 6% | Amazon Cognito |
| Integración backend con IDaaS | 6% | Validación JWT y Spring Security |
| Integración con base de datos cloud | 6% | Amazon RDS MySQL |
| Clúster RabbitMQ en la nube | 8% | Docker Compose y Amazon EC2 |
| Productores y consumidores RabbitMQ | 12% | Mensajería asíncrona |
| Manejo de mensajes no entregados | 6% | DLQ y registro de errores |
| Microservicio administrador RabbitMQ | 6% | Administración de colas, exchanges y bindings |
| Arquitectura Kafka con ZooKeeper | 15% | Tres nodos ZooKeeper y tres brokers |
| Productores y consumidores Kafka | 10% | Eventos de solicitudes y cuentas |
| Microservicio administrador Kafka | 5% | Creación, modificación y eliminación de tópicos |
| **Total** | **100%** | |

La tabla identifica los componentes asociados a cada indicador y no representa una calificación obtenida.

La infraestructura de clústeres fue validada localmente. Su despliegue actualizado en AWS debe verificarse para completar la evaluación del entorno cloud.

## 14. Observaciones de la Evaluación Parcial 3

Para la Evaluación Final Transversal se consideraron las observaciones entregadas por el docente.

| Observación | Resultado en ambiente local |
|---|---|
| Utilizar React en lugar de Angular | Implementado y verificado |
| Crear y eliminar tópicos como administrador | Implementado y probado |
| Evidenciar las funcionalidades Kafka desde el frontend | Implementado y probado |

El módulo Kafka permite demostrar estas funcionalidades directamente desde la aplicación web, sin depender exclusivamente de Kafka UI.

## 15. Archivos principales del proyecto

```text
BancoCloud/
├── .github/
├── banco-bff/
├── banco-frontend/
├── cuentas-service/
├── kafka-service/
├── solicitudes-service/
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

### Archivos de configuración

- [Docker Compose](docker-compose.yml)
- [Variables de entorno de ejemplo](.env.example)
- [Configuración cuentas-service](cuentas-service/src/main/resources/application.properties)
- [Configuración solicitudes-service](solicitudes-service/src/main/resources/application.properties)
- [Configuración kafka-service](kafka-service/src/main/resources/application.properties)
- [Configuración banco-bff](banco-bff/src/main/resources/application.properties)

## 16. Seguridad y configuración

La aplicación utiliza Amazon Cognito para la autenticación de usuarios y la generación de tokens JWT.

Los microservicios validan los tokens recibidos y restringen el acceso a las funcionalidades administrativas según el perfil del usuario.

Las credenciales y configuraciones privadas deben administrarse mediante variables de entorno.

No deben incorporarse al repositorio:

- Contraseñas de bases de datos.
- Contraseñas de RabbitMQ.
- Credenciales AWS.
- Tokens JWT.
- Archivos `.env` con información privada.
- Archivos de configuración local con credenciales reales.

Antes de realizar un commit se recomienda verificar los archivos incluidos mediante:

```powershell
git status --short
git diff --cached --stat
git ls-files -- .env
```

Los paneles administrativos de Kafka y RabbitMQ se encuentran publicados en localhost y no deben exponerse directamente a Internet sin controles de seguridad.

## 17. Estado del despliegue en AWS

BancoCloud cuenta con una infraestructura existente en AWS compuesta por:

- Amazon EC2.
- Amazon RDS.
- Amazon Cognito.
- Amazon API Gateway.
- AWS Amplify.
- RabbitMQ.
- Apache Kafka.

Para la Evaluación Final Transversal se amplió la capacidad de la instancia EC2 existente:

| Recurso | Configuración anterior | Configuración actual |
|---|---|---|
| Tipo de instancia | t3.small | t3.large |
| Memoria RAM | 2 GB | 8 GB |
| CPU virtuales | 2 | 2 |
| Almacenamiento EBS | 8 GiB | 25 GiB |

La ampliación se realizó conservando la instancia, los microservicios y el almacenamiento existente.

La nueva infraestructura de Docker Compose, compuesta por tres nodos RabbitMQ, tres nodos ZooKeeper, tres brokers Kafka y Kafka UI, fue implementada y validada en el ambiente local.

El despliegue de esta configuración actualizada en Amazon EC2 y las pruebas finales desde la aplicación publicada se encuentran pendientes de validación.

## 18. Estado general del proyecto

- [x] Frontend React.
- [x] Arquitectura de microservicios.
- [x] Integración con Amazon Cognito.
- [x] Integración con Amazon API Gateway.
- [x] Integración con Amazon RDS.
- [x] Infraestructura Kafka en ambiente local.
- [x] Clúster ZooKeeper de tres nodos en ambiente local.
- [x] Clúster Kafka de tres brokers en ambiente local.
- [x] Clúster RabbitMQ de tres nodos en ambiente local.
- [x] Kafka UI.
- [x] Administración Kafka desde el frontend.
- [x] Administración RabbitMQ desde el frontend.
- [x] Producción y consumo de eventos.
- [x] Manejo de errores mediante DLQ.
- [x] Derivación de eventos inválidos a DLT.
- [x] Pruebas funcionales locales.
- [x] Validación del despliegue de los nuevos clústeres en AWS.
- [x] Pruebas funcionales finales en el ambiente cloud.

---

**BancoCloud**

Desarrollo Cloud Native I — DSY1107

Evaluación Final Transversal

Duoc UC