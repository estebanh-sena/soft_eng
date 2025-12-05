# Actividad: Diseño y desarrollo de una API REST con Django 🧑‍💻🌐

**Contexto:**  
Los aprendices deben vivir el ciclo de ingeniería de software, pero en esta actividad solo se implementará **de forma real el backend** usando **Django REST Framework** y los **pasos 1, 2, 3 y 4** del proceso (análisis y diseño) en forma documental.  
Los demás pasos del proceso se trabajarán **de forma simulada**, pero con **muy buena documentación** y mencionando claramente las tecnologías que utilizarían.

---

## ✅ Entregables generales

1. **Repositorio** (GitHub, GitLab o similar) con:
   - Código del backend en Django REST Framework.
   - Archivo `README.md` explicando:
     - Descripción del proyecto.
     - Tecnologías utilizadas.
     - Instrucciones para ejecutar el backend.
2. **Documento de proyecto** (PDF o Markdown) con los pasos 1 al 9.
3. **Presentación corta** (diapositivas) donde:
   - Expliquen la idea de la app.
   - Justifiquen las tecnologías elegidas (reales y simuladas).
   - Muestren ejemplos de endpoints y resultados.

---

# 🧩 Paso 1 – 💡 Idear la aplicación (Idea y objetivos)

**Descripción:**  
El equipo define claramente qué aplicación va a construir y qué problema resuelve.

Deben incluir:

- Nombre de la aplicación.
- Problema que resuelve.
- Tipo de usuarios (ej.: administrador, cliente, empleado).
- Objetivos generales y específicos.

**Herramientas recomendadas:**

- Google Docs, Word Online, Notion.
- Mapas mentales: Miro, MindMeister, Whimsical.

---

# 🧩 Paso 2 – 📋 Definir requisitos (Requisitos funcionales y no funcionales)

**Descripción:**  
El equipo redacta qué debe hacer la app y con qué calidad.

Deben incluir:

- **Requisitos funcionales** (lista numerada).
- **Requisitos no funcionales** (rendimiento, seguridad, usabilidad, etc.).
- **Historias de usuario** (mínimo 5).
  - Formato: _"Como [usuario] quiero [acción] para [beneficio]."_

**Herramientas recomendadas:**

- Trello, Jira, GitHub Projects, Notion.

---

# 🧩 Paso 3 – 🧱 Diseñar la solución (Arquitectura y modelo de datos)

### 1. Arquitectura general (simulada)

Deben presentar un diagrama simple con:

- Cliente (web/móvil simulado).
- API REST en Django.
- Base de datos.
- Integraciones externas (si aplica).

Indicar tecnologías elegidas, por ejemplo:

- Frontend simulado: React / Vue / Angular / Flutter Web.
- Backend real: Django + Django REST Framework.
- BD: PostgreSQL / MySQL / SQLite.

### 2. Modelo de datos (real diseño)

Incluye:

- Entidades.
- Relaciones.
- Atributos principales.

**Herramientas recomendadas:**

- Draw.io, Lucidchart, Miro, dbdiagram.io, Figma.

```
Entidad: Tarea
- id
- título
- descripción
- fecha_creación
- estado
```

---

# 🧩 Paso 4 – 🗓️ Planificar el desarrollo (Plan de trabajo)

Deben crear:

- Lista de tareas por fases.
- Priorización.
- Responsables.
- Cronograma simple.

Puede ser tabla:

| Tarea                | Responsable | Fecha estimada |
| -------------------- | ----------- | -------------- |
| Crear modelos        | Ana         | 10/03          |
| Crear serializadores | Luis        | 12/03          |

**Herramientas sugeridas:**  
Trello, Jira, Notion, ClickUp, Google Sheets.

---

# 🧩 Paso 5 – ⚙️ Implementar el backend real (Django REST Framework)

Aquí sí se debe programar la API.

Mínimo requerido:

- Proyecto Django configurado.
- Modelos.
- Serializers.
- Vistas (ViewSets o APIViews).
- Rutas.
- JSON como respuesta.

```python
from django.db import models

class Tarea(models.Model):
    titulo = models.CharField(max_length=100)
    descripcion = models.TextField()
```

**Tecnologías obligatorias a mencionar:**

- Python
- Django
- Django REST Framework
- Base de datos elegida

---

# 🧩 Paso 6 – 🧪 Pruebas y validación (Simulado + pruebas reales básicas)

Incluye:

- Tipos de pruebas que aplicarían.
- Casos de prueba (en tabla).
- Pruebas reales en Postman o Insomnia (capturas).

**Herramientas sugeridas:**

- Postman
- Insomnia
- pytest / unittest
- Swagger (drf-spectacular o drf-yasg)

---

# 🧩 Paso 7 – 🚀 Despliegue (Simulado)

Deben documentar:

- Cómo _sería_ el despliegue.
- Servicios que usarían:
  - Render
  - Railway
  - Heroku
  - PythonAnywhere
- Diagrama simple de despliegue.

---

# 🧩 Paso 8 – 🔁 Mantenimiento y evolución (Simulado)

Incluye:

- Plan de mantenimiento.
- Gestión de errores (issues).
- Plan de mejoras futuras.

**Herramientas sugeridas:**

- GitHub Issues, Jira, Notion, Trello.

---

# 🧩 Paso 9 – 📚 Documentación y presentación final

Deben entregar:

1. Documento final con capturas, diagramas y explicaciones.
2. Sección de tecnologías usadas y simuladas.
3. Presentación de 5–10 diapositivas con:
   - Idea general de la app.
   - Arquitectura.
   - Modelo de datos.
   - Tecnologías.
   - Ejemplos de endpoints probados.

**Herramientas sugeridas:**  
Google Slides, PowerPoint, Canva, Google Docs, Markdown.

---

## ✔️ Notas finales para los aprendices

- La coherencia entre todos los pasos es fundamental.
- Los pasos simulados deben estar tan bien documentados que parezcan reales.
- El backend debe ejecutarse correctamente y responder en JSON.
