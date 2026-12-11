# Bitácora de Requerimientos y Auditoría IA — Sesión 01
**Materia:** Desarrollo de Aplicaciones Web (DAB-2201)  
**Tema:** Encuadre, Diagnóstico HTTP y Servidor en Colab  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Alejandro Mora San Juan]  
**Matrícula:** [23531081]  
**Track:** [ Python/FastAPI | PHP 8+ ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Procesamiento manual de JSON de petición sin IA  
*Describe qué dificultad encontraste al procesar la petición HTTP o validar campos a mano:*
> Tuve dificultad para entender cómo leer los datos que llegaban en formato JSON y validar que todos los campos fueran correctos. También me costó identificar qué respuesta HTTP debía devolver cuando faltaba información o los datos eran inválidos.



---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal (Contrato OpenAPI / DTO)
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | FastAPI 0.110+ (Python 3.10+) o PHP 8.2 con servidor embebido |
| **Rol (R)** | Arquitecto de software senior especialista en APIs RESTful y Seguridad Web |
| **Especificación (E)** | Contrato OpenAPI básico para endpoints POST |
| **Output (O)** | Solo código modular, esquemas Pydantic/DTO y códigos HTTP semánticos |

### 2.2 Prompt Estructurado
```text
[Pega aquí el prompt formal que redactaste para la IA]en APIs REST con FastAPI.

Genera un endpoint POST que reciba datos en formato JSON, valide los campos utilizando Pydantic y maneje correctamente los códigos HTTP 200, 400 y 422. Devuelve únicamente el código necesario siguiendo buenas prácticas de desarrollo.

```

---

## 3. Código Devuelto por el Modelo
```python
@app.post("/api/v1/registros")
async def crear_registro(payload: RegistroEntrada):
    return RegistroSalida(
        mensaje="Registro procesado correctamente",
        datos=payload,
    )
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness HTTP)
*Pruebas ejecutadas:* Pruebas de códigos de estado HTTP 200, 400 y 422

==============================================================================
VERIFICACIÓN DEL RESULTADO · 4 casos · app.py
==============================================================================
✅ 01. El servidor está vivo y responde JSON
✅ 02. El eco devuelve el mensaje recibido
✅ 03. Un JSON roto no tumba el servidor
✅ 04. El método incorrecto se rechaza con 405
------------------------------------------------------------------------------
RESULTADO: 4/4 casos correctos. ¡Resultado logrado!


### Reporte Crítico
*¿Qué código de estado HTTP o falla de seguridad omitió la IA y cómo lo corregiste?*
> 

---
**Firma digital:** [AlexMora15]
