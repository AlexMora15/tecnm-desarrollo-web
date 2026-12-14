# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Arquitectura Single Page Application (SPA) Ligera  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Ruteador JavaScript por Hash (#route) manual  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Se me complicó entender cómo cambiar de una sección a otra sin recargar la página. También tuve dificultades al manejar las rutas y validar los datos, porque cualquier error podía hacer que la aplicación no funcionara correctamente.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | SPA completa interactuando con la API backend REST |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto:
Estoy trabajando con Python y FastAPI.

Rol:
Actúa como un programador experto en aplicaciones web.

Especificación:
Necesito crear una API para una aplicación SPA
que permita consultar y enviar información.

También debe validar los datos y manejar
correctamente los errores HTTP.

Output:
Genera código Python sencillo y funcional
utilizando FastAPI y Pydantic.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="API Sesion 36")

class PayloadRequest(BaseModel):
    dato: str = Field(min_length=1, max_length=100)

@app.get("/")
def inicio():
    return {
        "mensaje": "API funcionando correctamente"
    }

@app.get("/api/recurso")
def obtener_recurso():
    return {
        "status": "success",
        "datos": ["Inicio", "Productos", "Contacto"]
    }

@app.post("/api/recurso")
def procesar(payload: PayloadRequest):

    dato = payload.dato.strip()

    if not dato:
        raise HTTPException(
            status_code=400,
            detail="El dato no puede estar vacio"
        )

    return {
        "status": "success",
        "mensaje": f"Procesado: {dato}"
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de navegación sin recarga de página (No-Reload)

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.
✅ Archivo 'auditorias/auditoria_sesion36.md' generado con éxito con todos los checks completados
### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar el código de la IA, noté que era importante validar los datos para evitar errores. Utilicé Pydantic para detectar información incorrecta y devolver el error 422.

También agregué una validación para evitar que se acepten datos vacíos, utilizando el error 400. Así la API puede manejar mejor las peticiones.

---
**Firma digital:** [AlexMora15]
