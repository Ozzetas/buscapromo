# Buscapromo • Plataforma Web Geolocalizada de Ofertas en Córdoba Capital

> **Asignatura:** Trabajo Final Integrador (TFI)  
> **Institución:** Universidad Tecnológica Nacional (UTN)  
> **Equipo de Desarrollo:** Gabriel Osvaldo Roqué & Milagros Abril Airalde  
> **Ubicación de Aplicación:** Córdoba Capital, Provincia de Córdoba, Argentina
> **Link al repositorio de Github:** https://github.com/Ozzetas/buscapromo.git
> **Link al video de Youtube:** 

---

## 1. Descripción del Proyecto y Problemática Local

En la ciudad de Córdoba Capital, las principales cadenas de supermercados e hipermercados (Carrefour, Cordiez, Disco, Super Mami Dino) publican diariamente promociones bancarias, descuentos con billeteras virtuales (MODO, BNA+, Cuenta DNI, Tarjeta Cordobesa / Bancor, Santander, Cencosud) y beneficios de fidelización. Sin embargo, esta información se encuentra dispersa en múltiples portales, dificultando que el consumidor identifique qué beneficio está activo hoy y en qué sucursal cercana a su domicilio puede utilizarlo.

**Buscapromo** resuelve esta problemática local mediante una aplicación web con arquitectura Cliente-Servidor. El sistema captura las coordenadas geodésicas del usuario (vía GPS del navegador o simulación por barrios estratégicos de Córdoba), calcula en tiempo real la distancia exacta hacia cada sucursal mediante la fórmula trigonométrica de Haversine (`R = 6371.0 km`) y filtra en una única consulta las promociones vigentes según el radio seleccionado (`1 km`, `1.5 km`, `3 km` o `5 km`) y el día de la semana (`0 = Lunes` a `6 = Domingo`).

---

## 2. Especificación del Stack Tecnológico

| Capa Arquitectónica | Tecnología / Librería | Versión | Justificación Técnica y Académica |
| :--- | :--- | :--- | :--- |
| **Lenguaje Servidor** | Python | `3.12+` | Tipado estático estricto (`typing`) y soporte nativo de concurrencia asíncrona (`asyncio`). |
| **Framework Backend** | FastAPI + Uvicorn | `0.110.0` | Servidor ASGI de alto rendimiento, inyección de dependencias y documentación OpenAPI 3.1 nativa. |
| **Base de Datos NoSQL** | MongoDB Atlas + Motor | `3.3.2` | Persistencia documental en la nube consumida mediante pool asíncrono bajo patrón Singleton. |
| **Validación y DTOs** | Pydantic + Settings | `2.6.4` | Validación estricta de esquemas de entrada/salida y configuración Fail-Fast de variables `.env`. |
| **Seguridad y RBAC** | PyJWT + Bcrypt | `2.8.0` / `4.1.2` | Autenticación Stateless firmada con HS256 y hashing irreversible con salting (12 rondas). |
| **Observabilidad** | Structlog | `24.1.0` | Registro estructurado de peticiones HTTP, trazabilidad de errores y auditoría administrativa. |
| **Lenguaje Cliente** | TypeScript | `6.0.3` | Verificación estática de tipos en tiempo de compilación espejada con los esquemas del servidor. |
| **Framework Frontend** | React + Vite | `19.3.1` / `8.3.6` | Renderizado declarativo SPA basado en componentes y empaquetado ESM instantáneo. |
| **Estilos e Iconos** | Tailwind CSS + Lucide | `3.4.19` | Diseño Mobile-First, estética Bento/Fintech y vectores SVG con soporte de Tree-Shaking. |
| **Cliente HTTP** | Axios | `1.21.1` | Interceptores centralizados para inyección de cabecera Bearer JWT y captura global de errores `401`. |

---

## 3. Arquitectura y Estructura del Monorepo

