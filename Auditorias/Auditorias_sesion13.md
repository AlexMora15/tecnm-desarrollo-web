# Bitácora de Requerimientos y Auditoría IA — Sesión 13
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Manejo de Sesiones Stateful vs Stateless Tokens  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Simulador de tabla de sesiones en memoria  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Manejar sesiones a mano obliga a llevar el control de session_id, caducidad (TTL) y borrado/revocación en memoria sin dejar sesiones zombis ni provocar errores 500, además de validar que los campos de entrada no vengan vacíos (400) y no mezclar esa lógica con los endpoints.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Comparativa de arquitectura JWT vs Cookies de Sesión |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como progamador especialista en APIs RESTful y Seguridad Web usando FastAPI y Pydantic.
Implementa en `app_ia.py` el manejo de sesiones stateful (tabla en memoria con TTL y cookie HttpOnly, permitiendo expiración y revocación/logout) y stateless con JWT (con `exp` y lista de tokens revocados devolviendo `401` si expiraron o fueron revocados).
Mantén `POST /api/recurso` respondiendo `200` con dato válido y `400` si el dato está vacío.
Responde únicamente con código limpio y modular.

```

---

## 3. Código Devuelto por el Modelo
```python
import time
import uuid
from fastapi import Cookie, FastAPI, Header, HTTPException, Response, status
from jose import JWTError, jwt
from pydantic import BaseModel

app = FastAPI(title="API IA - Stateful vs Stateless")

SECRET_KEY = "clave-secreta-laboratorio-sesion13"
ALGORITHM = "HS256"

SESIONES_STATEFUL: dict[str, dict] = {}
TOKENS_REVOCADOS: set[str] = set()


class PayloadRequest(BaseModel):
    dato: str


class LoginRequest(BaseModel):
    usuario: str
    ttl_segundos: int = 300


def _decodificar_jwt_estricto(token: str) -> dict:
    return jwt.decode(
        token,
        SECRET_KEY,
        algorithms=[ALGORITHM],
        options={"leeway": 0},
    )


@app.post("/api/cookie/login", status_code=status.HTTP_201_CREATED)
def login_stateful_cookie(req: LoginRequest, response: Response):
    if not req.usuario.strip():
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Usuario vacio")
    session_id = str(uuid.uuid4())
    ttl = max(1, req.ttl_segundos)
    SESIONES_STATEFUL[session_id] = {
        "usuario": req.usuario.strip(),
        "expira_en": time.time() + ttl,
    }
    response.set_cookie(key="session_id", value=session_id, httponly=True, max_age=ttl)
    return {"modo": "stateful", "session_id": session_id, "usuario": req.usuario.strip()}


@app.get("/api/cookie/perfil")
def perfil_stateful_cookie(session_id: str | None = Cookie(default=None)):
    if not session_id or session_id not in SESIONES_STATEFUL:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Sesion invalida o revocada")
    sesion = SESIONES_STATEFUL[session_id]
    if time.time() > sesion["expira_en"]:
        del SESIONES_STATEFUL[session_id]
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Sesion expirada")
    return {"modo": "stateful", "usuario": sesion["usuario"], "activa": True}


@app.post("/api/cookie/logout")
def logout_stateful_cookie(response: Response, session_id: str | None = Cookie(default=None)):
    if session_id and session_id in SESIONES_STATEFUL:
        del SESIONES_STATEFUL[session_id]
    response.delete_cookie("session_id")
    return {"modo": "stateful", "status": "revoked"}


@app.post("/api/jwt/login", status_code=status.HTTP_201_CREATED)
def login_stateless_jwt(req: LoginRequest):
    if not req.usuario.strip():
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Usuario vacio")
    ttl = max(1, req.ttl_segundos)
    exp = int(time.time()) + ttl
    payload = {
        "sub": req.usuario.strip(),
        "jti": str(uuid.uuid4()),
        "exp": exp,
    }
    token = jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
    return {"modo": "stateless", "access_token": token, "token_type": "bearer"}


@app.get("/api/jwt/perfil")
def perfil_stateless_jwt(authorization: str = Header(default="")):
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Falta token Bearer")
    token = authorization.removeprefix("Bearer ").strip()
    if token in TOKENS_REVOCADOS:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Token revocado")
    try:
        claims = _decodificar_jwt_estricto(token)
    except JWTError as exc:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Token invalido o expirado") from exc
    return {"modo": "stateless", "usuario": claims["sub"], "activa": True}


@app.post("/api/jwt/revoke")
def revocar_stateless_jwt(authorization: str = Header(default="")):
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Falta token Bearer")
    token = authorization.removeprefix("Bearer ").strip()
    TOKENS_REVOCADOS.add(token)
    return {"modo": "stateless", "status": "revoked"}


@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest, authorization: str | None = Header(default=None)):
    if not payload.dato.strip():
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio")
    if authorization and authorization.startswith("Bearer "):
        token = authorization.removeprefix("Bearer ").strip()
        if token in TOKENS_REVOCADOS:
            raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Token revocado")
        try:
            _decodificar_jwt_estricto(token)
        except JWTError as exc:
            raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Token expirado o invalido") from exc
    return {"status": "success", "mensaje": f"Procesado: {payload.dato}"}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)

*Pruebas ejecutadas:* Pruebas de expiración y revocación de sesión
✅ Prueba 1: Códigos HTTP (200, 400, 422) y Content-Type: application/json
✅ Prueba 2: Expiración y revocación Stateful (401)
✅ Prueba 3: Expiración y revocación Stateless JWT (401)
RESULTADO: Todo pasó sin errores 500.

## Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> La IA no contemplaba de entrada la revocación de tokens JWT stateless ni el margen de tolerancia (leeway) al validar exp en pruebas rápidas, además de que exigir token en /api/recurso rompía la prueba base sin cabecera; lo corregí agregando TOKENS_REVOCADOS (401 al revocar), options={"leeway": 0} en jwt.decode y haciendo opcional el Header en /api/recurso.

---
**Firma digital:** [AlexMora15]
