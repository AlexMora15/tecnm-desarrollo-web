# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Hito 4: Demostración API Full-Stack en Producción con SPA  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juano]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Sistema Full-Stack completo en producción  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Al hacerlo a mano cuesta cuidar que los datos vacíos o solo espacios devuelvan 400, que el esquema faltante marque 422 y que todo responda en JSON limpio sin tronar con error 500.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Reporte final de arquitectura, seguridad y despliegue |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Actúa como un arquitecto de software  especialista en APIs RESTful y Seguridad Web con FastAPI y Pydantic.
Crea un endpoint POST /api/recurso para un sistema Full-Stack que regrese 200 con dato válido, 400 si el dato viene vacío o solo espacios, y 422 si falta o viene mal el esquema, siempre con JSON y sin errores 500.
Responde solo con el código limpio.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI(title="API Full-Stack")


class PayloadRequest(BaseModel):
    dato: str


@app.post("/api/recurso", status_code=status.HTTP_200_OK)
def procesar_recurso(payload: PayloadRequest):
    if not payload.dato.strip():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Dato vacio",
        )
    return {
        "status": "success",
        "mensaje": f"Procesado: {payload.dato.strip()}",
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Demostración en vivo de plataforma web cliente-servidor
=== INICIANDO AUDITORÍA DE FASE 3 ===

Prueba: 1. Envío válido (Semántica 200 OK)
  - Código HTTP obtenido: 200 (Esperado: 200)
  - Content-Type: application/json
  - Cuerpo recibido: {"status":"success","mensaje":"Procesado: Artesano Full-Stack"}
  ✅  PASADA DE MANERA EXITOSA

Prueba: 2. Datos en blanco (Semántica 400 Bad Request)
  - Código HTTP obtenido: 400 (Esperado: 400)
  - Content-Type: application/json
  - Cuerpo recibido: {"detail":"Dato vacio"}
  ✅  PASADA DE MANERA EXITOSA

Prueba: 3. Esquema vacío (Semántica 422 Unprocessable)
  - Código HTTP obtenido: 422 (Esperado: 422)
  - Content-Type: application/json
  - Cuerpo recibido: {"detail":[{"type":"missing","loc":["body","dato"],"msg":"Field required","input":{}}]}
  ✅  PASADA DE MANERA EXITOSA

✅ 200, 400 y 422 verificados con Content-Type: application/json y sin errores 500.

### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> A veces la IA no separa bien el 400 por espacios en blanco del 422 por esquema o deja el texto sin limpiar; lo arreglé validando not payload.dato.strip() para devolver 400 y usando payload.dato.strip() en la respuesta.

---
**Firma digital:** [AlexMora15]