```text
buscapromo/
├── .vscode/                             # Configuración compartida del espacio de trabajo (Python + Tailwind)
│   ├── settings.json                    # Resolución de rutas Pylance y asociación de esquemas CSS
│   └── tailwind.json                    # Definición de directivas PostCSS (@tailwind, @apply, @layer)
├── backend/                             # Servidor API RESTful (FastAPI + MongoDB Atlas)
│   ├── api/                             # Controladores HTTP modulares
│   │   ├── auth_router.py               # Registro, Login, Perfil (/me) y guardias JWT / RBAC
│   │   ├── supermarket_router.py        # Catálogo de sucursales, filtro /nearby y alta protegida
│   │   └── promotion_router.py          # Motor agregador /search, filtros por día/sucursal y baja lógica
│   ├── core/                            # Núcleo transversal del servidor
│   │   ├── config.py                    # Validación Fail-Fast de variables de entorno (.env)
│   │   ├── logger.py                    # Configuración de logs estructurados (structlog)
│   │   └── security.py                  # Criptografía bcrypt y emisión/verificación de tokens JWT
│   ├── db/                              # Capa de conexión a datos
│   │   └── database.py                  # Cliente Singleton AsyncIOMotorClient con ping y timeouts
│   ├── models/                          # Adaptadores de tipos de persistencia
│   │   └── pyobjectid.py                # Serializador personalizado de BSON ObjectId a String JSON
│   ├── repositories/                    # Capa de Acceso a Datos (Patrón Repository)
│   │   ├── user_repository.py           # Consultas e inserción de cuentas de usuario
│   │   ├── supermarket_repository.py    # Operaciones CRUD y cálculo trigonométrico de Haversine
│   │   └── promotion_repository.py      # Filtrado vectorial ($in) y borrado lógico (Soft Delete)
│   ├── schemas/                         # Objetos de Transferencia de Datos (DTOs en Pydantic v2)
│   │   ├── user.py                      # UserCreate, UserLogin, UserResponse, TokenResponse, UserRole
│   │   ├── supermarket.py               # SupermarketCreate, SupermarketResponse (con distance_km)
│   │   └── promotion.py                 # PromotionCreate, PromotionResponse, PromotionWithSupermarketResponse
│   ├── .env.example                     # Plantilla documentada de variables de entorno
│   ├── main.py                          # Application Factory, ciclo de vida (lifespan) y middleware CORS
│   ├── requirements.txt                 # Dependencias de Python fijadas
│   └── seed.py                          # Script idempotente de poblado inicial (Córdoba Capital)
└── frontend/                            # Aplicación Cliente SPA (React + TypeScript + Vite)
    ├── src/
    │   ├── api/                         # Servicios HTTP desacoplados (client, auth, supermarket, promotion)
    │   ├── components/                  # Interfaz gráfica (Navbar, PromotionExplorer, PromotionCard, AdminBackoffice, AuthModal)
    │   ├── context/                     # Gestión global de estado de autenticación (AuthContext.tsx)
    │   ├── types/                       # Contratos TypeScript alineados con el Backend (index.ts)
    │   └── utils/                       # Constantes de Córdoba, manejador DRY de errores y Factory de logos SVG
    ├── index.html                       # Documento raíz con tipografía Plus Jakarta Sans
    ├── package.json                     # Dependencias y scripts de construcción
    └── tailwind.config.js               # Configuración de diseño Tailwind CSS v3
```

---

## 4. Catálogo de Endpoints de la API (`/api/v1`)

| Método | Ruta Completa | Acceso / Rol | Descripción Funcional |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | Público | Registra un nuevo usuario con rol `user`, hashea su clave con bcrypt y retorna token JWT. |
| `POST` | `/api/v1/auth/login` | Público | Verifica credenciales contra MongoDB Atlas y emite un token JWT firmado (HS256). |
| `GET` | `/api/v1/auth/me` | Autenticado (Bearer) | Decodifica el token JWT activo y devuelve los datos de perfil del usuario autenticado. |
| `GET` | `/api/v1/supermarkets/` | Público | Lista el catálogo completo de sucursales de supermercados registradas en Córdoba. |
| `GET` | `/api/v1/supermarkets/nearby` | Público | Calcula la distancia Haversine desde `latitude` y `longitude` y filtra según `radius_km`. |
| `GET` | `/api/v1/supermarkets/{id}` | Público | Recupera la ficha técnica de una sucursal específica mediante su `ObjectId`. |
| `POST` | `/api/v1/supermarkets/` | Admin (RBAC) | Registra una nueva sucursal geolocalizada en la base de datos. |
| `GET` | `/api/v1/promotions/search` | Público | **Endpoint Agregador:** Cruza sucursales dentro del radio con ofertas vigentes por día (`$in`). |
| `GET` | `/api/v1/promotions/supermarket/{id}` | Público | Lista todas las promociones activas pertenecientes a una sucursal determinada. |
| `GET` | `/api/v1/promotions/day/{day}` | Público | Filtra promociones activas según el día de la semana (`0 = Lunes` a `6 = Domingo`). |
| `POST` | `/api/v1/promotions/` | Admin (RBAC) | Publica una nueva promoción validando previamente la existencia de la sucursal asociada. |
| `PATCH` | `/api/v1/promotions/{id}/deactivate` | Admin (RBAC) | Ejecuta la Baja Lógica (`is_active: false`) preservando la integridad histórica. |

