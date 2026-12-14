# EFT — Taller de Base de Datos (BDY1103)

**Evaluación Final Transversal — Sistema de Gestión de Base de Datos para una Clínica**

Solución integrada sobre el caso semestral: Oracle PL/SQL (modelo relacional) + MongoDB (modelo documental) trabajando sobre una misma clínica.

- Estudiante: Sebastián Antipán
- Sección: 005V · 2026-2
- Evaluación Final Transversal · Encargo 40% + Defensa 60%
- Presentación: lunes 14 de diciembre de 2026 · 19:00 · sala AL-104

## Descripción

La clínica agenda citas, atiende pacientes, emite recetas que descuentan stock y genera reportes. La solución lleva las reglas del negocio al interior de la base de datos en **Oracle PL/SQL** y reorganiza la lectura clínica en un modelo documental en **MongoDB**.

- **Bloque relacional (Oracle):** tipos compuestos (RECORD y VARRAY), cursores con y sin parámetros con loops anidados, excepciones predefinidas y de usuario, procedimientos y funciones con y sin parámetros, dos packages con parte pública y privada, y triggers de fila y de sentencia.
- **Bloque No Relacional (MongoDB):** modelo documental de 6 colecciones con validadores `$jsonSchema`, 13 índices, operaciones CRUD y 7 reportes de agregación.
- **Integración:** los packages agrupan y reutilizan la lógica; cualquier inserción en `receta_detalle` o `cita` dispara automáticamente el descuento de stock o el registro en la bitácora.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Informe_EFT_BDY1103_Clinica.pdf` / `.docx` | Informe único de la EFT: contexto, solución PL/SQL, solución NoSQL, conclusiones, anexos con código y evidencias (34 páginas) |
| `Presentacion_EFT_BDY1103_Clinica.pdf` / `.pptx` | Presentación de defensa: 19 láminas principales + 8 láminas de respaldo con código y evidencias, con notas del orador |
| `BD_Clinica_EP2_Completa.sql` | Script Oracle/PL/SQL autoejecutable: crea las 12 tablas, carga los datos y demuestra todos los objetos PL/SQL |
| `BD_Clinica_MongoDB_EP3.js` | Script MongoDB/mongosh autoejecutable: crea la base `clinica`, validadores, índices, carga, CRUD y agregaciones |
| `Evidencia_Ejecucion_Oracle.txt` | Salida real de SQL Developer al ejecutar el script Oracle |
| `Evidencia_Ejecucion_MongoDB.txt` | Salida real de mongosh al ejecutar el script MongoDB |
| `LEEME.txt` | Instrucciones del paquete de código y resultados esperados |

## Cómo ejecutar

### Oracle / PL/SQL

Requisitos: Oracle Database y SQL Developer (o SQL*Plus).

1. Abrir `BD_Clinica_EP2_Completa.sql` y ejecutarlo completo (F5 en SQL Developer, o `@ruta/BD_Clinica_EP2_Completa.sql` en SQL*Plus).
2. El script limpia y vuelve a crear el esquema completo; no requiere ejecutar nada antes.
3. La carga masiva usa `DBMS_RANDOM.SEED(2026)`, por lo que los datos son reproducibles.

### MongoDB

Requisitos: MongoDB y mongosh.

```bash
mongosh --file BD_Clinica_MongoDB_EP3.js
```

o dentro de mongosh:

```javascript
load("BD_Clinica_MongoDB_EP3.js")
```

El script elimina y recrea la base `clinica`; no usar en una base con datos reales.

## Resultados esperados

- **Oracle:** 120 pacientes, 10 médicos, 243 citas y 3489 unidades de stock; el estado final tras la prueba del trigger queda en 246 citas. `pkg_reportes_clinica` registra 12 usos; el médico 9999 devuelve −1; la parte privada devuelve ORA-00904.
- **MongoDB:** 6 colecciones, 120 pacientes, 240 citas, 398 documentos totales; 96 citas con al menos una receta; 144 ATENDIDAS, 48 PROGRAMADAS, 24 CANCELADAS y 24 NO_ASISTIO.

Detalle completo en `Evidencia_Ejecucion_Oracle.txt` y `Evidencia_Ejecucion_MongoDB.txt`.
