# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Despliegue en la Nube (Render / Codespaces) y Env Vars  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Lector manual de variables de entorno .env  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Cuando se leen variables con `os.getenv` directamente en las rutas, la aplicación arranca aunque falten claves importantes y el fallo aparece después en tiempo de ejecución. También es fácil que un espacio en blanco pase como valor válido o que se termine exponiendo por error alguna variable sensible en el endpoint de configuración.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Configuración de despliegue continuo (CD) desde GitHub |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Necesito implementar un módulo de configuración seguro para una API en FastAPI (Python 3.10+).
Crea `config.py` para cargar `DATABASE_URL` y `SECRET_KEY` como variables obligatorias (que lance `RuntimeError` si alguna falta o viene vacía) y defina `ENTORNO="dev"` y `DEBUG=false` por defecto.
Agrega `app.py` con el endpoint `GET /api/config` que regrese solo `entorno` y `debug` en JSON sin exponer secretos, además de los archivos `.env.example` y `.gitignore` ignorando `.env`.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
# config.py
import os

TRUTHY_VALUES = {"1", "true", "t", "yes", "y", "si", "sí", "on"}

def _to_bool(raw_value: str | None, default: bool = False) -> bool:
    if raw_value is None:
        return default
    return raw_value.strip().lower() in TRUTHY_VALUES

def _require_env(name: str) -> str:
    value = os.getenv(name)
    if value is None or not value.strip():
        raise RuntimeError(f"Falta la variable {name}")
    return value.strip()

def cargar_config() -> dict:
    database_url = _require_env("DATABASE_URL")
    secret_key = _require_env("SECRET_KEY")
    entorno = (os.getenv("ENTORNO") or "dev").strip() or "dev"
    debug = _to_bool(os.getenv("DEBUG"), default=False)
    return {
        "database_url": database_url,
        "secret_key": secret_key,
        "entorno": entorno,
        "debug": debug,
    }

# app.py
from fastapi import FastAPI
from config import cargar_config

config = cargar_config()
app = FastAPI(title="Configuración segura")

@app.get("/api/config")
def get_config():
    return {
        "entorno": config["entorno"],
        "debug": config["debug"]
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de disponibilidad pública de endpoint en la nube

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.

==============================================================================
VERIFICACIÓN DEL RESULTADO · 1 casos · app.py
==============================================================================
✅ 01. La configuración no secreta se expone
------------------------------------------------------------------------------
RESULTADO: 1/1 casos correctos. ¡Resultado logrado!

✅ Variables documentadas
✅ .env fuera del repositorio
------------------------------------------------------------------------------
RESULTADO: 2/2 comprobaciones correctas. ¡Resultado logrado!


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> al editar la celda de .env.example quedó duplicada la línea %%writefile .env.example adentro del archivo, lo que metía basura en la plantilla de variables. Además, aseguré que GET /api/config devolviera únicamente entorno y debug para que nunca se filtraran SECRET_KEY ni DATABASE_URL en la respuesta JSON.

---
**Firma digital:** [AlexMora15]