---

## 5. Esquema de Base de Datos NoSQL (`buscapromo_db`)

El modelo documental en MongoDB Atlas se organiza en tres colecciones (`users`, `supermarkets` y `promotions`), vinculadas referencialmente mediante identificadores BSON `ObjectId`:

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        string email UK
        string full_name
        string hashed_password
        string role "admin | user"
        boolean is_active
        datetime created_at
    }

    SUPERMARKETS {
        ObjectId _id PK
        string name
        string address
        string city
        float latitude
        float longitude
    }

    PROMOTIONS {
        ObjectId _id PK
        ObjectId supermarket_id FK
        string title
        string description
        float discount_percentage
        int[] applicable_days "0=Lunes .. 6=Domingo"
        boolean is_active
        datetime created_at
    }

    SUPERMARKETS ||--o{ PROMOTIONS : "posee (1:N)"
```

---

## 6. Guía de Instalación y Ejecución Local

### 6.1. Requisitos Previos

* Python 3.12 o superior.
* Node.js 20+ y gestor de paquetes `npm`.
* Clúster activo en MongoDB Atlas (o servidor MongoDB local).

### 6.2. Puesta en Marcha del Servidor Backend (Terminal 1)

```powershell
# 1. Ingresar al directorio del servidor
cd backend

# 2. Crear y activar el entorno virtual aislado en Windows PowerShell
python -m venv venv
Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force
.\venv\Scripts\Activate.ps1

# (Alternativa en Git Bash: source venv/Scripts/activate)

# 3. Instalar las dependencias exactas del servidor
pip install -r requirements.txt

# 4. Crear el archivo .env a partir de la plantilla y configurar MONGODB_URL y JWT_SECRET_KEY
Copy-Item .env.example .env

# 5. Ejecutar el script de poblado inicial (usuarios semilla, sucursales de Córdoba y promociones)
python seed.py

# 6. Iniciar el servidor ASGI con recarga en caliente en el puerto 8000
uvicorn main:app --reload
```

* **Servidor API:** `http://127.0.0.1:8000`
* **Documentación Interactiva (Swagger UI):** `http://127.0.0.1:8000/docs`

### 6.3. Puesta en Marcha del Cliente Frontend (Terminal 2)

```bash
# 1. En una nueva terminal paralela, ingresar al directorio del cliente web
cd frontend

# 2. Instalar las dependencias de Node.js
npm install

# 3. Verificar el tipado estricto de TypeScript y la compilación de producción
npm run build

# 4. Levantar el servidor de desarrollo de Vite en el puerto 5173
npm run dev
```

* **Aplicación Web Cliente:** `http://localhost:5173`

---

## 7. Credenciales de Prueba para Evaluación Académica (RBAC)

El script `seed.py` inyecta automáticamente dos perfiles de prueba para auditar la seguridad JWT y el Control de Acceso Basado en Roles (RBAC) (también disponibles mediante los botones de autocompletado rápido dentro del modal **"Iniciar Sesión"** en la interfaz):

| Rol en Sistema | Correo Electrónico | Contraseña | Permisos y Comportamiento Esperado |
| :--- | :--- | :--- | :--- |
| **Administrador (`admin`)** | `admin@buscapromo.com` | `AdminPassword2026!` | Acceso completo al Explorador y al Panel Backoffice (ABMC) para registrar sucursales, publicar ofertas y ejecutar bajas lógicas (`201 Created` / `200 OK`). |
| **Consumidor (`user`)** | `cliente@buscapromo.com` | `ClientePassword2026!` | Acceso autenticado al explorador geolocalizado. Cualquier intento de escritura administrativa es bloqueado por el servidor con código `403 Forbidden`. |