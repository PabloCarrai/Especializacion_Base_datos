# Estrategias de respaldo y recuperación en MariaDB

**Administración, continuidad operativa, recuperación ante incidentes y buenas prácticas.**

---

## ¿Qué es un respaldo y para qué sirve?

Un respaldo (backup) es una copia de los datos y, según el método utilizado, de otros elementos necesarios para reconstruir una base de datos ante una pérdida o corrupción.

Es importante comenzar entendiendo que un respaldo no es simplemente una copia de archivos.

Un respaldo debe permitir recuperar la información y devolver el servicio a un estado consistente.

### ¿Qué situaciones justifican tener respaldos?

* Error humano: eliminación accidental de una tabla.
* Error de aplicación: actualización incorrecta de miles de registros.
* Corrupción de archivos o tablas.
* Fallas de hardware.
* Ataques informáticos o ransomware.
* Pérdida completa de un servidor.
* Desastres en el centro de procesamiento de datos.
* Necesidad de recuperar información histórica.

### ¿Qué sucede si un administrador ejecuta accidentalmente?

```sql
DROP DATABASE produccion;

```

### ¿Tener un clúster Galera de tres nodos evita la pérdida de información?

No. Galera replica las operaciones, incluyendo las operaciones destructivas. Por eso, alta disponibilidad y respaldo son conceptos complementarios, no sustitutos.

---

## Conceptos que debemos conocer

Hay dos indicadores fundamentales para diseñar una política de respaldo.

### RPO (Recovery Point Objective)

Representa cuánto tiempo de información estamos dispuestos a perder.

Ejemplo:

* Último respaldo completo: domingo a las 00:00.
* Falla del servidor: martes a las 14:00.
* Sin otros mecanismos de recuperación, podríamos perder más de dos días de información.

### RTO (Recovery Time Objective)

Representa cuánto tiempo puede permanecer interrumpido el servicio hasta que se complete la recuperación.

Ejemplo:

* Se produce una falla a las 10:00.
* La organización establece que el servicio debe recuperarse antes de las 12:00.
* El RTO es de dos horas.

### Ejemplo de objetivos de recuperación

| Valor | Indicador | Descripción |
| --- | --- | --- |
| 15 min | RPO | Máxima pérdida de datos tolerable. |
| 2 h | RTO | Tiempo máximo para recuperar el servicio. |

La política de backup debe estar diseñada para cumplir estos dos objetivos.

> Una aclaración didáctica: hacer un backup cada 15 minutos no garantiza por sí solo un RPO de 15 minutos. También hay que considerar la consistencia, la verificación de los respaldos y la posibilidad de recuperar los cambios posteriores mediante binlogs.

---

## Tipos de respaldos

### Backup lógico

Un respaldo lógico consiste en exportar la estructura y los datos de las bases de datos mediante sentencias SQL.

Por ejemplo, el resultado puede contener:

```sql
CREATE DATABASE empresa;

CREATE TABLE empleados (
	id INT PRIMARY KEY,
    nombre VARCHAR(100)
);

INSERT INTO empleados VALUES (1, 'Juan');
INSERT INTO empleados VALUES (2, 'María');

```

La herramienta principal de MariaDB para este tipo de respaldo es `mariadb-dump`.

* **Ventaja principal:** Es portable, fácil de transportar, inspeccionar y restaurar.
* **Limitación principal:** En bases de datos grandes, la generación y restauración pueden consumir bastante tiempo.

#### Ejemplo: respaldar una base completa

Desde la terminal Linux:

```bash
mariadb-dump -u root -p empresa > empresa.sql

```

#### Respaldar todas las bases de datos

```bash
mariadb-dump -u root -p --all-databases > full.sql

```

#### Respaldar una tabla específica

```bash
mariadb-dump -u root -p empresa empleados > empleados.sql

```

#### Respaldar una base InnoDB sin bloquear las escrituras durante toda la exportación

```bash
mariadb-dump \
  -u root -p \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  empresa > empresa.sql

```

#### Parámetros:

| Parámetro | Función |
| --- | --- |
| `--single-transaction` | Utiliza una transacción consistente para tablas transaccionales como InnoDB. |
| `--routines` | Incluye procedimientos y funciones almacenadas. |
| `--triggers` | Incluye triggers. |
| `--events` | Incluye eventos programados. |
| `--all-databases` | Exporta todas las bases de datos. |

> Una consideración importante: `--single-transaction` no garantiza consistencia para MyISAM y otros motores no transaccionales. Además, durante la exportación deben evitarse operaciones DDL concurrentes que puedan afectar las tablas.

Documentación: Guía oficial de `mariadb-dump`.

### Backup físico

