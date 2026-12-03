# Administración de MariaDB desde la consola con `mariadb-admin`

**Tema:** Administración, monitoreo y control de un servidor MariaDB mediante la herramienta `mariadb-admin`.

## Objetivos de la clase

* Comprender qué es `mariadb-admin` y cuál es su función.
* Diferenciar la administración desde el cliente SQL de la administración desde consola.
* Consultar el estado general del servidor.
* Identificar conexiones, consultas y actividad del servidor.
* Administrar el ciclo de vida del servicio.
* Realizar tareas básicas de diagnóstico.
* Interpretar los principales indicadores de funcionamiento de MariaDB.

---

## Introducción: ¿Qué es `mariadb-admin`?

`mariadb-admin` es una herramienta de administración que se ejecuta desde la línea de comandos del sistema operativo y permite interactuar con un servidor MariaDB.

Es una utilidad cliente que se conecta al servidor utilizando el protocolo de MariaDB y ejecuta operaciones administrativas.

A diferencia de otros clientes, como `mariadb`, que están orientados principalmente a ejecutar sentencias SQL, `mariadb-admin` ofrece comandos específicos para tareas frecuentes de administración.

Por ejemplo:

* Consultar si el servidor está funcionando.
* Obtener información sobre su estado.
* Ver las conexiones activas.
* Consultar las variables del servidor.
* Finalizar conexiones.
* Recargar configuraciones.
* Detener el servidor.

> **Concepto importante:** `mariadb-admin` no es un servicio ni un proceso independiente que administre la base de datos. Es una herramienta cliente que envía solicitudes al servidor MariaDB.

---

## ¿Dónde se encuentra?

En Ubuntu 24.04, generalmente se instala junto con las herramientas cliente de MariaDB.

Podemos verificar su ubicación con:

```bash
which mariadb-admin

```

Consultar su versión:

```bash
mariadb-admin --version

```

Consultar la ayuda:

```bash
mariadb-admin --help

```

En algunas instalaciones también existe el nombre histórico:

```bash
mysqladmin

```

En general, `mysqladmin` y `mariadb-admin` son nombres alternativos de la misma herramienta en las instalaciones que proporcionan ese enlace.

---

## Sintaxis general

La estructura habitual es:

```bash
mariadb-admin [opciones] comando

```

También podemos especificar parámetros de conexión:

```bash
mariadb-admin \
  -h localhost \
  -P 3306 \
  -u root \
  -p \
  status

```

Donde:

| Parámetro | Función |
| --- | --- |
| `-h` | Host o dirección del servidor |
| `-P` | Puerto TCP |
| `-u` | Usuario |
| `-p` | Solicitar contraseña |
| `-S` | Socket Unix |
| `--protocol` | Protocolo de conexión |

Es recomendable utilizar `-p` sin escribir la contraseña a continuación. De esta manera, MariaDB la solicita interactivamente y evitamos dejarla expuesta en el historial de comandos o en la lista de procesos.

### Conexión local

```bash
mariadb-admin -u root -p status

```

### Conexión remota

```bash
mariadb-admin \
  -h 192.168.1.51 \
  -P 3306 \
  -u admin \
  -p status

```

Para conectarse remotamente, el servidor debe aceptar conexiones TCP, el firewall debe permitirlas y el usuario debe tener permisos para conectarse desde el origen correspondiente.

---

## Consultar el estado del servidor: `status`

Uno de los comandos más utilizados es `status`.

```bash
mariadb-admin -u root -p status

```

Devuelve información resumida sobre el funcionamiento del servidor.

Ejemplo:

```text
Uptime: 3600
Threads: 4
Questions: 12500
Slow queries: 3
Opens: 120
Flush tables: 2
Open tables: 80
Queries per second avg: 3.472

```

### Interpretación de los indicadores

| Indicador | Significado |
| --- | --- |
| `Uptime` | Tiempo que lleva funcionando el servidor, en segundos |
| `Threads` | Hilos de ejecución activos |
| `Questions` | Cantidad de consultas enviadas por clientes |
| `Slow queries` | Consultas registradas como lentas |
| `Opens` | Cantidad de aperturas de tablas |
| `Flush tables` | Operaciones de vaciado de tablas |
| `Open tables` | Tablas actualmente abiertas |
| `Queries per second avg` | Promedio de consultas por segundo desde el inicio |

### Ejercicio de interpretación

Si el servidor informa:

```text
Uptime: 86400
Threads: 25
Questions: 500000
Slow queries: 150

```

Podemos deducir que:

* El servidor lleva 24 horas funcionando.
* Hay 25 hilos activos.
* Se procesaron 500.000 consultas contabilizadas.
* Se registraron 150 consultas lentas.

