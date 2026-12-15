# Bitácora de Requerimientos y Auditoría IA — Sesión 18
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Rate Limiting, Throttling y Prevención de Abuso  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Contador manual de peticiones por IP en memoria  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Lo que más se me complicó al hacerlo a mano fue llevar la cuenta del tiempo de cada IP usando listas y `time.time()`, porque en cada petición tenía que estar borrando los tiempos viejos que ya pasaban de los 10 segundos para que no se atorara el contador. También noté que si el servidor bloquea al usuario con error `429`, la versión manual no le avisa cuánto tiempo tiene que esperar (`Retry-After`) ni cuántas oportunidades le quedan, y si entran varias peticiones al mismo tiempo se puede descontrolar el diccionario en memoria.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Rate Limiter deslizante con encabezados Retry-After |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Necesito que hagas el código para un endpoint POST /api/recurso que reciba un modelo Pydantic PayloadRequest(dato: str) y controle el límite de peticiones por IP en memoria:
- Que solo deje pasar máximo 5 peticiones cada 10 segundos por IP (ventana deslizante).
- Usa collections.deque y threading.Lock para que no haya problemas si llegan varias peticiones juntas, y borra del diccionario las IPs que ya no tengan registros activos.
- Saca la IP del encabezado X-Forwarded-For si existe, o si no de request.client.host.
- Si se pasa de las 5 peticiones, regresa un error HTTP 429 con el mensaje "Demasiadas peticiones", los segundos que faltan en retry_after y los encabezados Retry-After, X-RateLimit-Limit, X-RateLimit-Remaining y X-RateLimit-Reset.
- Si el campo dato viene vacío o con puros espacios, regresa HTTP 400 ("Dato vacio").
- Si todo está bien, regresa HTTP 200 con status "success" y cuántas peticiones le quedan.

Dame solo el código limpio listo para guardarse en app_ia.py.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
import math
import threading
import time
from collections import deque
from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse
from pydantic import BaseModel

app = FastAPI(title="API Cientifico - Sliding Window Optimizado")

MAX_PETICIONES = 5
VENTANA = 10  # segundos

_lock = threading.Lock()
_ventanas_ip: dict[str, deque[float]] = {}


class PayloadRequest(BaseModel):
    dato: str


def _obtener_ip(request: Request) -> str:
    forwarded_for = request.headers.get("x-forwarded-for")
    if forwarded_for:
        primera_ip = forwarded_for.split(",")[0].strip()
        if primera_ip:
            return primera_ip
    return request.client.host if request.client else "unknown"


def _evaluar_limite(ip: str, ahora: float) -> tuple[bool, int, int, int]:
    """
    Evalúa ventana deslizante por IP con limpieza de entradas expiradas.
    Retorna: (permitido, restantes, retry_after_seg, reset_epoch)
    """
    with _lock:
        cola = _ventanas_ip.get(ip)
        limite_inferior = ahora - VENTANA

        if cola:
            while cola and cola[0] <= limite_inferior:
                cola.popleft()
            if not cola:
                del _ventanas_ip[ip]
                cola = None

        if cola and len(cola) >= MAX_PETICIONES:
            espera = (cola[0] + VENTANA) - ahora
            retry_after = max(1, math.ceil(espera))
            reset_epoch = math.ceil(cola[0] + VENTANA)
            return False, 0, retry_after, reset_epoch

        if cola is None:
            cola = deque()
            _ventanas_ip[ip] = cola

        cola.append(ahora)
        restantes = max(0, MAX_PETICIONES - len(cola))
        reset_epoch = math.ceil(cola[0] + VENTANA)
        return True, restantes, 0, reset_epoch


@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest, request: Request):
    ip = _obtener_ip(request)
    ahora = time.time()

    permitido, restantes, retry_after, reset_epoch = _evaluar_limite(ip, ahora)
    headers_base = {
        "X-RateLimit-Limit": str(MAX_PETICIONES),
        "X-RateLimit-Remaining": str(restantes),
        "X-RateLimit-Reset": str(reset_epoch),
    }

    if not permitido:
        headers_429 = {
            **headers_base,
            "Retry-After": str(retry_after),
        }
        return JSONResponse(
            status_code=status.HTTP_429_TOO_MANY_REQUESTS,
            content={
                "detail": "Demasiadas peticiones",
                "retry_after": retry_after,
            },
            headers=headers_429,
        )

    if not payload.dato.strip():
        return JSONResponse(
            status_code=status.HTTP_400_BAD_REQUEST,
            content={"detail": "Dato vacio"},
            headers=headers_base,
        )

    return JSONResponse(
        status_code=status.HTTP_200_OK,
        content={
            "status": "success",
            "mensaje": f"Procesado: {payload.dato}",
            "remaining": restantes,
        },
        headers=headers_base,
    )
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de ráfaga masiva y bloqueo temporal (HTTP 429)

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.


==================== AUDITORÍA FASE 3: API Artesano ====================
✅ 422 Unprocessable Entity | Content-Type: application/json
✅ 400 Bad Request | Content-Type: application/json
✅ Ráfaga probada -> 200 OK: 4 | 429 Too Many Requests: 4 | Sin errores 500 | Content-Type JSON correcto
Esperando 11s a que venza la ventana de tiempo...
✅ Recuperación tras ventana: 200 | {'status': 'success', 'mensaje': 'Procesado: despues-ventana'}

==================== AUDITORÍA FASE 3: API IA ====================
✅ 422 Unprocessable Entity | Content-Type: application/json
✅ 400 Bad Request | Content-Type: application/json
✅ Ráfaga probada -> 200 OK: 4 | 429 Too Many Requests: 4 | Sin errores 500 | Content-Type JSON correcto
Esperando 11s a que venza la ventana de tiempo...
✅ Recuperación tras ventana: 200 | {'status': 'success', 'mensaje': 'Procesado: despues-ventana', 'remaining': 4}

✅ TODAS LAS PRUEBAS DE FASE 3 PASARON CORRECTAMENTE.


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> En la primera versión de la IA, cuando una IP ya no tenía peticiones recientes, su entrada vacía se quedaba guardada en el diccionario en lugar de borrarse, lo que a la larga gastaría memoria RAM si entran muchas IPs diferentes. Además, si alguien manda un encabezado X-Forwarded-For falso cuando no hay un proxy real delante, podría hacerse pasar por otra IP para saltarse el límite. Lo corregimos agregando del _ventanas_ip[ip] para limpiar la memoria cuando la cola queda vacía y revisando con las pruebas de ráfaga que los códigos 429 y 200 salieran bien.

---
**Firma digital:** [AlexMora15]
