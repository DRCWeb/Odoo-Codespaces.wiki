# Configuración de PostgreSQL en Codespaces

## Índice
1. [Introducción](#introducción)
2. [Prerrequisitos](#prerrequisitos)
3. [Configuración Paso a Paso](#configuración-paso-a-paso)
4. [Solución de Problemas](#solución-de-problemas)
5. [Referencias](#referencias)

## Introducción

Este documento describe el proceso de configuración de PostgreSQL en un entorno de GitHub Codespaces para su uso con Odoo. La configuración incluye la inicialización de la base de datos, configuración de autenticación y creación de usuarios necesarios.

## Prerrequisitos

- GitHub Codespaces activo
- Acceso a terminal
- PostgreSQL 15 instalado (viene preinstalado en el contenedor)

## Configuración Paso a Paso

### 1. Detener el Servicio PostgreSQL

Primero, detenemos cualquier instancia existente de PostgreSQL:

```bash
sudo service postgresql stop
```

### 2. Recrear el Cluster de PostgreSQL

Eliminamos el cluster existente y creamos uno nuevo con la configuración correcta:

```bash
sudo pg_dropcluster --stop 15 main
sudo pg_createcluster --locale=C.UTF-8 --start 15 main
```

> **Nota**: El parámetro `--locale=C.UTF-8` asegura compatibilidad con caracteres especiales.

### 3. Configurar la Autenticación

Modificamos el método de autenticación en el archivo de configuración:

```bash
sudo sed -i 's/peer/trust/g' /etc/postgresql/15/main/pg_hba.conf
sudo sed -i 's/scram-sha-256/trust/g' /etc/postgresql/15/main/pg_hba.conf
```

> **Importante**: Esta configuración es para desarrollo. No usar en producción.

### 4. Reiniciar PostgreSQL

Aplicamos los cambios reiniciando el servicio:

```bash
sudo service postgresql restart
```

### 5. Configuración de Usuarios y Base de Datos

Acceder a PostgreSQL:
```bash
psql -U postgres
```

Crear usuarios y base de datos:
```sql
CREATE USER vscode SUPERUSER;
CREATE USER odoo WITH PASSWORD 'odoo' SUPERUSER;
CREATE DATABASE odoo OWNER odoo;
\q
```

## Verificación

Para verificar que todo está configurado correctamente:

1. **Verificar el estado de PostgreSQL**:
```bash
pg_isready
```
Debería mostrar: `/var/run/postgresql:5432 - accepting connections`

2. **Verificar acceso a la base de datos**:
```bash
psql -U odoo -d odoo -c "\conninfo"
```

3. **Verificar los usuarios creados**:
```bash
psql -U postgres -c "\du"
```

## Solución de Problemas

### Error: "role postgres does not exist"
```bash
sudo service postgresql restart
```

### Error: "could not connect to server"
Verificar que PostgreSQL está corriendo:
```bash
pg_ctl -D /var/lib/postgresql/15/main status
```

### Error: "permission denied"
Verificar la configuración de pg_hba.conf:
```bash
cat /etc/postgresql/15/main/pg_hba.conf | grep trust
```

## Referencias

- [Documentación PostgreSQL](https://www.postgresql.org/docs/15/index.html)
- [GitHub Codespaces](https://docs.github.com/en/codespaces)
- [Odoo Database Management](https://www.odoo.com/documentation/15.0/developer/misc/database.html)

## Notas de Seguridad

⚠️ **ADVERTENCIA**: Esta configuración está diseñada para entornos de desarrollo en Codespaces. No utilizar en producción sin las modificaciones de seguridad apropiadas.

## Mantenimiento

### Backups
```bash
pg_dump -U odoo odoo > backup.sql
```

### Restauración
```bash
psql -U odoo -d odoo < backup.sql
```

---
Última actualización: Octubre 2024