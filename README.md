# REST API Dockerizada con Node.js, Express, Prisma y PostgreSQL
Este proyecto es una REST API desarrollada con Node.js, Express y Prisma ORM, empaquetada e integrada utilizando Docker y Docker Compose junto con un contenedor de PostgreSQL para pruebas y despliegue local o en la nube.
---
## 🛠️ Tecnologías Utilizadas
* **Node.js**: Entorno de ejecución de JavaScript.
* **Express**: Framework web para Node.js.
* **Prisma**: ORM para gestión e interacción con la base de datos.
* **PostgreSQL**: Base de datos relacional.
* **Docker & Docker Compose**: Contenerización y orquestación de servicios.
---
## 📁 Estructura del Proyecto
```text
.
├── src/                    # Código fuente de la API
├── prisma/                 # Esquema y migraciones de Prisma
├── .dockerignore           # Archivos excluidos del contenedor
├── Dockerfile              # Configuración de la imagen Docker de la API[cite: 1]
├── docker-compose.yml      # Orquestación de servicios (API + PostgreSQL)[cite: 1]
├── package.json            # Dependencias y scripts del proyecto[cite: 1]
└── README.md               # Documentación del proyecto
