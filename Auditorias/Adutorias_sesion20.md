# Bitácora de Requerimientos y Auditoría IA — Sesión 20
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Hito 2: API con Inyección de Dependencias, Auth JWT y RBAC  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Integración de autenticación y autorización en API  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Hacerlo a mano en app_artesano.py se vuelve medio tedioso porque tienes que leer el header Authorization: str = Header(None) a la brava, revisar si empieza con "Bearer ", hacer .split(" ") y rezar para que no truene con IndexError si mandan algo raro. Además, mezclar la validación del token, la revisión del rol (admin vs user) y la validación del dato todo junto en la misma función procesar_recurso hace que el código se vea amontonado y difícil de reutilizar si mañana agregas más rutas privadas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Contrato de seguridad y protección de rutas privadas |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un Arquitecto de Software Senior especialista en APIs RESTful y Seguridad Web.
En Python 3.10+ con FastAPI, implementa un endpoint POST en /api/recurso protegido con autenticación y control de acceso basado en roles (RBAC) usando inyección de dependencias con Depends y HTTPBearer.
Usa un diccionario USUARIOS_DB con tokens de ejemplo para roles "admin" y "user", valida que el token exista (401 Unauthorized), que el rol sea "admin" (403 Forbidden) y que el campo `dato` de Pydantic no esté vacío al hacer strip() (400 Bad Request), devolviendo 200 OK si todo es válido.
Entrega únicamente el código Python limpio y modular listo para guardar en app_ia.py, sin explicaciones extra.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from pydantic import BaseModel

app = FastAPI(title="API Científico - Sesión 20")

# Adaptador de seguridad estándar de FastAPI
security = HTTPBearer()

# Simulación de origen de datos para validación de roles
USUARIOS_DB = {
    "token_secreto_admin_123": {"usuario": "carlos", "rol": "admin"},
    "token_secreto_user_456": {"usuario": "sofia", "rol": "user"},
}

class PayloadRequest(BaseModel):
    dato: str

# Dependencia para verificar autenticación y obtener el usuario actual
def obtener_usuario_actual(credentials: HTTPAuthorizationCredentials = Depends(security)):
    token = credentials.credentials
    if token not in USUARIOS_DB:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token de acceso no válido o expirado",
        )
    return USUARIOS_DB[token]

# Dependencia para validar el rol de Administrador
def verificar_rol_admin(usuario: dict = Depends(obtener_usuario_actual)):
    if usuario["rol"] != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Acceso denegado: se requieren privilegios de administrador",
        )
    return usuario

@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest, usuario: dict = Depends(verificar_rol_admin)):
    # Validación rápida del payload
    if not payload.dato.strip():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="El dato proporcionado no puede estar vacío",
        )

    return {
        "status": "success",
        "mensaje": f"Recurso procesado por el administrador {usuario['usuario']}: {payload.dato}",
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Suite de pruebas con usuarios legítimos e intrusos

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar el código y las pruebas, noté dos cosas importantes: primero, que la IA usa tokens estáticos en un diccionario (USUARIOS_DB) en vez de firmar y verificar JWT reales con expiración (exp) y firma criptográfica; segundo, que en el test harness se levantaba el servidor en 127.0.0.1:8000 en un hilo daemon sin liberar bien el puerto entre corridas (marcando Errno 98: address already in use) y probaba app_artesano en vez de app_ia. Para corregirlo en el flujo de auditoría, se debe apuntar el cliente de pruebas a app_ia:app, validar explícitamente los códigos 401, 403, 400 (con dato vacío) y 200, y migrar obtener_usuario_actual hacia decodificación JWT real (python-jose / PyJWT) verificando firma y vigencia del token.

---
**Firma digital:** [AlexMora15]
