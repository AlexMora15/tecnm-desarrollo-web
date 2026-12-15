# Bitácora de Requerimientos y Auditoría IA — Sesión 15
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Autenticación Stateless con JSON Web Tokens (JWT)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Codificación Base64Url y firma HMAC-SHA256  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> La verdad se me complicó bastante andar convirtiendo los diccionarios a JSON sin espacios y luego pasarlos a Base64Url quitándole los signos de igual (=) del final, porque si te equivocas en un solo carácter ya no coincide nada. También estuvo pesada la parte de calcular la firma HMAC-SHA256 a mano y revisar cada campo del header y payload con puros if, se hace un código súper largo y es muy fácil que se te vaya un detalle de validación.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Generación y verificación de tokens JWT con PyJWT |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un Arquitecto de software senior especialista en APIs RESTful y Seguridad Web. 
En el contexto de una API desarrollada con FastAPI 0.110+ (Python 3.10+), implementa la generación y verificación de tokens JWT utilizando la librería PyJWT con el algoritmo HS256. 
Crea un endpoint POST /login que reciba credenciales validadas con Pydantic y devuelva un token con tiempo de expiración (exp), y un endpoint protegido GET /perfil que valide el header Authorization Bearer. 
Devuelve únicamente código modular en Python, esquemas Pydantic y manejo de códigos HTTP semánticos (200, 401, 422), sin texto explicativo extra.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from datetime import datetime, timedelta, timezone
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from pydantic import BaseModel, Field
import jwt

app = FastAPI(title="API JWT Segura")
SECRET_KEY = "clave_secreta_super_segura_dab2201"
ALGORITHM = "HS256"
security = HTTPBearer()

class LoginRequest(BaseModel):
    usuario: str = Field(..., min_length=3)
    password: str = Field(..., min_length=4)

class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"

def verificar_token(credenciales: HTTPAuthorizationCredentials = Depends(security)) -> dict:
    token = credenciales.credentials
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except jwt.ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="El token ha expirado"
        )
    except jwt.InvalidTokenError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token inválido o firma alterada"
        )

@app.post("/login", response_model=TokenResponse, status_code=status.HTTP_200_OK)
def login(datos: LoginRequest):
    if datos.usuario != "admin" or datos.password != "1234":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Credenciales incorrectas"
        )
    expiracion = datetime.now(timezone.utc) + timedelta(minutes=30)
    payload = {"sub": datos.usuario, "exp": expiracion}
    token = jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
    return {"access_token": token, "token_type": "bearer"}

@app.get("/perfil", status_code=status.HTTP_200_OK)
def obtener_perfil(payload: dict = Depends(verificar_token)):
    return {"status": "success", "usuario": payload["sub"]}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas con tokens alterados o firma inválida

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.

  ✅ Prueba 1: Códigos semánticos (201, 200, 401 token alterado, 400, 422) OK
✅ Prueba 2: Sin errores HTTP 500 no capturados OK
✅ Prueba 3: Content-Type: application/json verificado OK


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al probar el código con el Test Harness, noté que la IA no incluyó el encabezado estándar WWW-Authenticate: "Bearer" dentro de las excepciones 401 Unauthorized, y además dejó la SECRET_KEY escrita directo en el código (hardcodeada) y sin validar que el campo sub realmente existiera en el payload. Para corregirlo, agregué headers={"WWW-Authenticate": "Bearer"} en los HTTPException, cargué la clave secreta desde una variable de entorno con os.getenv() y validé que payload.get("sub") no viniera vacío antes de dejar pasar la petición.

---
**Firma digital:** [AlexMora15]
