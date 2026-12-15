# Bitácora de Requerimientos y Auditoría IA — Sesión 19
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Sanitización de Entradas, Prevención de XSS e Inyecciones  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Limpieza manual de HTML y caracteres especiales  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> La verdad estuvo algo enredado hacerlo a mano porque no basta con quitar las etiquetas < > con una expresión regular simple y luego reemplazar caracteres uno por uno. Cuando probé mandar <script>alert('xss')</script>, la función borró las etiquetas pero dejó vivo el texto alert(&#39;xss&#39;) y lo respondió con 200 OK como si fuera un dato válido. Además, con javascript:alert(1) lo dejó pasar intacto porque no tenía signos de mayor o menor que. Es muy fácil que se te escape algún vector de ataque si no conoces todas las formas en que alguien puede meter código malicioso.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Sanitizador de entradas y escapes de salida JSON/HTML |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un Arquitecto de Software Senior especialista en APIs RESTful y Seguridad Web.
En un entorno con Python 3.10+ y FastAPI, necesito crear un endpoint POST en `/api/recurso` que reciba un JSON con el campo `dato` (string) validado con Pydantic.
Implementa una función de sanitización que elimine bloques completos de `<script>` y `<style>`, remueva etiquetas HTML, borre atributos de eventos inline (como `onload=` o `onerror=`), elimine esquemas peligrosos como `javascript:` o `data:`, y escape los caracteres HTML restantes con `html.escape`.
Si el dato queda vacío después de limpiarlo, lanza una HTTPException con código 400 Bad Request ("Dato vacio").
Devuelve únicamente el código funcional en Python listo para guardar en `app_ia.py`, sin explicaciones extra.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
import html
import re
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI(title="API Cientifico")

class PayloadRequest(BaseModel):
    dato: str

def limpiar_y_escapar(texto: str) -> str:
    # 1. Eliminar bloques completos de script y style
    sin_script = re.sub(r"(?is)<(script|style)[^>]*>.*?</\1>", "", texto)
    # 2. Eliminar etiquetas HTML completas
    sin_tags = re.sub(r"<[^>]+>", "", sin_script)
    # 3. Remover atributos de eventos maliciosos inline comunes (ej. onload=, onerror=)
    sin_eventos = re.sub(r"(?i)\b(on\w+)\s*=.*", "", sin_tags)
    # 4. Eliminar esquemas de URI maliciosos como javascript: o data:
    sin_esquemas = re.sub(r"(?i)(javascript|data)\s*:", "", sin_eventos)
    # 5. Escapar caracteres HTML remanentes
    return html.escape(sin_esquemas.strip(), quote=True)

@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest):
    if not payload.dato.strip():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Dato vacio",
        )
    limpio = limpiar_y_escapar(payload.dato)
    if not limpio:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Dato vacio",
        )
    return {"status": "success", "mensaje": f"Procesado: {limpio}"}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de inyección de scripts en payloads

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

  === Evaluando app_artesano en http://127.0.0.1:8033 ===
Entrada: 'hola normal'                       -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: hola normal'}
Entrada: "<script>alert('xss')</script>"     -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: alert(&#39;xss&#39;)'}
Entrada: '<img src="x" onerror="alert(1)">'  -> HTTP 400 | Respuesta: {'detail': 'Dato vacio'}
Entrada: '<svg onload=alert(1)>texto</svg>'  -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: texto'}
Entrada: 'javascript:alert(1)'               -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: alert(1)'}
Entrada: {} (falta 'dato')           -> HTTP 422 | Respuesta: {'detail': [{'type': 'missing', 'loc': ['body', 'dato'], 'msg': 'Field required', 'input': {}}]}
✅ [app_artesano] Prueba exitosa.

=== Evaluando app_ia en http://127.0.0.1:8034 ===
Entrada: 'hola normal'                       -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: hola normal'}
Entrada: "<script>alert('xss')</script>"     -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: alert(&#x27;xss&#x27;)'}
Entrada: '<img src="x" onerror="alert(1)">'  -> HTTP 400 | Respuesta: {'detail': 'Dato vacio'}
Entrada: '<svg onload=alert(1)>texto</svg>'  -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: texto'}
Entrada: 'javascript:alert(1)'               -> HTTP 200 | Respuesta: {'status': 'success', 'mensaje': 'Procesado: alert(1)'}
Entrada: {} (falta 'dato')           -> HTTP 422 | Respuesta: {'detail': [{'type': 'missing', 'loc': ['body', 'dato'], 'msg': 'Field required', 'input': {}}]}
✅ [app_ia] Prueba exitosa.

✅ PRUEBA EXITOSA — Resumen de auditoría Fase 3:
✅ [x] Respuestas semánticas correctas (200 OK, 400 Bad Request, 422 Unprocessable Entity).
✅ [x] No existen respuestas HTTP 500 Internal Server Error capturadas.
✅ [x] Encabezados Content-Type: application/json correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al correr las pruebas automáticas vi que la IA sí bloqueó bien <script>alert('xss')</script> y <img src="x" onerror="alert(1)"> regresando un 400 Bad Request, pero tuvo una falla con javascript:alert(1): nada más le borró la palabra javascript: y dejó pasar alert(1) con un 200 OK como si fuera texto normal, en lugar de rechazar el intento de inyección con un 400 Bad Request. También faltó que cuando detecte patrones maliciosos rechace directo la petición (400 o 422) en vez de recortar el texto y procesarlo a medias. Para corregirlo, en lugar de solo borrar el esquema javascript:, se debe validar si el texto contiene patrones de inyección antes de limpiar y lanzar directamente un HTTPException(status_code=400, detail="Payload malicioso detectado")

---
**Firma digital:** [AlexMora15]
