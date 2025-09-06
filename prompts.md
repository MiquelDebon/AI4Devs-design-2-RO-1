# Prompts

## Prompt 1:

Buenos días, hoy como si fueras un Product Manager y Business Analyst quiero que me generes:

1. Genera 2 User Stories
2. Crear un Backlog de producto para completar las 2 User Stories
3. Generar las tareas tècnicas para dessarollar el codigo de la primera User Story
4. Estima el esfuerzo de los tickets de trabajo del punto 3
5. Analiza los cinco problemas más comunes que los usuarios podrían enfrentar y sugerir mejoras.

El proyecto del que has de generar todo este trabajo es:

## 1) 📘 Descripción básica del proyecto

El software LTI es una solución basada en el estándar Learning Tools Interoperability (LTI) que permite integrar aplicaciones de aprendizaje externas (herramientas educativas, simuladores, cuestionarios, analíticas, etc.) dentro de plataformas de gestión del aprendizaje (LMS) como Moodle, Canvas, Blackboard o Google Classroom.

Su principal objetivo es garantizar la interoperabilidad, seguridad y escalabilidad en la integración de herramientas educativas sin necesidad de desarrollos a medida para cada LMS.

**Alcances del MVP (resumido):**

- Creación y gestión de puestos de trabajo (vacantes).
- Recepción de candidaturas con subida de CV.
- Visualización y gestión de un pipeline por vacante (kanban simple: New → Screening → Interview → Offer → Hired/Rejected).
- Perfil de candidato con historial de candidaturas, entrevistas y notas.
- Búsqueda y filtrado básico (por nombre, email, skills, etiquetas).
- Gestión básica de usuarios y permisos (Admin / Recruiter / Hiring Manager).

---

## 2) Principales funcionalidades básicas (MVP)

```mermaid
flowchart TD
    A[Problema] -->|1| B[Segmento de clientes]
    A -->|2| C[Propuesta de valor]
    A -->|3| D[Solución]
    A -->|4| E[Canales]
    A -->|5| F[Relación con clientes]
    A -->|6| G[Flujos de ingresos]
    A -->|7| H[Estructura de costes]
    A -->|8| I[Métricas clave]
    A -->|9| J[Ventaja competitiva]
```

1. **Gestión de ofertas (Jobs)**
   - Crear, editar, publicar/despublicar vacantes.
   - Campos principales: título, ubicación, descripción, requisitos, tipo de contrato, salario (opcional), etiquetas, responsable.
2. **Aplicación de candidatos**
   - Formulario público para aplicar a una vacante (nombre, email, teléfono, CV/Adjuntos, carta de presentación opcional).
   - Endpoint para recibir aplicaciones desde integraciones externas (webhooks/API).
3. **Parsing y almacenamiento de CVs**
   - Subida de archivos (PDF, DOCX) y extracción básica de texto (nombre, email, teléfono, skills, experiencia) para indexación.
4. **Pipeline / Kanban por vacante**
   - Visualizar y mover aplicaciones entre etapas: New, Phone Screen, Tech Interview, Offer, Hired, Rejected.
   - Registro automático de auditoría (quién movió la aplicación y cuándo).
5. **Perfil de candidato**
   - Vista central con datos del candidato, CV(s), notas, actividad, historial de movimientos y entrevistas.
6. **Entrevistas / Calendario**
   - Programar entrevistas (crear evento, enviar invitaciones por email, integración con Google Calendar / Microsoft Outlook opcional).
7. **Notas y feedback**
   - Añadir notas internas y calificaciones por entrevista y por candidato.
8. **Usuarios y roles**
   - RBAC: Admin, Recruiter, Hiring Manager. Gestión de usuarios (crear, desactivar, asignar roles).
9. **Búsqueda y filtros**
   - Búsqueda por texto completo (nombre, correo, skills) y filtros por etapa, vacante, etiquetas, fecha de aplicación.
10. **Export / Reportes básicos**
