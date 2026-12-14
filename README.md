# 📍 Busca<span style="color:#3b82f6">promo</span> · Córdoba Capital
> **Trabajo Final Integrador (TFI)** · *Tecnicatura Universitaria en Programación (UTN)*  
> **Desarrolladores:** Gabriel Osvaldo Roqué & Milagros Abril Airalde
> **Link al repositorio Github:** https://github.com/Ozzetas/buscapromo
> **Link al video de defensa del proyecto:**

<br />

<div align="center">
  <!-- Badge personalizado de UTN y estado de la build -->
  <img src="https://img.shields.io/badge/UTN-Fis%-005ca9?style=for-the-badge&logo=education&logoColor=white" alt="UTN" />
  <img src="https://img.shields.io/badge/Estudio-Plan%202025-orange?style=for-the-badge" alt="Plan" />
  <img src="https://img.shields.io/badge/Entorno-MongoDB%20Atlas-green?style=for-the-badge&logo=mongodb" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Servidor-FastAPI-009688?style=for-the-badge&logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Cliente-React%20%2B%20TS-blue?style=for-the-badge&logo=react" alt="React" />
</div>

<br />

---

## 🚀 1. Descripción del Proyecto

**Buscapromo** es una plataforma web geolocalizada e interactiva diseñada para centralizar, buscar y validar promociones, ofertas bancarias y descuentos de supermercados de **Córdoba Capital** (Carrefour, Cordiez, Disco, Super Mami) en tiempo real. 

Utilizando un **Motor Geoespacial en memoria (Fórmula de Haversine)**, el sistema permite que los usuarios consulten ofertas vigentes en el día, calculando la distancia exacta a las sucursales físicas en un radio configurable de 1, 1.5, 3 o 5 km.

<br />

---

## 🛠️ 2. Especificación del Stack Tecnológico

| Componente | Tecnología | Versión | Justificación Técnica |
| :--- | :--- | :--- | :--- |
| **Base de Datos** | MongoDB Atlas | `v7.0` | Persistencia NoSQL flexible, ideal para días de vigencia dinámicos. |
| **Servidor API** | FastAPI + Uvicorn | `0.110.0` | Alto rendimiento ASGI asíncrono y documentación interactiva nativa. |
| **Seguridad** | PyJWT + Bcrypt | `2.8.0` | Criptografía stateless con tokens JWT y hashing adaptativo. |
| **Cliente Web** | React + Vite | `19.3` / `8.3` | Compilación veloz, reactividad y tipado estricto con **TypeScript**. |
| **Estilos** | Tailwind CSS v3 | `3.4` | Diseño Mobile-First y interfaces ágiles con **Lucide React** para iconos. |
| **HTTP Client** | Axios | `1.21` | Interceptores automáticos para inyección de token Bearer JWT. |

<br />

---

## 📂 3. Estructura de Directorios (Monorepo)


buscapromo/
│
├── .vscode/                     # Configuración compartida de entorno (Python + Tailwind)
│   ├── settings.json
│   └── tailwind.json
│
├── backend/                     # Capa del Servidor (FastAPI)
│   ├── api/                     # Controladores HTTP y routers de la API
│   ├── core/                    # Configuraciones, seguridad (JWT) y logger estructurado
│   ├── db/                      # Pool de conexión a MongoDB Atlas (Singleton)
│   ├── models/                  # Adaptador personalizado ObjectId para BSON
│   ├── repositories/            # Capa de Acceso a Datos y lógica de Haversine
│   ├── schemas/                 # Data Transfer Objects (DTOs Pydantic v2)
│   ├── .env.example             # Plantilla de variables de entorno
│   ├── requirements.txt         # Dependencias del servidor fijadas
│   └── seed.py                  # Script idempotente de poblado inicial de datos
│
└── frontend/                    # Capa del Cliente (React SPA)
    ├── src/
    │   ├── api/                 # Cliente de red centralizado (Axios) y servicios
    │   ├── components/          # Vistas (Explorer, Backoffice) y modales (Auth)
    │   ├── context/             # Estado de sesión global (AuthContext)
    │   ├── types/               # Contratos e interfaces TypeScript
    │   └── utils/               # Factores visuales (Supermarket Branding) y errores
    ├── tailwind.config.js       # Configuración de estilos visuales
    └── package.json             # Dependencias y scripts de Vite

## 🎯 4. Catálogo de Endpoints de la API (/api/v1)
## ⚙️ 5. Guía de Instalación y Ejecución Local
5.1. Requisitos Previos
Python 3.12 o superior instalado.

Node.js 20+ y gestor de paquetes npm.

Un clúster de MongoDB Atlas activo.

5.2. Puesta en marcha del Backend (Terminal 1)
Desde la carpeta raíz del proyecto, ejecute en su consola:

# 1. Moverse al directorio backend
cd backend

# 2. Crear y activar el entorno virtual aislado (Windows PowerShell)
python -m venv venv
Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force
.\venv\Scripts\Activate.ps1

# (Alternativa Git Bash: source venv/Scripts/activate)

# 3. Instalar dependencias requeridas
pip install -r requirements.txt

# 4. Crear configuración local
# Copiar el archivo .env.example a .env y colocar la URI real de MongoDB Atlas
Copy-Item .env.example .env

# 5. Ejecutar script de poblado y usuarios semilla (Córdoba)
python seed.py

# 6. Iniciar el servidor de desarrollo ASGI
uvicorn main:app --reload

El servicio iniciará en http://127.0.0.1:8000 y la documentación interactiva estará en /docs.

5.3. Puesta en marcha del Frontend (Terminal 2)
Abra una nueva consola independiente en su editor y ejecute:

# 1. Moverse al directorio del cliente
cd frontend

# 2. Instalar los paquetes del proyecto
npm install

# 3. Verificar el tipado y compilar
npm run build

# 4. Iniciar el servidor local de desarrollo de Vite
npm run dev

La interfaz del cliente estará disponible en http://localhost:5173.

🔒 6. Credenciales de Prueba (RBAC)
Para validar las políticas de control de acceso desde la interfaz, puede utilizar estas cuentas de prueba generadas por seed.py (también disponibles como botones de carga rápida en el modal de autenticación):

Rol           │ Correo Electrónico      │ Contraseña            │ Capacidades

Administrador │ admin@buscapromo.com    │ AdminPassword2026!    │ Acceso completo. Publica ofertas, registra sucursales y de baja
                                                                │ logica.
Consumidor    │ cliente@buscapromo.com  │ ClientePassword2026!  │ Busca y filtra por cercanía y días. Bloqueado en el Backoffice
                                                                │ (403).

