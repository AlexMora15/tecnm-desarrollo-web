# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Contenedorización Básica con Docker y Dockerfiles  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Escribir Dockerfile manual para la aplicación web  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Una de las dificultades que tuve fue entender cómo hacer el Dockerfile, porque al principio no sabía bien qué instrucciones tenía que poner para que mi aplicación funcionara. También se me complicó un poco saber cómo instalar las dependencias y configurar el puerto. Después de revisar el código y entender para qué servía cada instrucción, pude comprender mejor cómo funciona Docker y cómo se prepara una aplicación para ejecutarse dentro de un contenedor.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Multi-stage build optimizado para Python/PHP en producción |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto:
Estoy realizando una práctica de Desarrollo de
Aplicaciones Web utilizando Python y FastAPI.

Rol:
Actúa como un programador que tiene experiencia
utilizando Docker y creando aplicaciones web.

Especificación:
Necesito crear un Dockerfile para mi aplicación
FastAPI que permita instalar las dependencias,
configurar el puerto 8000 y ejecutar la aplicación.

También quiero que utilice varias etapas para
que la imagen final sea más ligera y segura.

Output:
Genera un Dockerfile sencillo, funcional y
ordenado, con comentarios fáciles de entender.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
# Primera etapa: instalar dependencias
FROM python:3.11-slim AS builder

WORKDIR /app

# Copiamos las dependencias
COPY requirements.txt .

# Instalamos las librerias
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# Segunda etapa: ejecutar la aplicacion
FROM python:3.11-slim

WORKDIR /app

# Copiamos las librerias instaladas
COPY --from=builder /install /usr/local

# Copiamos los archivos del proyecto
COPY . .

# Creamos un usuario sin permisos de administrador
RUN useradd --create-home usuario
USER usuario

# Puerto de la aplicacion
EXPOSE 8000

# Iniciamos FastAPI
CMD ["uvicorn", "app_ia:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de construcción e inspección de imagen Docker

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.
=== AUDITORÍA CÓDIGO ARTESANO ===
Artesano responde: HTTP 200 - {'status': 'success', 'mensaje': 'Procesado: Prueba Artesano'}

=== AUDITORÍA CÓDIGO CIENTÍFICO (IA) ===
IA responde: HTTP 200 - {'status': 'success', 'mensaje': 'Procesado de forma segura: Prueba IA Optimizada', 'entorno': 'produccion'}

PASO ✅ - Ambas APIs han sido auditadas de forma segura y sin colisiones de puerto.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar el código que me dio la IA, noté que era importante comprobar que la aplicación no tuviera errores al ejecutarse. También identifiqué que faltaba revisar el código HTTP 201, que se utiliza cuando se crea un recurso. Para mejorar la seguridad del Dockerfile, agregué un usuario sin permisos de administrador, ya que así la aplicación no necesita ejecutarse como root. Todavía falta realizar las pruebas para comprobar que todo funcione correctamente.

---
**Firma digital:** [Alex]
