# Bitácora de Requerimientos y Auditoría IA — Sesión 17
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Control de Acceso Basado en Roles (RBAC)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Verificación manual de permisos de usuario (Admin/User)  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Hacerlo a mano con app_artesano.py estuvo medio tramposo porque tenías que estar revisando el orden de los if para no equivocarte de error: primero ver si dato venía vacío (400), luego si faltaba X-User-Role (401) y al final si no era admin (403). Además, mandar el rol directo en una cabecera como X-User-Role: admin es súper inseguro porque cualquiera puede poner admin a mano y hacerse pasar por jefe, y si tienes varias rutas distintas repetir la misma revisión se vuelve bien tedioso.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Middleware de roles dinámico basado en claims JWT |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
- Revisa el header Authorization Bearer para sacar el usuario y su rol (simulando claims de JWT) y responde 401 si no hay token o no es válido.
- Haz una clase VerificadorRol que reciba el rol que se pide y devuelva 403 si el usuario no tiene ese rol.
- Revisa que dato no esté vacío (400 si viene en blanco) y devuelve 200 con {"status": "success", "mensaje": ...} si todo está bien.
Dame solo el código en Python limpio y modular, sin texto extra.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException, status, Depends, Header
from pydantic import BaseModel
from typing import Optional

app = FastAPI(title="API Cientifico (RBAC Optimizado)")

class PayloadRequest(BaseModel):
    dato: str

# Simulador de decodificación de JWT Claims
def obtener_usuario_actual(authorization: Optional[str] = Header(None)):
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token de autorizacion ausente o invalido"
        )
    
    token = authorization.split(" ")[1]
    
    # Simulación de decodificación de claims de un JWT (en producción se usaría python-jose)
    if token == "token_admin_valido":
        return {"user": "admin_user", "role": "admin"}
    elif token == "token_user_valido":
        return {"user": "regular_user", "role": "user"}
    else:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token invalido o expirado"
        )

# Dependencia para verificar roles de forma dinámica
class VerificadorRol:
    def __init__(self, rol_requerido: str):
        self.rol_requerido = rol_requerido

    def __call__(self, usuario: dict = Depends(obtener_usuario_actual)):
        if usuario.get("role") != self.rol_requerido:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Acceso denegado: Se requiere rol de {self.rol_requerido}"
            )
        return usuario

# Endpoint protegido dinámicamente usando la dependencia
@app.post("/api/recurso")
def procesar_recurso(
    payload: PayloadRequest,
    usuario: dict = Depends(VerificadorRol(rol_requerido="admin"))
):
    if not payload.dato.strip():
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Dato vacio")
        
    return {
        "status": "success",
        "mensaje": f"Procesado por {usuario['user']} ({usuario['role']}): {payload.dato}"
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de acceso denegado por rol insuficiente (HTTP 403)

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

  === AUDITORIA CRITICA WEB: SESION 17 ===

Prueba Acceso Denegado (User): HTTP 403 - {'detail': 'Acceso denegado: Se requiere rol de Admin'}
Prueba Acceso Autorizado (Admin): HTTP 200 - {'status': 'success', 'mensaje': 'Procesado por Admin: Prueba Valida'}

PASO ✅ - Test Harness HTTP ejecutado con exito para ambos escenarios.

=== AUDITORIA CRITICA WEB (CIENTIFICO): SESION 17 ===

Prueba Sin Token: HTTP 401 - {'detail': 'Token de autorizacion ausente o invalido'}
Prueba Rol Insuficiente: HTTP 403 - {'detail': 'Acceso denegado: Se requiere rol de admin'}
Prueba Acceso Exitoso: HTTP 200 - {'status': 'success', 'mensaje': 'Procesado por admin_user (admin): Dato Secreto'}

PASO ✅ - Test Harness de app_ia.py ejecutado con exito total para todos los roles.


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al probar app_ia.py con las pruebas (401 sin token, 403 con rol user y 200 con admin), vi que la IA puso tokens falsos fijos ("token_admin_valido" y "token_user_valido") en vez de validar un JWT real con firma y expiración, y tampoco puso WWW-Authenticate: Bearer cuando regresa 401. Lo que toca corregir para que quede bien en serio es decodificar un JWT firmado y revisar su exp antes de confiar en el rol, además de agregar headers={"WWW-Authenticate": "Bearer"} en los 401 y dejar VerificadorRol como dependencia para cortar con 403 si no alcanza el rol.

---
**Firma digital:** [AlexMora15]
