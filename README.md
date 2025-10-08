# seguridadpf2
# 🚨 Proyecto: SeguridadPF2

## 🧠 Descripción general
Crea una **aplicación web y móvil** llamada **SeguridadPF2** para la **gestión de rondas de seguridad**, **control de incidencias** y **reportes en tiempo real**.

La app estará orientada a un **centro comercial**, con soporte para distintos **roles de usuario**:

- 👮 **Agente de seguridad** → ejecuta rondas, reporta incidencias.  
- 🧭 **Supervisor** → visualiza rondas e incidencias, genera reportes.  
- ⚙️ **Administrador** → gestiona usuarios, zonas, configuraciones y reportes generales.

---

## 🔐 Pantalla de acceso
- Pantalla de **login** con usuario y contraseña.  
- Validación de **rol** (agente, supervisor, admin).  
- Opción de **recuperar contraseña**.

---

## 📍 Funcionalidades: Agente de seguridad
- Escaneo de **códigos QR** en zonas específicas:
  - Piso 1, Piso 2, Piso 3, Piso 4, Semisótano, Sótano 1.  
- Cada escaneo debe registrar:
  - Fecha y hora exacta  
  - Usuario que escanea  
  - Ubicación (nombre de la zona)
- Registro de **incidencias** con los siguientes campos:
  - Categoría: incendio, riesgo eléctrico, intrusión, limpieza, otro  
  - Descripción  
  - Prioridad: Alta, Media, Baja  
  - Fotografía (opcional)  
  - Estado: Abierta, En proceso, Cerrada  
- Botón de **“Solicitar ayuda”** o **“Reporte rápido”** para emergencias.

---

## 🧭 Funcionalidades: Supervisor
- Panel de control con:
  - Lista de rondas realizadas (por agente, fecha y zona)  
  - Incidencias activas y cerradas  
  - Filtros por zona, categoría y prioridad  
- Cambio de estado de incidencia (Abierta → Cerrada).  
- **Reportes automáticos** (diarios, semanales, mensuales), exportables a PDF o Excel.

---

## ⚙️ Funcionalidades: Administrador
- Gestión de usuarios (crear, editar, eliminar).  
- Registro y edición de zonas con su código QR asignado.  
- Configuración de reportes y backups automáticos.  
- Control de roles y permisos.

---

## 📊 Métricas / KPIs
- % de rondas completadas por turno  
- Nº de incidencias abiertas/cerradas  
- Tiempo promedio de respuesta  
- Actividad por agente

---

## 📱 Diseño sugerido
- **Colores:** Azul oscuro `#0B3D91`, blanco, gris claro  
- **Iconos:** QR, mapa, cámara, alerta, reloj, usuario  
- **Estilo:** Limpio, profesional, botones grandes, tipografía sans-serif  
- Compatible con **Android** e **iOS**

---

## 🧾 Base de datos sugerida
Tablas principales:
- `Usuarios` → nombre, rol, correo, contraseña  
- `Zonas` → nombre, código QR  
- `Rondas` → id_usuario, id_zona, fecha_hora  
- `Incidencias` → id_usuario, id_zona, categoría, descripción, prioridad, foto, estado, fecha_hora

---

## 🚀 Extras
- Dashboard con gráficas y alertas.  
- Notificaciones automáticas al supervisor (incidencias de alta prioridad).  
- Filtros por rango de fechas y zonas.  
- Acceso offline temporal y sincronización posterior.

---

## 🎯 Objetivo final
Automatizar el **control de rondas** y mejorar la **trazabilidad de incidencias** en la seguridad del centro comercial.

---

💡 **Instrucción para Copilot**:  
> Implementa esta aplicación paso a paso utilizando **React + Firebase** o **Next.js + Supabase**, creando los módulos de autenticación, escaneo QR, registro de incidencias, panel de control y reportes.