> **Importante:** una cantidad elevada de consultas lentas no implica necesariamente que el servidor esté caído, pero sí justifica investigar el rendimiento.

---

## Verificar si el servidor responde: `ping`

El comando `ping` permite comprobar si el servidor MariaDB responde a una solicitud administrativa.

```bash
mariadb-admin -u root -p ping

```

Si el servidor está disponible, obtenemos:

```text
mysqld is alive

```

Si el servidor está detenido o no podemos conectarnos, recibiremos un error.

### ¿Para qué sirve?

Es especialmente útil para:

* Verificar disponibilidad del servicio.
* Comprobar conectividad entre servidores.
* Crear scripts de monitoreo.
* Verificar que una instancia haya terminado de iniciar.

### Ejemplo práctico

Supongamos que tenemos tres nodos MariaDB:

* **Nodo 1:** `192.168.1.51`
* **Nodo 2:** `192.168.1.52`
* **Nodo 3:** `192.168.1.53`

Podemos ejecutar desde otro servidor:

```bash
mariadb-admin -h 192.168.1.51 -u admin -p ping
mariadb-admin -h 192.168.1.52 -u admin -p ping
mariadb-admin -h 192.168.1.53 -u admin -p ping

```

Esto nos permite comprobar individualmente la disponibilidad de cada instancia.

Hay que tener presente que `ping` comprueba que MariaDB responde, pero no garantiza que todas sus bases de datos estén operativas ni que un clúster Galera tenga quorum.

---

## Consultar las conexiones y consultas activas: `processlist`

Este es uno de los comandos más importantes para un administrador de bases de datos.

```bash
mariadb-admin -u root -p processlist

```

Permite visualizar los procesos y conexiones que están siendo atendidos por MariaDB.

Ejemplo:

```text
+----+------+-----------+----------+---------+------+----------+------------------+
| Id | User | Host      | db       | Command | Time | State    | Info             |
+----+------+-----------+----------+---------+------+----------+------------------+
| 10 | app  | localhost | sistema  | Sleep   | 120  |          | NULL             |
| 11 | app  | localhost | sistema  | Query   | 15   | Sending  | SELECT * FROM... |
| 12 | root | localhost | NULL     | Query   | 0    | starting | SHOW PROCESSLIST |
+----+------+-----------+----------+---------+------+----------+------------------+

```

### ¿Qué significa cada columna?

| Columna | Descripción |
| --- | --- |
| `Id` | Identificador de la conexión |
| `User` | Usuario conectado |
| `Host` | Equipo desde el que se conecta |
| `db` | Base de datos seleccionada |
| `Command` | Tipo de operación |
| `Time` | Tiempo en segundos en el estado actual |
| `State` | Estado de ejecución |
| `Info` | Consulta SQL que está ejecutando |

### Interpretación de estados

Algunos estados habituales:

* `Sleep`: conexión abierta que está esperando una nueva solicitud.
* `Query`: está ejecutando una consulta.
* `Sending data`: está procesando o enviando resultados.
* `Locked`: está esperando la liberación de un bloqueo.
* `Creating sort index`: está realizando operaciones de ordenamiento.

Una cuestión importante: encontrar muchas conexiones en estado `Sleep` no significa necesariamente que exista un problema. Las aplicaciones suelen utilizar pools de conexiones para reutilizarlas.

### Ver consultas completas

El comando `processlist` puede mostrar información resumida. Para obtener más detalle podemos utilizar:

```bash
mariadb-admin -u root -p --verbose processlist

```

También podemos recurrir directamente a SQL:

```sql
SHOW FULL PROCESSLIST;

```

Esta última alternativa permite visualizar consultas completas, sin el truncamiento habitual de la columna `Info`.

### Ejercicio de diagnóstico

Imaginemos que un usuario informa que el sistema está lento.

El administrador ejecuta:

```bash
mariadb-admin -u root -p processlist

```

Y encuentra:

```text
Id: 25
User: aplicacion
Command: Query
Time: 180
State: Sending data
Info: SELECT * FROM movimientos

```

**Preguntas:**

1. ¿Qué usuario está ejecutando la consulta?
2. ¿Cuánto tiempo lleva en su estado actual?
3. ¿Qué operación está realizando?
4. ¿Qué debería investigar el DBA antes de tomar una medida?

La respuesta correcta no es necesariamente finalizar la consulta. Primero habría que investigar el plan de ejecución, los índices, el volumen de datos y los posibles bloqueos.

---

## Consultar las variables del servidor: `variables`

MariaDB tiene una gran cantidad de variables que controlan su comportamiento.

Podemos consultarlas mediante:

```bash
mariadb-admin -u root -p variables

```

El resultado es un listado de parámetros de configuración.

Por ejemplo:

```text
| max_connections       | 151             |
| port                  | 3306            |
| datadir               | /var/lib/mysql/ |
| innodb_buffer_pool_size | 134217728     |
| version               | 12.x            |

```

