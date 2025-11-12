# 🧠 Proyecto Final - Servicios Telemáticos  
## 🔀 Balanceo de Carga MySQL con HAProxy y Vagrant

### 👨‍💻 Autor
**Juan David Trujillo**  
**Sebastian Medina Garcia**  
**Samuel Moreno**  
**Juan Jose Oviedo**  
Universidad Autónoma de Occidente  
Asignatura: Servicios Telemáticos  

---

## 📘 Descripción del Proyecto

Este proyecto implementa un **entorno virtualizado con Vagrant** que simula una arquitectura **MySQL Master-Replica con balanceo de carga usando HAProxy**.  
El objetivo es distribuir las lecturas y escrituras de base de datos para mejorar la **disponibilidad**, **rendimiento** y **tolerancia a fallos** del sistema.

---

## ⚙️ Arquitectura del Sistema

### 🖥️ Máquinas virtuales creadas con Vagrant

| Máquina        | Rol              | IP privada      | Servicio principal |
|----------------|------------------|------------------|--------------------|
| `db-master`    | Servidor maestro | `192.168.56.10` | MySQL (escritura)  |
| `db-replica1`  | Réplica 1        | `192.168.56.11` | MySQL (lectura)    |
| `db-replica2`  | Réplica 2        | `192.168.56.12` | MySQL (lectura)    |
| `haproxy`      | Balanceador      | `192.168.56.20` | HAProxy (lectura/escritura) |

---

## 🧩 Componentes Principales

### 1. **MySQL Master**
- Acepta las operaciones de **escritura**.
- Genera un binlog para replicar los cambios a las réplicas.
- Archivo de configuración principal:  
  `/etc/mysql/mysql.conf.d/mysqld.cnf`

### 2. **MySQL Replicas**
- Reciben los cambios desde el master usando **replicación asíncrona**.
- Solo aceptan **consultas de lectura**.
- Comando clave:
  ```bash
  SHOW REPLICA STATUS\G
  ```

### 3. **HAProxy**
- Redirige las solicitudes a las bases de datos según el tipo de operación o puerto.
- Puerto **3307** → Lecturas (réplicas)  
- Puerto **3308** → Escrituras (master)
- Archivo principal:  
  `/etc/haproxy/haproxy.cfg`

---

## 🏗️ Configuración del Entorno

### 1️⃣ **Requisitos**
- [Vagrant](https://developer.hashicorp.com/vagrant/downloads)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Windows, Linux o macOS

### 2️⃣ **Estructura de carpetas**
```
balanceo-mysql-haproxy/
│
├── Vagrantfile
├── proyecto balanceo de carga.docx
├── /compartido_master
├── /compartido_replica1
├── /compartido_replica2
├── /compartido_haproxy
└── README.md
```

### 3️⃣ **Inicialización del entorno**
```bash
vagrant up
```

### 4️⃣ **Acceso a las máquinas**
```bash
vagrant ssh db-master
vagrant ssh db-replica1
vagrant ssh db-replica2
vagrant ssh haproxy
```

---

## 🧠 Pruebas del Proyecto

### 🔹 1. Prueba de replicación
En el **master**:
```bash
sudo mysql -u root -p
USE test_write_db;
INSERT INTO t VALUES (10);
```

En una **réplica**:
```bash
sudo mysql -u root -p
USE test_write_db;
SELECT * FROM t;
```

👉 El dato insertado debe aparecer en las réplicas.

---

### 🔹 2. Prueba del balanceador (HAProxy)
#### Inserción (escritura):
```bash
mysql -h 192.168.56.20 -P 3308 -u writer -p'WriterPass123!' -e "INSERT INTO t VALUES (99);"
```

#### Lecturas balanceadas:
```bash
mysql -h 192.168.56.20 -P 3307 -u haproxy -p'HaproxyPass123!' -e "SELECT @@hostname, * FROM t;"
```

👉 Verás que las consultas de lectura se reparten entre las réplicas (`db-replica1`, `db-replica2`).

---

## 📂 Archivos de Configuración Importantes

### 🧾 MySQL
- `/etc/mysql/mysql.conf.d/mysqld.cnf`
- `/etc/mysql/my.cnf`

### 🧾 HAProxy
- `/etc/haproxy/haproxy.cfg`

Los archivos de configuración se copian automáticamente a carpetas compartidas:
```
/vagrant/compartido_master
/vagrant/compartido_replica1
/vagrant/compartido_replica2
/vagrant/compartido_haproxy
```

---

## 🧰 Comandos útiles

### Mostrar configuración en cada máquina
```bash
sudo cat /etc/mysql/mysql.conf.d/mysqld.cnf
sudo cat /etc/mysql/my.cnf
sudo cat /etc/haproxy/haproxy.cfg
```

### Estado de servicios
```bash
sudo systemctl status mysql
sudo systemctl status haproxy
```

### Copiar configuración al host
```bash
sudo mkdir -p /vagrant/compartido_master
sudo cp /etc/mysql/mysql.conf.d/mysqld.cnf /vagrant/compartido_master/
```

---

## ⚡ Usuarios creados en el sistema

| Usuario       | Descripción             | Host permitido | Contraseña         |
|----------------|------------------------|----------------|--------------------|
| `repl`         | Replicación entre nodos| `192.168.%`    | `ReplPass123!`     |
| `writer`       | Escrituras por HAProxy | `%`            | `WriterPass123!`   |
| `haproxy`      | Lecturas balanceadas   | `%`            | `HaproxyPass123!`  |

---

## 📈 Resultados esperados

- La replicación entre master y réplicas funciona correctamente.  
- HAProxy distribuye lecturas y escrituras según el puerto.  
- Alta disponibilidad y redundancia en el sistema.  

---

## 🧩 Conclusión

Este proyecto demuestra cómo integrar herramientas de virtualización, bases de datos y balanceo de carga para construir una infraestructura de **alta disponibilidad y escalabilidad**, aplicable a entornos reales de producción.

---
