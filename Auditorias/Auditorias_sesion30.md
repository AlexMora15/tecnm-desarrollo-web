# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Hito 3: API Persistente con ORM, Migraciones y Blindaje OWASP  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Integración de capa de datos persistente y seguridad  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Una de las dificultades que tuve fue validar correctamente los datos que enviaba el usuario, ya que tenía que comprobar que el texto no estuviera vacío o que no tuviera menos de 3 caracteres. También tuve que revisar cómo manejar los errores HTTP para que la API respondiera correctamente cuando recibiera información incorrecta. Al principio se me complicó un poco, pero después de hacer varias pruebas logré que funcionara.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Contrato completo de API transaccional auditada |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]
Contexto:
Estoy desarrollando una API REST con Python y FastAPI
para una práctica de Desarrollo de Aplicaciones Web.

Rol:
Actúa como un desarrollador de software con experiencia
en FastAPI y seguridad de aplicaciones web.

Especificación:
Necesito mejorar mi API para que pueda recibir datos,
validar que no estén vacíos, comprobar que tengan al
menos 3 caracteres y establecer un límite de 100
caracteres. También debe manejar correctamente los
errores HTTP y evitar fallos al procesar los datos.

Output:
Genera un código en Python utilizando FastAPI y
Pydantic, que sea sencillo, organizado, funcional
y fácil de entender.
```

---

## 3. Código Devuelto por el Modelo
```python
# Código devuelto por el LLM
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="API Cientifico")

class PayloadRequest(BaseModel):
    dato: str = Field(..., min_length=1, max_length=100)

@app.post("/api/recurso")
def procesar_recurso(payload: PayloadRequest):

    dato = payload.dato.strip()

    if not dato:
        raise HTTPException(
            status_code=400,
            detail="El dato no puede estar vacio"
        )

    if len(dato) < 3:
        raise HTTPException(
            status_code=400,
            detail="El dato debe tener minimo 3 caracteres"
        )

    resultado = dato.lower()

    return {
        "status": "success",
        "mensaje": "Dato procesado correctamente",
        "dato_original": dato,
        "resultado": resultado
    }
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Batería de pruebas de penetración y estrés de datos

* [ ] Respuestas semánticas correctas (`200 OK`, `201 Created`, `400 Bad Request`, `422 Unprocessable`).
* [ ] No existen respuestas HTTP `500 Internal Server Error` no capturadas.
* [ ] Encabezados `Content-Type: application/json` correctamente configurados.
Bateria de pruebas de penetracion y estres de datos
==================================================

Probando API: Artesano
Dato correcto: 200 - EXITOSO
Dato vacio: 400 - EXITOSO
Solo espacios: 400 - EXITOSO
Texto corto: 400 - EXITOSO
Dato incorrecto: 422 - EXITOSO
Sin dato: 422 - EXITOSO

Probando API: Cientifico
Dato correcto: 200 - EXITOSO
Dato vacio: 422 - EXITOSO
Solo espacios: 400 - EXITOSO
Texto corto: 400 - EXITOSO
Dato incorrecto: 422 - EXITOSO
Sin dato: 422 - EXITOSO

==================================================
RESULTADOS FINALES
==================================================
1. Respuestas HTTP correctas: ✅ EXITOSO
2. Sin errores HTTP 500: ✅ EXITOSO
3. Content-Type application/json: ✅ EXITOSO

✅ AUDITORIA COMPLETADA EXITOSAMENTE


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> Al revisar el código generado por la IA, me di cuenta de que faltaba implementar el código HTTP 201, que se utiliza cuando se crea un recurso correctamente. También revisé las validaciones para evitar que se enviaran datos vacíos o incorrectos. Para comprobar el funcionamiento, realicé varias pruebas con diferentes tipos de datos y verifiqué que la API respondiera con los códigos 200, 400 y 422. Al final, las pruebas realizadas fueron exitosas y no se encontraron errores HTTP 500.

---
**Firma digital:** [AlexMora15]
