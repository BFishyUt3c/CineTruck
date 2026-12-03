# CineTruck

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker)](https://www.docker.com/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws)](https://aws.amazon.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb)](https://www.mongodb.com/)

Plataforma de cine construida con **arquitectura de microservicios**: usuarios, películas, foro y
un cuarto servicio, orquestados con `docker-compose` y con un frontend desplegado en la nube.

> ⚠️ **Nota de seguridad:** el repositorio contuvo un archivo `.env` con credenciales
> (`MS1_PASSWORD`). Antes de compartir este repo públicamente, elimínalo del historial, rotura la
> contraseña y usa `.env.example`. Ver [SEGURIDAD.md](./SEGURIDAD.md).

## 🏗️ Arquitectura

```
┌────────────────┐
│  Frontend      │  frontend-cloud/
│  (TypeScript)  │
└───────┬────────┘
        │ HTTP
┌───────▼───────────────────────────────────┐
│            docker-compose.yml              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Usuario  │ │ Películas│ │  Foro    │   │
│  │  (MS1)   │ │  (MS2)   │ │  (MS3)   │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘   │
│       └────────────┼────────────┘         │
│              ┌─────▼─────┐                │
│              │    MS4    │                │
│              └───────────┘                │
└────────────────────────────────────────────┘
```

## ✨ Funcionalidades

- Autenticación y gestión de usuarios (MS1).
- Catálogo y consulta de películas (MS2).
- Foro de comentarios/reseñas (MS3).
- Servicio complementario (MS4).
- Orquestación de contenedores con Docker Compose.
- Scripts de sembrado de datos (`seed-all.sh` / `seed-all.ps1`).
- Despliegue de frontend en la nube.

## 🛠️ Stack

- **Lenguaje:** TypeScript
- **Arquitectura:** microservicios + APIs REST
- **Contenedores:** Docker, Docker Compose
- **Base de datos:** MongoDB
- **Cloud:** AWS (despliegue del frontend y servicios)
- **Variables de entorno:** `.env` (plantilla recomendada: `.env.example`)

## 🚀 Ejecutar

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
