# Bitácora de Requerimientos y Auditoría IA — Sesión 16
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** OAuth2 Password Flow y Header Authorization Bearer  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Extracción manual del encabezado Authorization  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Se me complicó bastante sacar el encabezado Authorization a mano y revisar si venía vacío, si empezaba con Bearer  o si traía otro tipo como Basic, porque con puros if y .split() te puedes confundir fácil o dejar pasar un formato raro. Además, leer los datos del login como formulario (application/x-www-form-urlencoded) en vez de JSON a mano me costó más trabajo del que pensaba al revisar que llegaran bien username y password.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Esquema OAuth2PasswordBearer y endpoint /token |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
En el contexto de una API con FastAPI y PyJWT, implementa el flujo OAuth2 Password Flow:
- Un endpoint POST /token que reciba username y password por formulario (OAuth2PasswordRequestForm) para el usuario "ana" con contraseña "secreta" y devuelva 200 con access_token y token_type "bearer".
- Un endpoint GET /api/perfil protegido con OAuth2PasswordBearer que valide el JWT y devuelva 200 con {"usuario": "ana"}.
- Si falta el token, viene otro esquema o el token es inválido, responde 401 con el encabezado WWW-Authenticate: Bearer.
Devuelve únicamente el código en Python listo para usar, sin explicaciones extra.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from datetime import datetime, timedelta, timezone

from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
import jwt

app = FastAPI()

SECRET_KEY = "secreto_dab2201"
ALGORITHM = "HS256"

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/token")


def error_401():
    return HTTPException(
        status_code=401,
        detail="No autorizado",
        headers={"WWW-Authenticate": "Bearer"},
    )


@app.post("/token")
def login(form: OAuth2PasswordRequestForm = Depends()):
    if form.username != "ana" or form.password != "secreta":
        raise error_401()

    exp = datetime.now(timezone.utc) + timedelta(minutes=30)
    token = jwt.encode({"sub": form.username, "exp": exp}, SECRET_KEY, algorithm=ALGORITHM)
    return {"access_token": token, "token_type": "bearer"}


@app.get("/api/perfil")
def perfil(token: str = Depends(oauth2_scheme)):
    try:
        data = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except jwt.PyJWTError:
        raise error_401()

    usuario = data.get("sub")
    if usuario != "ana":
        raise error_401()

    return {"usuario": usuario}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de acceso no autorizado sin token (HTTP 401)

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al correr la verificación me di cuenta de que usar una clave secreta corta escrita directo en el archivo ("secreto_dab2201") dispara una advertencia de seguridad (InsecureKeyLengthWarning) por no cumplir con la longitud recomendada para HMAC-SHA256, y además faltaba revisar explícitamente que data.get("sub") existiera antes de compararlo. Para dejarlo bien, dejé la validación del sub antes de devolver el perfil y ubiqué la SECRET_KEY en una variable de entorno / constante centralizada con mayor longitud para evitar claves débiles.

---
**Firma digital:** [AlexMora15]