A diferencia del backup lógico, el físico consiste en copiar los archivos que utiliza MariaDB para almacenar los datos.

La herramienta recomendada para esta tarea es `mariadb-backup`.

Permite realizar respaldos online, sin necesidad de detener el servidor, y admite respaldos completos e incrementales.

Es especialmente útil para bases de datos grandes y entornos productivos.

### Diferencias entre ambos métodos

| Característica | Lógico | Físico |
| --- | --- | --- |
| Herramienta | `mariadb-dump` | `mariadb-backup` |
| Formato | SQL | Archivos de datos |
| Portabilidad | Alta | Más dependiente de versión y entorno |
| Velocidad de backup | Depende del volumen | Generalmente alta |
| Velocidad de restore | Puede ser lenta | Generalmente alta |
| Recuperación incremental | No directamente | Sí |
| Inspección del contenido | Fácil | No directamente |

### Backup completo con mariadb-backup

Primero creamos el directorio:

```bash
sudo mkdir -p /backup/mariadb/full

```

Luego ejecutamos:

```bash
sudo mariadb-backup \
  --backup \
  --target-dir=/backup/mariadb/full \
  --user=root

```

En un entorno real conviene crear un usuario exclusivo para backups, con los permisos necesarios, en lugar de utilizar root.

### ¿Qué significa preparar un backup?

Este es uno de los conceptos más importantes de la clase.

Cuando `mariadb-backup` realiza la copia, los archivos pueden haber sido copiados en momentos diferentes. Por eso, todavía no constituyen una imagen consistente lista para restaurar.

Para preparar el respaldo:

```bash
sudo mariadb-backup \
  --prepare \
  --target-dir=/backup/mariadb/full

```

La preparación aplica los cambios necesarios para dejar los archivos en un estado consistente.

> **Concepto que deben recordar los alumnos:**
> Backup físico no significa backup inmediatamente restaurable. Primero hay que prepararlo.

Documentación: Full Backup and Restore con `mariadb-backup`.

### Respaldos completos e incrementales

Hay dos modalidades que conviene diferenciar.

* **Backup completo (Full):** contiene una copia completa de los datos.
* **Backup incremental:** contiene los cambios producidos desde un respaldo anterior.

Ejemplo de estrategia:

#### Ejemplo de calendario semanal

1. **Domingo – Backup completo**
* Full
* Base de referencia de la semana.


2. **Lunes – Backup incremental**
* Incremental
* Cambios desde el domingo.


3. **Martes – Backup incremental**
* Incremental
* Cambios desde el último respaldo incremental.


4. **Miércoles a sábado**
* Incremental
* Se continúa acumulando la cadena de cambios.



Ejemplo de comando para un incremental:

```bash
sudo mariadb-backup \
  --backup \
  --target-dir=/backup/mariadb/inc1 \
  --incremental-basedir=/backup/mariadb/full \
  --user=root

```

Para preparar una cadena incremental hay que aplicar los cambios en orden sobre el backup completo. No alcanza con preparar cada directorio de forma independiente.

Esto permite optimizar el espacio de almacenamiento y el tiempo necesario para realizar los respaldos.

---

## Recuperación de información

### Restaurar un backup lógico

Vamos a suponer que tenemos el archivo:

`empresa.sql`

Creamos la base:

```sql
CREATE DATABASE empresa;

```

Desde Linux restauramos:

```bash
mariadb -u root -p empresa < empresa.sql

```

Verificamos:

```sql
USE empresa;

SHOW TABLES;

SELECT COUNT(*) FROM empleados;

```

Es importante explicar que un backup que se puede generar no necesariamente es un backup que se puede restaurar. La única manera de comprobarlo es realizar pruebas de recuperación.

### Restaurar un backup físico

Para este ejemplo, suponemos que tenemos un respaldo completo ya preparado.

Primero detenemos MariaDB:

```bash
sudo systemctl stop mariadb

```

Verificamos que el directorio de datos esté vacío. Para evitar perder información, en una práctica conviene mover el directorio anterior en lugar de eliminarlo:

```bash
sudo mv /var/lib/mysql /var/lib/mysql_anterior
sudo mkdir /var/lib/mysql
sudo chown mysql:mysql /var/lib/mysql

```

Restauramos:

```bash
sudo mariadb-backup \
  --copy-back \
  --target-dir=/backup/mariadb/full

```

Ajustamos permisos:

```bash
sudo chown -R mysql:mysql /var/lib/mysql

```

Iniciamos MariaDB:

```bash
sudo systemctl start mariadb

```

Verificamos:

```bash
sudo systemctl status mariadb

```

Y comprobamos que las bases estén disponibles.