Los valores son ilustrativos.

### ¿Qué información podemos obtener?

* Puerto TCP de escucha.
* Directorio de almacenamiento.
* Cantidad máxima de conexiones.
* Tamaño del buffer pool de InnoDB.
* Versión del servidor.
* Configuración de logs.
* Parámetros de memoria y rendimiento.

### Consultar una variable específica

Desde SQL podemos consultar individualmente:

```sql
SHOW VARIABLES LIKE 'max_connections';

```

O:

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

```

### ¿Por qué es importante?

Imaginemos que una aplicación comienza a informar:

```text
Too many connections

```

El administrador puede consultar:

```sql
SHOW VARIABLES LIKE 'max_connections';

```

Y obtiene: `max_connections = 151`

Esto indica que el servidor tiene configurado un límite de 151 conexiones simultáneas.

Pero antes de aumentarlo, debería investigar:

* Cuántas conexiones utiliza la aplicación.
* Si existen conexiones que quedan abiertas.
* Si hay problemas con el pool de conexiones.
* Cuánta memoria consume cada conexión.
* Si el hardware permite aumentar ese límite.

---

## Consultar estadísticas detalladas: `extended-status`

Mientras que `status` presenta un resumen, `extended-status` permite obtener un conjunto mucho más amplio de indicadores internos.

```bash
mariadb-admin -u root -p extended-status

```

Algunos indicadores importantes son:

| Variable | Qué mide |
| --- | --- |
| `Threads_connected` | Conexiones actuales |
| `Threads_running` | Hilos que no están durmiendo |
| `Max_used_connections` | Máximo de conexiones simultáneas alcanzado |
| `Questions` | Consultas contabilizadas |
| `Slow_queries` | Consultas lentas |
| `Uptime` | Tiempo de actividad |
| `Innodb_buffer_pool_reads` | Lecturas que requirieron acceder al almacenamiento |
| `Innodb_buffer_pool_read_requests` | Solicitudes lógicas de lectura al buffer pool |

### Analizar el uso de conexiones

Un DBA puede consultar:

```bash
mariadb-admin -u root -p extended-status

```

Y prestar especial atención a:

* `Threads_connected`
* `Threads_running`
* `Max_used_connections`

Supongamos estos valores:

```text
Threads_connected       85
Threads_running         12
Max_used_connections   145

```

**Interpretación:**

* Actualmente hay 85 conexiones.
* 12 hilos están trabajando y no simplemente esperando.
* En algún momento desde el último reinicio se alcanzaron 145 conexiones simultáneas.

Esto permite conocer mejor el comportamiento de la aplicación y dimensionar el servidor.

Una aclaración importante: los indicadores de estado pueden ser acumulativos desde el inicio del servidor o desde el último reinicio de estadísticas, según la variable. Para analizar tendencias conviene tomar muestras en diferentes momentos y calcular diferencias.

---

## Administrar las conexiones: `kill`

En determinadas circunstancias puede ser necesario finalizar una conexión.

Para ello se utiliza:

```bash
mariadb-admin -u root -p kill 25

```

Donde `25` es el identificador de la conexión que queremos finalizar.

Podemos identificar ese número previamente con:

```bash
mariadb-admin -u root -p processlist

```

### ¿Cuándo utilizarlo?

Por ejemplo:

* Una consulta lleva demasiado tiempo ejecutándose.
* Una conexión está bloqueando operaciones importantes.
* Una aplicación dejó una operación en ejecución.
* Se necesita interrumpir una sesión problemática.

---

## Actualizar información y realizar operaciones de mantenimiento

`mariadb-admin` también dispone de comandos que permiten realizar operaciones administrativas.

### `refresh`

```bash
mariadb-admin -u root -p refresh

```

Solicita al servidor que actualice determinados recursos internos, incluyendo la información de tablas y los logs.

Es una operación administrativa de refresco, no un reinicio del servicio.

### `reload`

```bash
mariadb-admin -u root -p reload

```

Solicita al servidor que vuelva a cargar las tablas de privilegios.

Puede ser útil después de modificaciones realizadas directamente sobre las tablas de privilegios, aunque la administración normal de usuarios mediante `CREATE USER`, `ALTER USER` y `GRANT` actualiza los privilegios sin necesitar esta operación.

### `flush-privileges`

```bash
mariadb-admin -u root -p flush-privileges

```

Recarga las tablas de privilegios.

### `flush-status`

```bash
mariadb-admin -u root -p flush-status

```

Reinicia determinados contadores de estado del servidor, permitiendo iniciar una nueva ventana de medición.

Es útil cuando se quiere analizar el comportamiento del servidor durante un período determinado.

---

## Consultar la versión: `version`

Para conocer la versión del servidor podemos ejecutar:

```bash
mariadb-admin -u root -p version

