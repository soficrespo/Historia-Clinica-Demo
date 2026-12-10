# Sistema de Historia Clínica — Demo

Aplicación web para que médicos de una clínica lleven las **historias clínicas de sus pacientes** de forma segura: fichas, consultas, medicaciones, estudios adjuntos y un panel de administración para gestionar al equipo.

> 🇬🇧 *A web-based medical records system for a small clinic (ASP.NET Core). This repository is a **showcase only**: it contains demo videos and documentation. The source code is private.*

> ⚠️ **Sobre este repositorio:** muestra cómo funciona el sistema y con qué está construido. **El código fuente es privado.** Todos los datos que aparecen en los videos (pacientes, médicos, estudios) son **ficticios**.

---

## 🎬 Demo en video

### 1. Vista del médico



https://github.com/user-attachments/assets/22dba076-7d1f-4975-8157-85f7fdd966ec

### 2. Vista del administrador
*Próximamente.*
<!-- Pegá acá el video del administrador (arrastralo al editor de GitHub) -->

---

## ¿Qué hace?

### Para el médico
- **Pacientes:** fichas con búsqueda por nombre, apellido o DNI. Cada médico ve **solo sus propios pacientes**.
- **Historia clínica por consultas**, organizada en solapas: información general, antecedentes, examen físico, diagnóstico y tratamiento.
- **Cálculos automáticos:** IMC, peso ideal y contextura (según muñeca y talla).
- **Dictado por voz** para cargar el texto de la consulta (en navegadores compatibles).
- **Evolución del peso** del paciente en un gráfico.
- **Medicaciones** activas y suspendidas, con el motivo de la suspensión.
- **Alertas y pendientes** por paciente, que se muestran al abrir su ficha.
- **Estudios adjuntos** (PDF e imágenes) en cada consulta.
- **Edición limitada a 48 horas:** una consulta ya cerrada no se puede modificar.
- **Descarga de la historia clínica completa en PDF.**
- **Panel con estadísticas:** consultas del día, la semana y el mes, pacientes y últimas consultas.

### Para el administrador
- **Alta de médicos** con su especialidad (nutricionista, cardiólogo).
- **Desactivar y reactivar** médicos: cortan el acceso al instante, sin perder sus datos.
- **Exportar todo lo de un médico** cuando se va, en un ZIP pensado para que lo entienda cualquiera: una carpeta por paciente con su historia clínica en PDF y sus estudios, más un listado para Excel.
- **Eliminar definitivamente** a un médico con todos sus datos y archivos, para liberar espacio (con confirmación).
- **Registro de auditoría:** quién vio, creó, editó, descargó o eliminó información, y cuándo. No guarda datos clínicos.
- **Control del espacio** que usa cada médico.

---

## 🔒 Seguridad y privacidad

Al tratarse de datos de salud, la seguridad fue un eje del diseño:

- Cada médico accede **únicamente a sus pacientes**; los accesos cruzados están bloqueados y probados.
- **Auditoría** de las acciones sobre la información de pacientes.
- **Bloqueo de la cuenta** tras varios intentos fallidos de ingreso.
- Los archivos adjuntos **no son públicos**: solo se pueden abrir con la sesión iniciada y siendo el dueño.
- Validación del contenido real de los archivos subidos, no solo de su extensión.
- Cookies de sesión seguras, protección contra falsificación de formularios (CSRF) y cabeceras de seguridad.
- Sin credenciales por defecto en producción.
- Baja de un médico en tres pasos controlados: exportar → desactivar → eliminar.

---

## 🛠️ Tecnologías

| Área | Tecnología |
|---|---|
| Lenguajes | **C#** (lógica del servidor) · **HTML5** y **CSS3** (pantallas) · **JavaScript** (interacciones, gráficos y dictado por voz) |
| Framework | **.NET 10** · **ASP.NET Core MVC** (vistas Razor) |
| Usuarios y roles | **ASP.NET Core Identity** (Administrador, Nutricionista, Cardiólogo) |
| Acceso a datos | **Entity Framework Core** con migraciones |
| Generación de PDF | **QuestPDF** |
| Interfaz | **Bootstrap** · **jQuery** · **Chart.js** |
| Dictado por voz | **Web Speech API** del navegador |
| Herramientas | Visual Studio · Git · GitHub |

### Estado de la infraestructura

| Pieza | Hoy (desarrollo) | Destino en producción |
|---|---|---|
| Base de datos | SQLite | **PostgreSQL en Supabase** *(en camino)* |
| Archivos adjuntos | Disco local, detrás de una capa de almacenamiento intercambiable | **Cloudflare R2** *(en camino)* |
| Hosting de la aplicación | Equipo de desarrollo | **Railway** *(en camino)* |

```mermaid
flowchart LR
    U["Médico o administrador<br/>(navegador en PC o tablet)"] -->|HTTPS| A["Aplicación web<br/>ASP.NET Core MVC"]
    A --> D[("Base de datos<br/>SQLite hoy → PostgreSQL / Supabase")]
    A --> F[("Archivos adjuntos<br/>disco local hoy → Cloudflare R2")]
    A --> P["PDF de la historia clínica<br/>QuestPDF"]
```

---

## 🗺️ Estado del proyecto

- [x] Pacientes, consultas, antecedentes, medicaciones y alertas
- [x] Adjuntos de estudios (PDF e imágenes)
- [x] Cálculos automáticos y dictado por voz
- [x] Roles y gestión de médicos
- [x] Registro de auditoría
- [x] Exportación completa y eliminación de datos de un médico
- [x] Endurecimiento de seguridad previo a producción
- [ ] Migración a PostgreSQL (Supabase)
- [ ] Archivos en Cloudflare R2
- [ ] Despliegue en Railway
- [ ] Autenticación en dos pasos para los médicos

---

## 📄 Uso y derechos

Proyecto personal en desarrollo. **Todos los derechos reservados**: el código no es de uso libre y este repositorio no incluye ninguna licencia de reutilización.

**Autora:** [@soficrespo](https://github.com/soficrespo)