> **Advertencia para la práctica:** estos comandos reemplazan el contenido del directorio de datos. Deben ejecutarse exclusivamente en una máquina de laboratorio, con el servicio detenido y después de verificar el respaldo.

---

## Recuperación a un punto en el tiempo (PITR)

Este tema es especialmente importante para administradores de bases de datos.

Supongamos el siguiente escenario:

* Domingo: realizamos un backup completo.
* Lunes: se realizan 50.000 operaciones.
* Martes: se realizan otras 30.000 operaciones.
* Miércoles a las 10:00: un operador elimina accidentalmente una tabla.
* Queremos recuperar la información hasta las 09:59 del miércoles.

¿Tenemos que restaurar el backup del domingo y perder todo lo realizado desde entonces?

No necesariamente.

Podemos combinar un backup con los registros binarios (Binary Logs o Binlogs).

### ¿Qué son los Binlogs?

Son archivos que registran los eventos que modifican los datos del servidor.

Permiten reconstruir las operaciones realizadas después de un respaldo.

Primero verificamos si están habilitados:

```sql
SHOW VARIABLES LIKE 'log_bin';

```

Para habilitarlos, podemos configurar:

```ini
[mariadb]
log_bin = mariadb-bin
server_id = 1
binlog_format = ROW

```

Luego reiniciamos MariaDB.

Podemos consultar los archivos generados:

```sql
SHOW BINARY LOGS;

```

Y examinar los eventos:

```bash
mariadb-binlog /var/lib/mysql/mariadb-bin.000001

```

### Ejemplo de recuperación

Una vez restaurado el backup completo, podemos reproducir los binlogs hasta un horario determinado:

```bash
mariadb-binlog \
  --stop-datetime="2026-12-03 09:59:00" \
  /backup/binlogs/mariadb-bin.000001 \
  /backup/binlogs/mariadb-bin.000002 \
  | mariadb -u root -p

```

Este es un ejemplo simplificado: en un procedimiento real hay que identificar el archivo y la posición inicial correspondientes al respaldo, y reproducir los binlogs desde ese punto, en orden y sin omitir eventos.

Idea central: el backup permite recuperar una base anterior y los binlogs permiten avanzar desde ese momento hasta el instante deseado.

Documentación: Point-in-Time Recovery (PITR) de MariaDB.

---

## Estrategias de respaldo en producción

### ¿Cada cuánto debemos realizar respaldos?

No existe una frecuencia universal. Depende del volumen de información, su criticidad, el RPO y el RTO.

Ejemplo de una política para una organización:

| Tipo de respaldo | Frecuencia |
| --- | --- |
| Completo | Semanal |
| Incremental | Diario |
| Binlogs | Continuo |
| Copia externa | Diaria |
| Prueba de restauración | Mensual |

También hay que definir cuánto tiempo conservar cada respaldo.

Por ejemplo:

* Diarios: 7 días.
* Semanales: 4 semanas.
* Mensuales: 12 meses.
* Anuales: según requisitos legales y organizacionales.

### La regla 3-2-1

Es una buena oportunidad para explicar una práctica general de seguridad de la información.

#### Regla 3-2-1

| Regla | Significado |
| --- | --- |
| **3 Copias** | Tener tres copias de la información. |
| **2 Medios** | Utilizar dos tipos de almacenamiento. |
| **1 Externa** | Una copia fuera del sitio principal. |

Por ejemplo: datos productivos, backup en un NAS local y copia cifrada en otro centro de datos.

Además, es recomendable tener una copia aislada o inmutable para protegerse frente a ransomware y accesos administrativos comprometidos.

---

## Respaldos en un clúster MariaDB Galera

Este tema merece especial atención porque es un escenario habitual en infraestructuras de alta disponibilidad.

Supongamos que tenemos nuestro clúster de tres nodos:

* Galera Cluster
* Nodo 1 Synced
* Nodo 2 Synced
* Nodo 3 Synced


* Servidor de respaldos
* Copia independiente del clúster.



Hay varios aspectos que debemos considerar:

* **¿Desde qué nodo hacemos el backup?**
Podemos seleccionar uno de los nodos sincronizados para realizar el respaldo. No es necesario realizar tres copias completas simultáneas.
* **¿Qué sucede si un nodo falla durante el backup?**
El respaldo debe poder completarse de manera consistente. Hay que monitorear el estado del nodo y del clúster durante la operación.
* **¿Podemos utilizar un nodo secundario?**
Sí. Es posible utilizar un nodo dedicado a tareas de respaldo para reducir el impacto sobre el nodo que atiende las aplicaciones.
* **¿El backup reemplaza la replicación de Galera?**
No. Galera proporciona replicación y alta disponibilidad. El backup proporciona capacidad de recuperación ante pérdida o corrupción de información.
* **¿Podemos restaurar un backup directamente sobre un nodo del clúster?**
Hay que hacerlo siguiendo un procedimiento controlado. No se debe sobrescribir el directorio de datos de un nodo activo. Para una recuperación de clúster, primero se debe definir cómo reconstruir el nodo y reincorporarlo mediante el mecanismo apropiado de Galera, por ejemplo SST.