```

Ejemplo:

```text
mariadb-admin Ver 10.x
Server version          12.x-MariaDB
Protocol version        10
Connection              Localhost via UNIX socket
UNIX socket             /run/mysqld/mysqld.sock
Uptime                  1 day 2 hours 15 min

```

La versión del cliente y la del servidor no necesariamente tienen que coincidir.

Esto es importante cuando administramos diferentes instalaciones o servidores remotos.

---

## Detener el servidor: `shutdown`

Uno de los comandos más delicados es:

```bash
mariadb-admin -u root -p shutdown

```

Este comando solicita al servidor MariaDB que se detenga.

### ¿Qué sucede cuando se ejecuta?

En términos generales:

1. MariaDB comienza el proceso de apagado.
2. Deja de aceptar nuevas conexiones.
3. Finaliza las operaciones correspondientes al apagado.
4. Cierra los recursos y realiza las tareas necesarias de recuperación y persistencia.
5. Termina el proceso del servidor.

### Diferencia con `systemctl`

En Ubuntu podemos detener MariaDB mediante:

```bash
sudo systemctl stop mariadb

```

También podemos consultar el estado del servicio:

```bash
sudo systemctl status mariadb

```

Y reiniciarlo:

```bash
sudo systemctl restart mariadb

```

¿Cuál es la diferencia?

| Herramienta | Responsabilidad |
| --- | --- |
| `mariadb-admin` | Interactúa directamente con el servidor MariaDB |
| `systemctl` | Administra el servicio desde el sistema operativo |

En un servidor Linux, normalmente conviene utilizar `systemctl` para administrar el servicio, porque también permite consultar el estado del servicio y gestionar su integración con `systemd`.

> **Advertencia:** nunca se debe ejecutar `shutdown` sobre un servidor productivo sin evaluar previamente el impacto sobre las aplicaciones y los usuarios conectados.

---

## Monitoreo periódico con `mariadb-admin`

Una funcionalidad interesante es poder ejecutar consultas de estado repetidamente.

Por ejemplo:

```bash
mariadb-admin -u root -p --sleep=5 --count=10 status

```

¿Qué significa?

* `--sleep=5`: espera cinco segundos entre cada ejecución.
* `--count=10`: realiza diez iteraciones.

Esto permite observar cómo evoluciona el estado del servidor.

### Ejemplo de aplicación

Supongamos que queremos observar la actividad mientras los usuarios ejecutan consultas SQL desde diferentes clientes.

En una terminal dejamos corriendo:

```bash
mariadb-admin -u root -p --sleep=2 status

```

En otra terminal ejecutamos consultas sobre la base de datos.

Podemos observar cómo cambian los valores de actividad.

Esta técnica es útil para prácticas de monitoreo y diagnóstico.

---

## Automatización mediante scripts

Una de las ventajas de `mariadb-admin` es que puede utilizarse en scripts de Bash.

Por ejemplo, podemos crear un pequeño script para verificar la disponibilidad de MariaDB.

**Archivo:** `check_mariadb.sh`

```bash
#!/bin/bash
HOST="localhost"
USER="admin"
if mariadb-admin -h "$HOST" -u "$USER" -p ping --silent 2>/dev/null
then
    echo "$(date): MariaDB está funcionando correctamente"
else
    echo "$(date): ERROR: MariaDB no responde"
fi

```

Dar permisos de ejecución:

```bash
chmod +x check_mariadb.sh

```

Ejecutar:

```bash
./check_mariadb.sh

```

Para automatizarlo sin intervención humana, no conviene utilizar `-p` en un script porque solicitará la contraseña interactivamente.

Una alternativa es utilizar un archivo de opciones protegido.

---

## Tabla resumen de comandos

Esta es una tabla que los alumnos pueden utilizar como material de consulta.

| Comando | Función |
| --- | --- |
| `ping` | Comprueba si MariaDB responde |
| `status` | Muestra información general |
| `processlist` | Lista las conexiones y procesos |
| `variables` | Consulta variables de configuración |
| `extended-status` | Muestra estadísticas detalladas |
| `version` | Informa la versión del servidor |
| `kill` | Finaliza conexiones |
| `refresh` | Refresca determinados recursos internos |
| `reload` | Recarga las tablas de privilegios |
| `flush-logs` | Rota los logs |
| `flush-privileges` | Recarga los privilegios |
| `flush-status` | Reinicia determinados contadores |
| `shutdown` | Solicita detener el servidor |

---

## Bibliografía y documentación

* MariaDB Documentation – `mariadb-admin`.
* MariaDB Documentation – `mariadb` client.
* MariaDB Documentation – `SHOW PROCESSLIST`.
