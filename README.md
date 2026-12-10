# Sistema de Gestión Integral y Punto de Venta — `ventas_Ropa_Nathala`

Aplicación de escritorio desarrollada en **Python (Tkinter)** bajo arquitectura **Modelo-Vista-Controlador (MVC)** conectada a **MySQL (`DBventasRopaNathala`)** mediante procedimientos almacenados (`Stored Procedures`).

## 1. Estructura del Proyecto (MVC)

```text
ventas_Ropa_Nathala/
├── main.py                       # Punto de entrada y controlador de sesión / roles
├── requirements.txt              # Dependencias de Python
├── .env.example                  # Plantilla de variables de entorno (copiar como .env)
├── .gitignore                    # Exclusión de .env, .venv y archivos temporales
├── README.md                     # Documentación de instalación y ejecución
├── models/                       # Capa Modelo: conexión MySQL, autenticación y CRUD
│   ├── database.py               # Conexión vía .env, callproc() y traducción de errores MySQL
│   ├── auth_model.py             # Autenticación y creación de usuarios con hash SHA-256
│   ├── reporte_ventas_model.py   # Consulta consolidada de ventas recaudadas y pendientes
│   └── ...                       # Modelos de las 25 tablas del dominio textil
├── views/                        # Capa Vista: interfaces gráficas Tkinter y ttk
│   ├── base_crud_view.py         # Clase base reutilizable para formularios, tablas y Combobox FK
│   ├── login_view.py             # Inicio de sesión por correo/documento y registro de Clientes
│   ├── main_view.py              # Menú principal dinámico según rol (Administrador / Vendedor)
│   ├── cliente_usuario_view.py   # Portal exclusivo para rol Cliente
│   ├── pos_venta_view.py         # Punto de Venta (POS) con cálculo de IVA y despachos
│   ├── nuevo_producto_view.py    # Registro integral de prenda, materiales, tallas, colores e imagen
│   ├── nuevo_usuario_view.py     # Gestión de cuentas y roles (exclusivo Administrador)
│   ├── reporte_ventas_view.py    # Reporte de ventas por día, mes o rango (Recaudado vs Pendiente)
│   └── ...                       # Vistas específicas de cada entidad
├── controllers/                  # Capa Controlador: validaciones, lógica y exportación PDF/Excel
├── utils/                        # Utilidades de almacenamiento, facturas PDF, Excel y validadores
├── sql/                          # Scripts SQL de estructura y procedimientos almacenados
│   ├── stored_procedures_completo.sql
│   ├── actualizar_tablas_y_procedimientos.sql
│   ├── despachos_y_actualizaciones.sql
│   ├── usuarios_roles_y_permisos.sql
│   └── reporte_ventas.sql
└── storage/                      # Carpetas locales de trabajo
    ├── imagenes/                 # Imágenes de ejemplo y fotografías de prendas
    ├── facturas/                 # Facturas PDF generadas desde el Punto de Venta
    └── reportes/                 # Reportes exportados en formato Excel y PDF
```

## 2. Requisitos Previos

- **Python 3.10 o superior** (con soporte Tkinter activo).
- **MySQL Server 8.0+** (o MariaDB compatible) ejecutándose en `localhost:3306`.
- **Git** para control de versiones.

## 3. Instalación y Configuración del `.env`

1. **Clonar el repositorio:**
   ```bash
   git clone <URL_DE_TU_REPOSITORIO_GITHUB>
   cd ventas_Ropa_Nathala
   ```

2. **Crear y activar el entorno virtual:**
   - En Windows (PowerShell):
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - En Linux / macOS:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configurar las variables de entorno (`.env`):**
   Copia el archivo `.env.example` a `.env` y completa tus credenciales locales de MySQL:
   ```bash
   cp .env.example .env
   ```
   Contenido de `.env`:
   ```env
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=tu_password_mysql
   DB_NAME=DBventasRopaNathala
   DB_CHARSET=utf8mb4
   ```
   > **Nota de seguridad:** El archivo `.env` está incluido en `.gitignore` y **nunca** debe subirse al repositorio de GitHub.

5. **Ejecutar los scripts SQL en MySQL (en este orden):**
   1. `sql/stored_procedures_completo.sql`
   2. `sql/actualizar_tablas_y_procedimientos.sql`
   3. `sql/despachos_y_actualizaciones.sql`
   4. `sql/usuarios_roles_y_permisos.sql`
   5. `sql/reporte_ventas.sql`

## 4. Ejecución de la Aplicación

```bash
python main.py
```

### Usuarios de prueba iniciales (`sql/usuarios_roles_y_permisos.sql`)
- **Administrador:** `admin@ropanathala.com` / `admin123` (acceso total al sistema).
- **Vendedor:** `vendedor@ropanathala.com` / `vendedor123` (Ventas, Cliente, Productos y General).
- **Cliente:** `cliente@ropanathala.com` / `cliente123` (Nuevo Producto, Productos, Mis Compras y Mi Perfil).
