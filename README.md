# Práctica: Sesiones y Carrito de Compras

Implementación comparativa de gestión de estado (sesiones) y carrito de compras en tres plataformas: **PHP 8**, **ASP.NET Core 8** y **Java Spring Boot 3**.

**Materia:** Aplicaciones Web  
**Carrera:** Ingeniería de Software - UTEQ  
**Estudiante:** Fred Adrián Beltrán Montiel  
**Periodo:** 2025-2026

## 📋 Descripción

Un carrito de compras mínimo implementado en las tres plataformas del semestre, con tres operaciones sobre una sesión de servidor:

- Agregar un producto (nombre + precio) al carrito
- Eliminar un producto por su índice
- Vaciar el carrito completo

El objetivo es comparar el mecanismo de gestión de sesión, el manejo de cookies y sus flags de seguridad (HttpOnly, Secure, SameSite) en cada plataforma.

## 📁 Estructura del repositorio
├── php/         → PHP 8 con $_SESSION
├── aspnet/      → ASP.NET Core 8 con ISession
└── spring/      → Java / Spring Boot 3 con HttpSession
## 🟦 PHP 8

**Requisitos:** XAMPP (Apache + PHP 8.2+)

**Cómo ejecutar:**
1. Copiar la carpeta `php/` dentro de `htdocs` de XAMPP
2. Iniciar Apache desde el panel de XAMPP
3. Abrir en el navegador: `http://localhost/php/index.php`

**Mecanismo de sesión:** `$_SESSION` con cookie `PHPSESSID`, configurada con flags HttpOnly, Secure y SameSite=Strict mediante `ini_set()`.

## 🟩 ASP.NET Core 8

**Requisitos:** .NET 8 SDK

**Cómo ejecutar:**
cd aspnet
dotnet run

Abrir la URL que muestre la terminal (ej. `https://localhost:5001`)

**Mecanismo de sesión:** `ISession` con cookie `.AspNetCore.Session`. Los objetos complejos (`List<Producto>`) se serializan a JSON antes de guardarse en la sesión.

## 🟧 Java / Spring Boot 3

**Requisitos:** Java 21, Maven

**Cómo ejecutar:**
cd spring
./mvnw spring-boot:run

Abrir: `http://localhost:8080/carrito`

**Mecanismo de sesión:** `HttpSession` inyectada automáticamente en el controlador, con cookie `CARRITO_SESSION`. El modelo `Producto` implementa `Serializable`.

## 📊 Comparativa rápida

| Criterio | PHP 8 | ASP.NET Core 8 | Spring Boot 3 |
|---|---|---|---|
| Guardar objeto | `$_SESSION[k] = array(...)` | Serializar a JSON | `session.setAttribute()` directo |
| Cookie | `PHPSESSID` | `.AspNetCore.Session` | `CARRITO_SESSION` |
| Destruir sesión | `session_destroy()` | `Session.Clear()` | `session.invalidate()` |

(Tabla completa en el informe adjunto de la práctica)

## 📄 Informe completo

El informe con evidencias, capturas y respuestas a las preguntas de reflexión está disponible en este repositorio.
