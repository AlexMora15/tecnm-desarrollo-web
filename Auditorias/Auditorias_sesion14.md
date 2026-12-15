# Bitácora de Requerimientos y Auditoría IA — Sesión 14
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Hashing Seguro de Contraseñas (Bcrypt / Argon2)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Cifrado manual con Salting y Factor de Costo  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Al principio me confundí con el manejo de bytes y strings en bcrypt, porque encode("utf-8") convierte la contraseña en bytes y si no pasas bien los tipos se traba o no compara bien. También tuve que cuidar de no regresar el hash ni la contraseña en el /api/registro y revisar que un usuario repetido no sobreescribiera el hash anterior sin querer.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Hashing con passlib / password_hash() de PHP |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Ayúdame a hacer un app.py sencillo en FastAPI para registro y login usando bcrypt. En /api/registro debe regresar 201 y solo el usuario (nunca password ni hash), y evitar que un usuario repetido sobrescriba su contraseña. En /api/login debe regresar 200 con {"usuario": ..., "autenticado": True} si es correcto o 401 si falla. Que quede claro y fácil de entender.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import bcrypt

app = FastAPI(title="Registro y login con bcrypt")

usuarios = {}  # guarda {"ana": b"$2b$12$..."}

class Usuario(BaseModel):
    usuario: str
    password: str

@app.post("/api/registro", status_code=201)
def registro(datos: Usuario):
    if datos.usuario in usuarios:
        raise HTTPException(status_code=400, detail="Ese usuario ya existe")
    
    hash_pw = bcrypt.hashpw(datos.password.encode("utf-8"), bcrypt.gensalt())
    usuarios[datos.usuario] = hash_pw
    return {"usuario": datos.usuario}

@app.post("/api/login")
def login(datos: Usuario):
    hash_guardado = usuarios.get(datos.usuario)
    if not hash_guardado:
        raise HTTPException(status_code=401, detail="Datos incorrectos")
    
    ok = bcrypt.checkpw(datos.password.encode("utf-8"), hash_guardado)
    if not ok:
        raise HTTPException(status_code=401, detail="Datos incorrectos")
    
    return {"usuario": datos.usuario, "autenticado": True}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas contra ataques de Rainbow Tables y Timing

* [ x] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [x ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [x ] Encabezados `Content-Type: application/json` correctamente configurados.

  ==============================================================================
VERIFICACIÓN DEL RESULTADO · 3 casos · app.py
==============================================================================
✅ 01. El registro responde sin filtrar la contraseña
✅ 02. El login correcto autentica
✅ 03. La contraseña incorrecta se rechaza
------------------------------------------------------------------------------
RESULTADO: 3/3 casos correctos. ¡Resultado logrado!


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> En la primera propuesta más larga se usaba 409 Conflict para usuario repetido cuando en la versión sencilla se dejó 400 Bad Request, y también había que revisar que el diccionario en memoria no guardara texto plano ni devolviera campos extra. Lo revisé comprobando que /api/registro solo regrese {"usuario": datos.usuario}, que /api/login use bcrypt.checkpw() en vez de comparar hashes a mano con == y que las celdas de probar_http y revisar_archivo pasaran todas en verde.

---
**Firma digital:** [AlexMora15]
