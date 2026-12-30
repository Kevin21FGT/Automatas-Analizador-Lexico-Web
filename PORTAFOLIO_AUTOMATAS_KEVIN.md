# Proyecto Final — Lenguajes Formales y Autómatas (Portafolio de Kevin Fuentes)

Aplicación web para registrar usuarios con foto, iniciar sesión (contraseña, reconocimiento facial o QR de la credencial) y hacer **análisis léxico** de archivos `.txt` en 5 idiomas, con reporte en PDF enviado por correo o WhatsApp.

Proyecto final del curso **Lenguajes Formales y Autómatas** (Ingeniería en Sistemas, Universidad Mariano Gálvez de Guatemala, 2026). **Proyecto en equipo**, con Osman como líder del grupo. Esta es una copia de mi rama de trabajo (`rama_Kevin`) para mi portafolio. La guía completa de instalación del equipo está en [`README.md`](README.md).

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | EJS, HTML, CSS y JavaScript (responsivo, modo claro y oscuro) |
| Backend | Bun 1.3, Express 5 |
| Base de datos | MySQL (8 tablas) |
| Servicios | Correo SMTP, WhatsApp (Wawp y Green-API), Google reCAPTCHA, face-api.js |
| Seguridad | bcrypt, JWT, reCAPTCHA, bitácora de accesos, consultas parametrizadas, límite de intentos, protección CSRF |
| Contenedores | Docker y Docker Compose |

## Mi parte en el proyecto

Estos puntos salen de mis commits en `rama_Kevin`:

**Análisis léxico**
- Integración del analizador (autómata AFD, expresiones regulares y reglas por idioma): palabras, nombres, raíces, patrones (correo, URL, fecha, teléfono, moneda) y reporte en PDF.
- Mejoras para textos largos: probado con un libro de más de 800 000 caracteres en 1,3 s.
- Historial de los últimos 5 análisis, guardado en memoria de la sesión (sin MySQL).

**Autenticación y seguridad**
- Registro con foto y validación de todos los campos.
- Login con rostro: guía en el navegador con semáforo de posición y luz, y verificación más rápida.
- API REST con JWT, guía en `docs/api-jwt.md` y colección de Postman.
- reCAPTCHA v2 y v3, bitácora de accesos auditable y límite de intentos por usuario y por IP.
- Protección contra CSRF, cabeceras de seguridad y páginas de error sin detalles internos (criterios OWASP).
- Solo el administrador puede activar, desactivar o borrar usuarios.

**Envío de reportes y credencial**
- Envío por WhatsApp con Wawp y Green-API, con el estado de entrega por webhook.
- Credencial con QR en PDF, con logo, enviada por correo o WhatsApp.

**Interfaz**
- Diseño con la regla de color 60-30-10, modo claro, oscuro y automático.
- Diseño adaptable a computadora, tablet, Android e iOS.

**Base de datos, pruebas e infraestructura**
- Script SQL de la base de datos y diagrama entidad-relación en PDF (8 tablas).
- 102 pruebas automáticas con `bun test` (caja blanca y caja negra).
- `Dockerfile`, `docker-compose.yml` y `.env.example`; guía de compilación en el README.

## Cómo correrlo

Las instrucciones completas están en [`README.md`](README.md). En resumen:

```bash
cp .env.example .env     # llenar los valores
bun install
bun run dev
bun test
```

Los valores del `.env` (base de datos, correo, WhatsApp, claves) **no están en este repositorio**.

## Nota

Este repositorio no contiene contraseñas ni datos reales de usuarios.
