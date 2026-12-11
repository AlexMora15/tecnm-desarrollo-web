

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Lectura y emisión manual de encabezados HTTP  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> # Bitácora de Requerimientos y Auditoría IA — Sesión 03
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Headers, Content-Type y Negociación de Contenido  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Lectura y emisión manual de encabezados HTTP  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Invariantes de negociación (Content-Type vs Accept) |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Oye IA, ayúdame con mi práctica de programación web en FastAPI para manejar bien los headers y la negociación de contenido en POST /api/recurso.
Necesito que el código haga esto sin fallar:
- Que revise primero el header Content-Type de la petición; si no trae "application/json" (por ejemplo si mandan text/plain), que lo rechace de una vez con error 415 Unsupported Media Type.
- Que lea el cuerpo de la petición y lo valide con un esquema Pydantic (PayloadRequest con dato: str); si el JSON viene mal armado o el dato viene vacío o con puros espacios, que regrese 400 Bad Request (sin tirar errores 500).
- Si todo viene bien, que responda con 200 OK en JSON y mande explícitamente los encabezados Content-Type: application/json, X-Content-Negotiation: Verified y Cache-Control: no-store.
Pásame puro código limpio en Python listo para guardar en app_ia.py, sin explicaciones largas.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, Request, HTTPException, status, Response
from pydantic import BaseModel
import json

app = FastAPI(title="API Cientifico Optimizado")


class PayloadRequest(BaseModel):
    dato: str


@app.post("/api/recurso")
async def procesar_recurso_optimizado(request: Request):
    # 1. Validar estrictamente el Content-Type
    content_type = request.headers.get("content-type", "")
    if "application/json" not in content_type:
        raise HTTPException(
            status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE,
            detail=f"Content-Type '{content_type}' no soportado. Debe ser 'application/json'."
        )

    # 2. Parsear y validar el cuerpo de la petición
    try:
        body_bytes = await request.body()
        body_data = json.loads(body_bytes)
        payload = PayloadRequest(**body_data)
    except Exception:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Estructura o formato JSON invalido"
        )

    # 3. Validar contenido del negocio
    if not payload.dato.strip():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Dato vacio"
        )

    # 4. Construir respuesta con encabezados de negociación exactos
    headers = {
        "Content-Type": "application/json",
        "X-Content-Negotiation": "Verified",
        "Cache-Control": "no-store"
    }

    contenido_respuesta = {
        "status": "success",
        "mensaje": f"Procesado: {payload.dato}"
    }

    return Response(
        content=json.dumps(contenido_respuesta),
        media_type="application/json",
        headers=headers,
        status_code=status.HTTP_200_OK
    )
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas con tipos de contenido no soportados (415)

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.
* === AUDITORÍA CRÍTICA WEB: SESIÓN 03 ===

[Prueba 1] Enviando JSON válido...
Respuesta 1: HTTP 200
Headers: {'date': 'Thu, 19 Nov 2026 16:12:40 GMT', 'server': 'uvicorn', 'content-type': 'application/json', 'x-content-negotiation': 'Verified', 'cache-control': 'no-store', 'content-length': '87'}
Cuerpo: {'status': 'success', 'mensaje': 'Procesado de manera cientifica: Prueba Test Harness'}
PASO 1 ✅ - Negociación de contenido correcta y headers validados.

[Prueba 2] Enviando tipo de contenido inválido (text/plain)...
Respuesta 2: HTTP 415
Cuerpo: {"detail":"Content-Type 'text/plain' no soportado. Debe ser 'application/json'."}
PASO 2 ✅ - El servidor rechazó correctamente el Content-Type no admitido con HTTP 415.

🚀 ¡TODAS LAS PRUEBAS DE AUDITORÍA PASARON CON ÉXITO!



### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al checar el código con las pruebas del Test Harness, vi que si no revisas el Content-Type antes de leer el JSON, cuando te mandan puro texto (text/plain) el servidor te avienta un error 422 genérico o hasta un 500 si falla al leer el JSON. Aparte, al principio faltaba mandar a fuerza los headers X-Content-Negotiation: Verified y Cache-Control: no-store para que el navegador no guarde en caché las respuestas. Lo arreglé revisando primero que venga application/json para soltar el 415, metiendo el try/except para regresar 400 si el JSON viene roto y poniendo los headers completos en el Response.

---
**Firma digital:** [AlexMora15]
