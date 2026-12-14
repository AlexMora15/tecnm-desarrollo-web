# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Integración Frontend: Fetch API y JavaScript Asíncrono  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Petición fetch() manual con async/await en navegador  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Se me complicó un poco entender cómo funcionan las peticiones con fetch() y async/await. También tuve problemas al revisar los errores, porque si escribía algo mal, el código dejaba de funcionar.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Manejador de respuestas JSON y renderizado en DOM |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto:
Estoy trabajando con Python y FastAPI.

Rol:
Actúa como un programador experto en APIs.

Especificación:
Necesito crear una API que reciba datos,
los valide y devuelva respuestas JSON.

También debe manejar errores HTTP y permitir
peticiones desde JavaScript con fetch().

Output:
Genera código Python sencillo y funcional
utilizando FastAPI y Pydantic.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel, Field

app = FastAPI(title="API Sesion 34")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5500"],
    allow_methods=["GET", "POST"],
    allow_headers=["Content-Type"]
)

class PayloadRequest(BaseModel):
    dato: str = Field(min_length=1, max_length=100)

@app.get("/health")
def health():
    return {"status": "OK"}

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
*Pruebas ejecutadas:* Pruebas de captura de errores de red y HTTP 4xx/5xx

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.
=== AUDITORIA SESION 34 ===
HTTP correcto: 200
HTTP dato vacio: 400
HTTP campo faltante: 422
Content-Type: application/json
HTTP ruta inexistente: 404
✅ AUDITORIA COMPLETADA
### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar el código de la IA, me di cuenta de que era importante validar los datos para evitar errores. Utilicé Pydantic para detectar información incorrecta con el error 422 y agregué una validación para rechazar datos vacíos con el error 400.

También aprendí que no debemos confiar completamente en el código generado por la IA, porque puede tener errores.

---
**Firma digital:** [AlexMora15]
