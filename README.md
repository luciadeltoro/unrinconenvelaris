# unrinconenvelaris

**Un rincón en Velaris** es una red social y foro privado para un club de lectura. Sus integrantes pueden compartir sus lecturas, gestionar su biblioteca y organizar las quedadas mensuales.

## Tecnologías

- **Backend:** Java 21, Spring Boot 4.2.1, Maven y Spring Data JPA.
- **Frontend:** Angular 22, TypeScript y Node.js.
- **Base de datos:** MySQL 8 o posterior. Los tests del backend usan H2 en memoria.

## Requisitos

- JDK 21
- Node.js compatible con Angular 22 (22.22.3 o posterior, o una versión compatible de la rama 24)
- npm
- MySQL 8 o posterior

## Ejecutar el backend

Crea una base de datos llamada `unrinconenvelaris` en MySQL y configura las credenciales mediante variables de entorno:

```bash
export DB_URL='jdbc:mysql://localhost:3306/unrinconenvelaris'
export DB_USERNAME='tu_usuario'
export DB_PASSWORD='tu_contraseña'
cd backend
./mvnw spring-boot:run
```

El backend estará disponible en <http://localhost:8080/>. No guardes credenciales reales en el repositorio.

Para ejecutar los tests del backend:

```bash
cd backend
./mvnw test
```

## Ejecutar el frontend

En otra terminal:

```bash
cd frontend
npm ci
npm start
```

El frontend estará disponible en <http://localhost:4200/>.

Para compilarlo:

```bash
cd frontend
npm run build
```
