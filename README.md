# Velaris

Proyecto con un backend Spring Boot y un frontend Angular.

## Requisitos

- JDK 21
- Node.js compatible con Angular 22 (Node.js 22.22.3 o posterior, o una versión compatible de la rama 24)
- npm
- MySQL 8 o posterior para ejecutar el backend

## Estructura

```text
velaris/
├── backend/       # Spring Boot, Maven Wrapper y código Java
├── frontend/      # Aplicación Angular
├── README.md
└── .gitignore
```

## Configurar y ejecutar el backend

El backend usa MySQL. Crea una base de datos llamada `velaris` y configura las variables de entorno antes de arrancarlo:

```bash
export DB_URL='jdbc:mysql://localhost:3306/velaris'
export DB_USERNAME='tu_usuario'
export DB_PASSWORD='tu_contraseña'
cd backend
./mvnw spring-boot:run
```

También puedes usar `DB_URL`, `DB_USERNAME` y `DB_PASSWORD` para conectarte a otra instancia. No guardes credenciales reales en el repositorio.

Para ejecutar los tests del backend:

```bash
cd backend
./mvnw test
```

Los tests usan una base H2 en memoria y no requieren una instancia de MySQL.

## Configurar y ejecutar el frontend

```bash
cd frontend
npm ci
npm start
```

Angular estará disponible en <http://localhost:4200/>.

Para compilarlo:

```bash
cd frontend
npm run build
```
