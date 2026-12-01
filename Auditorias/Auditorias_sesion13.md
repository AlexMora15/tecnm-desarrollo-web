# Bitácora de Requerimientos y Auditoría IA — Sesión 13
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Manejo de Sesiones Stateful vs Stateless Tokens  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Simulador de tabla de sesiones en memoria  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> 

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
%%writefile app.py
import secrets
from fastapi import FastAPI, Response, Cookie, HTTPException
from pydantic import BaseModel

app = FastAPI(title="Tu flujo de sesión se verá así")

usuarios = {"ana": "secreta"}
sesiones = {}


class Login(BaseModel):
    usuario: str
    password: str


@app.post("/api/login")
def login(datos: Login, response: Response):
    if usuarios.get(datos.usuario) != datos.password:
        raise HTTPException(status_code=401, detail="Usuario o contraseña incorrectos")

    sid = secrets.token_hex(16)
    sesiones[sid] = datos.usuario

    response.set_cookie(
        key="session_id",
        value=sid,
        httponly=True,
        samesite="lax",
        path="/"
    )
    return {"mensaje": "sesión iniciada"}


@app.get("/api/perfil")
def perfil(session_id: str = Cookie(None)):
    if session_id not in sesiones:
        raise HTTPException(status_code=401, detail="No hay sesión activa")

    return {"usuario": sesiones[session_id]}


@app.post("/api/logout")
def logout(response: Response, session_id: str = Cookie(None)):
    sesiones.pop(session_id, None)
    response.delete_cookie(key="session_id", path="/")
    return Response(status_code=204)
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
%%writefile app.py
import secrets
from fastapi import FastAPI, Response, Cookie, HTTPException
from pydantic import BaseModel

app = FastAPI(title="Tu flujo de sesión se verá así")

usuarios = {"ana": "secreta"}
sesiones = {}


class Login(BaseModel):
    usuario: str
    password: str


@app.post("/api/login")
def login(datos: Login, response: Response):
    if usuarios.get(datos.usuario) != datos.password:
        raise HTTPException(status_code=401, detail="Usuario o contraseña incorrectos")

    sid = secrets.token_hex(16)
    sesiones[sid] = datos.usuario

    response.set_cookie(
        key="session_id",
        value=sid,
        httponly=True,
        samesite="lax",
        path="/"
    )
    return {"mensaje": "sesión iniciada"}


@app.get("/api/perfil")
def perfil(session_id: str = Cookie(None)):
    if session_id not in sesiones:
        raise HTTPException(status_code=401, detail="No hay sesión activa")

    return {"usuario": sesiones[session_id]}


@app.post("/api/logout")
def logout(response: Response, session_id: str = Cookie(None)):
    sesiones.pop(session_id, None)
    response.delete_cookie(key="session_id", path="/")
    return Response(status_code=204)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de expiración y revocación de sesión

* [x ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ x] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ x] Encabezados `Content-Type: application/json` correctamente configurados.
x
### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> a IA no validó si alguien intenta registrar dos veces el mismo libro o si manda un título con puros espacios en blanco (omitía devolver un error 400 Bad Request o 409 Conflict para duplicados). Además, al revisar el ciclo de vida de la dependencia tuve que asegurarme de que get_repositorio() devolviera una instancia única (repo_memoria) creada fuera de la función, ya que si se instanciaba adentro se reiniciaba la lista en cada petición y fallaba la prueba de conservar el estado entre el POST y el GET.

---
**Firma digital:** [Usuario de GitHub]
