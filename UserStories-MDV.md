# 📌 Resultado del Prompt 1

## 1. 🎯 User Stories

**User Story 1 – Creación de vacante**

> Como _Recruiter_, quiero crear y publicar una nueva vacante con título, ubicación, descripción y requisitos,  
> para poder recibir aplicaciones de candidatos interesados.

**Criterios de aceptación:**

- El formulario debe incluir campos obligatorios: título, ubicación, descripción, requisitos.
- La vacante debe poder publicarse o guardarse como borrador.
- El sistema debe registrar la fecha de creación y el usuario creador.

---

**User Story 2 – Aplicación de candidato con CV**

> Como _Candidato_, quiero aplicar a una vacante subiendo mi CV y datos de contacto,  
> para que el reclutador pueda revisarlos y dar seguimiento a mi aplicación.

**Criterios de aceptación:**

- Formulario público con: nombre, email, teléfono, adjuntar CV (PDF/DOCX).
- Validación de campos obligatorios y del formato del archivo.
- El CV debe almacenarse y vincularse con la vacante correspondiente.
- El reclutador recibe una notificación al registrarse una nueva aplicación.

---

## 2. 📋 Backlog de Producto (para las 2 User Stories)

1. **Gestión de vacantes**

   - Crear vacante (formulario con campos principales).
   - Publicar / despublicar vacante.
   - Guardar como borrador.
   - Validaciones en los campos.
   - Registro de auditoría (quién creó/modificó).

2. **Aplicación de candidatos**
   - Formulario público de aplicación.
   - Validación y subida de CV.
   - Parsing básico de datos (nombre, email, skills si es posible).
   - Asociación automática de aplicación a vacante.
   - Notificación a recruiter.

---

## 3. 🔧 Tareas técnicas para la **User Story 1** (Creación de vacante)

1. **Backend**

   - Crear entidad `Job` con atributos: título, ubicación, descripción, requisitos, estado (draft/published), fechaCreación, creadoPor.
   - Implementar `JobRepository` (Spring Data JPA).
   - Crear `JobService` con métodos: `createJob`, `updateJob`, `publishJob`, `getJobById`.
   - Controlador REST `JobController` con endpoints:
     - `POST /jobs` → crear vacante
     - `PUT /jobs/{id}` → actualizar vacante
     - `PATCH /jobs/{id}/publish` → publicar/despublicar

2. **Frontend (si aplica en MVP)**

   - Formulario de creación/edición de vacante.
   - Validación de campos requeridos en UI.
   - Botón “Publicar” o “Guardar como borrador”.

3. **Base de datos**

   - Migración SQL para tabla `jobs`.

4. **Seguridad y roles**

   - Validar que solo `Recruiter` o `Admin` pueden crear y publicar vacantes.

5. **Testing**
   - Unit tests para `JobService`.
   - Integration tests para endpoints.

---

## 4. ⏱ Estimación de esfuerzo (para User Story 1)

| Tarea                                                        | Estimación        |
| ------------------------------------------------------------ | ----------------- |
| Entidad + repositorio `Job`                                  | 2h                |
| Servicio `JobService` (lógica CRUD + publish)                | 4h                |
| Endpoints REST `JobController`                               | 3h                |
| Migración SQL (tabla `jobs`)                                 | 1h                |
| Seguridad (roles)                                            | 2h                |
| Testing (unit + integration)                                 | 4h                |
| Frontend básico (formulario + validaciones + publish toggle) | 6h                |
| **Total estimado**                                           | **22h (~3 días)** |

---

## 5. ⚠️ Problemas comunes + Mejoras sugeridas

1. **Carga de CVs muy grandes o en formatos no soportados**

   - 🔧 Solución: Validar tamaño y formato en backend y frontend.
   - 🚀 Mejora: Mensajes claros al usuario y opción de arrastrar/soltar (drag & drop).

2. **Errores de seguridad en acceso a vacantes o datos de candidatos**

   - 🔧 Solución: Implementar RBAC correctamente.
   - 🚀 Mejora: Auditoría detallada y alertas en accesos sospechosos.

3. **Dificultad en la gestión del pipeline de candidatos**

   - 🔧 Solución: Mantener un flujo simple (kanban) en el MVP.
   - 🚀 Mejora: Añadir drag & drop para mover candidatos fácilmente.

4. **Problemas de usabilidad en formularios largos**

   - 🔧 Solución: Usar formularios claros con validaciones instantáneas.
   - 🚀 Mejora: Guardar borradores y permitir autocompletado de datos.

5. **Falta de notificaciones oportunas a recruiters**
   - 🔧 Solución: Notificación básica por email al recibir aplicación.
   - 🚀 Mejora: Panel de notificaciones en tiempo real dentro del sistema.
