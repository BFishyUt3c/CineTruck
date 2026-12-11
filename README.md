# CineTrack 🎬 | Proyecto académico de Cloud Computing (UTEC)

Plataforma web para registrar películas vistas, escribir reseñas y participar en foros de cine. Construida con **arquitectura de 5 microservicios** (usuarios, películas, foros, orquestador y analítica), contenedores Docker y desplegada en AWS.

## 1. Diagrama Arquitectura de Solución 
<p align="center">
  <img width="300" alt="Tradicional vs digital" src="https://github.com/user-attachments/assets/f7350491-79c4-4dca-8fa6-246b15c8c232" />
</p>

## 2. Funcionalidades

- Registro, autenticación (Basic Auth), roles y películas vistas (MS1).
- Catálogo de películas, actores, directores, géneros y reseñas (MS2).
- Foros con hilos, publicaciones y chat en tiempo real con WebSockets (MS3).
- Orquestador que combina la información de MS1, MS2 y MS3 (MS4).
- Estadísticas analíticas con consultas SQL en AWS Athena (MS5).
- Ingesta de datos hacia S3 y catálogo con AWS Glue.
- Generación de datos de prueba (20 000 usuarios y 20 000 películas).

## 3. Stack

- **Frontend:** React + Vite
- **Backend:** Python (FastAPI), JavaScript (Node.js, Fastify), Java (Spring Boot)
- **Bases de datos:** PostgreSQL, MySQL, MongoDB
- **Contenedores:** Docker, Docker Compose
- **AWS:** EC2, Application Load Balancer, API Gateway, Amplify, S3, Glue, Athena
- **Arquitectura:** microservicios con APIs REST

## 4. Ejecutar
```bash
# Clonar
git clone https://github.com/BFishyUt3c/CineTruck.git
cd CineTruck

# Copiar plantilla de entorno y completar valores
cp .env.example .env

# Levantar servicios
docker compose up --build

# Sembrar datos (Linux/Mac)
./seed-all.sh
# Windows (PowerShell)
powershell -File seed-all.ps1
```
## 5. Estado del proyecto

El despliegue ya no está activo debido a la desactivación de la cuenta académica de AWS, pero el código sigue disponible y los microservicios se pueden ejecutar localmente con Docker Compose. 