Una recomendación: practicar la restauración en un servidor independiente antes de reincorporar los datos al clúster productivo.

---

## Laboratorio: backup y recuperación de una base MariaDB

### Actividad 1. Crear una base de datos

```sql
CREATE DATABASE laboratorio;
USE laboratorio;
CREATE TABLE empleados (
	id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    sueldo DECIMAL(12,2)
);

INSERT INTO empleados (nombre, sueldo)
VALUES
('Juan', 1500000),
('María', 1800000),
('Pedro', 1700000);

```

Comprobamos:

```sql
SELECT * FROM empleados;

```

### Actividad 2. Realizar un backup lógico

Desde la terminal:

```bash
mariadb-dump -u root -p \
  --single-transaction \
  laboratorio > laboratorio.sql

```

Verificamos que el archivo exista:

```bash
ls -lh laboratorio.sql

```

### Actividad 3. Simular un incidente

Ingresamos a MariaDB:

```sql
USE laboratorio;
DELETE FROM empleados;
SELECT * FROM empleados;

```

La tabla quedó vacía.

Pregunta: ¿Cómo recuperamos los datos?

### Actividad 4. Restaurar

Desde la terminal:

```bash
mariadb -u root -p laboratorio < laboratorio.sql

```

Volvemos a consultar:

```sql
SELECT * FROM laboratorio.empleados;

```

Los registros deberían estar nuevamente disponibles.

### Actividad 5. Reflexión

1. ¿Qué habría sucedido si el backup también estuviera en el mismo disco que se dañó?
2. ¿Qué sucedería si el backup estuviera corrupto?
3. ¿Cuánto tiempo tardaría la recuperación si la base tuviera 500 GB?
4. ¿Qué pasaría si el error se detectara tres días después?
5. ¿Qué mecanismo permitiría recuperar solamente hasta unos minutos antes del incidente?

---

### Preguntas de opción múltiple

#### Pregunta 1

Un administrador elimina accidentalmente una tabla. El clúster Galera tiene tres nodos sincronizados. ¿Qué sucede?

* [ ] La tabla se recupera automáticamente desde otro nodo.
* [ ] La eliminación se replica en los demás nodos.
* [ ] Galera detecta el error y bloquea la operación.

#### Pregunta 2

Tenemos un backup completo del domingo y binlogs hasta el miércoles. El martes se eliminó información accidentalmente. ¿Qué mecanismo permite recuperar hasta antes del error?

* [ ] Restaurar solamente el último backup completo.
* [ ] Utilizar PITR reproduciendo los binlogs hasta el momento anterior al error.
* [ ] Reiniciar el clúster Galera.

#### Pregunta 3

Se realizó un backup físico con mariadb-backup. ¿Qué debemos hacer antes de restaurarlo?

* [ ] Ejecutar `--prepare`.
* [ ] Ejecutar `OPTIMIZE TABLE`.
* [ ] Iniciar nuevamente MariaDB.

#### Pregunta 4

Una organización tiene tres copias de respaldo, pero todas están en el mismo centro de datos. ¿Está protegida ante un desastre del centro de datos?

* [ ] Sí, porque tiene tres copias.
* [ ] No, necesita una copia externa.
* [ ] Sí, siempre que utilice Galera.

Corregir respuestas

---

## Séptima parte: conclusiones

1. Alta disponibilidad no es lo mismo que backup.
2. Un backup debe ser consistente.
3. `mariadb-dump` realiza respaldos lógicos.
4. `mariadb-backup` realiza respaldos físicos.
5. Los backups físicos deben prepararse antes de restaurarlos.
6. Los respaldos incrementales dependen de un respaldo base.
7. Los binlogs permiten realizar recuperación a un punto en el tiempo.
8. Los backups deben almacenarse fuera del servidor productivo.
9. Los respaldos deben probarse periódicamente.
10. Una política de backup debe contemplar RPO y RTO.

---

## Documentación oficial para complementar la clase

Estos son los recursos que recomiendo utilizar como bibliografía:

* MariaDB – Backup and Restore Overview. Conceptos generales y alternativas de respaldo.
* MariaDB – `mariadb-dump`. Respaldos lógicos.
* MariaDB – `mariadb-backup`. Respaldos físicos.
* Full Backup and Restore. Procedimiento completo de respaldo y restauración.
* Point-in-Time Recovery. Recuperación mediante binlogs.
