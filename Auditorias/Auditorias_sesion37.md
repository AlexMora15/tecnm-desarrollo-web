# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Pruebas Automatizadas E2E con Postman / Newman CLI  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Colección de pruebas Postman con aserciones JS  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> La principal dificultad al validar campos y procesar peticiones de manera manual (sin usar esquemas automáticos ni frameworks de validación) consiste en escribir código repetitivo y propenso a errores para limpiar las entradas (ej. eliminar espacios con .strip()), validar límites de longitud y controlar manualmente el lanzamiento de excepciones para mapearlas a códigos HTTP específicos. Además, sin un framework de serialización, el formateo manual del JSON y la consistencia en el encabezado Content-Type: application/json incrementan la complejidad del desarrollo.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Ejecución automatizada de suite E2E en CLI con Newman |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un Ingeniero de Software Senior especialista en APIs y Seguridad. Desarrolla una aplicación con FastAPI que contenga:
1. Un esquema Pydantic para validar un objeto con un atributo 'dato' de tipo string (con longitud entre 1 y 100 caracteres).
2. Un endpoint POST en `/api/recurso` que valide de manera estricta que el valor de 'dato' no consista únicamente de espacios vacíos, devolviendo un error HTTP 400 Bad Request si es inválido, y un HTTP 201 Created si es exitoso.
3. Endpoints GET para `/health`, `/api/recursos` y `/` que retornen códigos HTTP estándar 200 OK y respuestas JSON.
Proporciona exclusivamente el código limpio y listo para ser guardado con %%writefile app_ia.py.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
%%writefile app_ia.py
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

app = FastAPI(
    title="API Cientifico - Sesion 37",
    description="Pruebas automatizadas E2E",
    version="1.0"
)

class PayloadRequest(BaseModel):
    dato: str = Field(..., min_length=1, max_length=100)

recursos = []

@app.get("/")
def inicio():
    return {"mensaje": "API funcionando correctamente"}

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/api/recurso", status_code=status.HTTP_201_CREATED)
def crear_recurso(payload: PayloadRequest):
    # Validación manual para dato con solo espacios en blanco (Prueba 5)
    if not payload.dato.strip():
        raise HTTPException(status_code=400, detail="El dato no puede contener solo espacios vacíos")
    
    recursos.append(payload.dato)
    return {"status": "success", "mensaje": f"Procesado: {payload.dato}"}

@app.get("/api/recursos")
def obtener_recursos():
    return recursos

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas integrales de flujo completo de usuario


=== AUDITORIA SESION 37 ===
HTTP servidor: 200
HTTP crear recurso: 201
HTTP consultar: 200
Recursos: ['Hola Alejandro']
HTTP dato vacio: 422
HTTP espacios: 400
HTTP ruta inexistente: 404
Content-Type: application/json

✅ AUDITORIA COMPLETADA


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> La principal dificultad al validar campos a mano radica en la complejidad de gestionar de forma robusta las cadenas vacías o con múltiples espacios en blanco (" ") sin usar esquemas de validación formales. En el enfoque manual (Artesano), se debe desinfectar y validar el string usando .strip() de manera repetitiva para cada campo, lo cual incrementa la posibilidad de errores humanos y la duplicidad de código. Además, manejar manualmente las excepciones para devolver códigos de estado HTTP precisos (como 400 Bad Request o 422 Unprocessable Entity) requiere de un control de flujo muy detallado que se vuelve insostenible a medida que la API crece.

---
**Firma digital:** [AlexMora15]
