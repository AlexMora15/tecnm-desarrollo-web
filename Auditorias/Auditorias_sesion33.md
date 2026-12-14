# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Servidores ASGI / WSGI en Producción (Uvicorn / Nginx)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de ejecución con múltiples workers  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> En esta fase se me complicó entender cómo funcionan los servidores y cómo configurar varios workers para atender diferentes peticiones. También tuve dificultades al validar los datos manualmente, porque un pequeño error en el código puede hacer que la aplicación no funcione correctamente.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Proxy inverso Nginx canalizando tráfico hacia Uvicorn |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
```
Contexto:
Estoy trabajando con Python y FastAPI.

Rol:
Actúa como un programador experto en servidores web.

Especificación:
Necesito crear una API que funcione con Uvicorn,
valide los datos y maneje errores HTTP.

También debe estar preparada para trabajar
con varios workers y un proxy Nginx.

Output:
Genera código Python sencillo y funcional,
utilizando FastAPI y Pydantic.

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
import os
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="API Sesion 33")

APP_ENV = os.getenv("APP_ENV", "development")

class PayloadRequest(BaseModel):
    dato: str = Field(min_length=1, max_length=100)

@app.get("/")
def inicio():
    return {
        "mensaje": "API funcionando",
        "entorno": APP_ENV
    }

@app.get("/health")
def health():
    return {"status": "OK"}

@app.post("/api/recurso")
def procesar(payload: PayloadRequest):

    if not payload.dato.strip():
        raise HTTPException(
            status_code=400,
            detail="El dato no puede estar vacio"
        )

    return {
        "status": "success",
        "mensaje": f"Procesado: {payload.dato}"
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de manejo de concurrencia y conexiones sostenidas

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.

=== AUDITORIA: EL ARTESANO ===
HTTP correcto: 200
HTTP dato vacio: 400
HTTP campo faltante: 422
Peticiones exitosas: 20 /20
✅ AUDITORIA COMPLETADA

=== AUDITORIA: EL CIENTIFICO ===
HTTP correcto: 200
HTTP dato vacio: 422
HTTP campo faltante: 422
Peticiones exitosas: 20 /20
✅ AUDITORIA COMPLETADA

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar el código generado por la IA, noté que era importante validar los datos para evitar errores. Para corregirlo utilicé Pydantic, que permite detectar información incorrecta y devolver el error 422.

También agregué una validación para que los datos que solo contienen espacios sean rechazados con el error 400.

Aprendí que la inteligencia artificial ayuda bastante a programar, pero siempre debemos revisar el código porque puede tener errores o faltarle seguridad.

---
**Firma digital:** [AlexMora15]
