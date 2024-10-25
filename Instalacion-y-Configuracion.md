# Instalación y Configuración

## 📋 Requisitos Previos

- Cuenta de GitHub con acceso a Codespaces
- Navegador web moderno
- Conexión estable a Internet

## 🚀 Inicio Rápido

1. **Clonar el Repositorio**
   ```bash
   git clone https://github.com/[usuario]/[repo].git
   cd [repo]
   ```

2. **Iniciar Codespace**
   - Ve a GitHub
   - Abre el repositorio
   - Click en "Code" > "Codespaces" > "Create codespace"

3. **Esperar la Construcción**
   - Primera vez: 10-15 minutos
   - Construcciones posteriores: 2-3 minutos

## ⚙️ Configuración

### Recursos Recomendados
- **CPU**: 4 cores (mínimo 2)
- **RAM**: 8GB (mínimo 4GB)
- **Almacenamiento**: 32GB

### Configuración de VS Code
```json
{
    "python.linting.enabled": true,
    "python.formatting.provider": "black",
    "editor.formatOnSave": true
}
```

### Variables de Entorno
```bash
ODOO_VERSION=15.0
POSTGRES_USER=odoo
POSTGRES_PASSWORD=odoo
```

## 🔧 Personalización

### Extensiones Recomendadas
- Python
- PostgreSQL
- Docker
- XML
- GitLens

### Configuración de PostgreSQL
```sql
CREATE USER odoo WITH PASSWORD 'odoo';
ALTER USER odoo WITH SUPERUSER;
```

## 📝 Post-Instalación

### Verificación
1. Acceder a Odoo
   ```
   https://[codespace-name]-8069.preview.app.github.dev
   ```

2. Verificar Servicios
   ```bash
   docker ps
   pg_isready
   ```

3. Logs
   ```bash
   tail -f /workspace/odoo.log
   ```

### Troubleshooting Común

#### Error de Permisos
```bash
sudo chown -R vscode:vscode /workspace
```

#### PostgreSQL no Inicia
```bash
sudo service postgresql restart
```

## 🔍 Siguiente Paso

Ver [[Primeros Pasos]] para comenzar a desarrollar.