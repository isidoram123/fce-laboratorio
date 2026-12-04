# FCE Laboratorio ORL — Prototipo

Prototipo funcional de una **ficha clínica electrónica (FCE)** para un laboratorio docente-asistencial de Otorrinolaringología (audiometría, VIII Par, VNG y VEMPs).

Muestra cómo podría funcionar el sistema. **No es un sistema en producción**: no tiene servidor ni base de datos, y todos los pacientes y usuarios son ficticios.

## Cómo probarlo

Abre `index.html` en el navegador o entra al enlace de GitHub Pages del repositorio.

Ingresa con una de estas cuentas de prueba. La contraseña de todas es `1234`.

| Correo | Perfil |
|---|---|
| r.vidal@institucion.cl | Director / Docente tutor |
| p.fernandez@institucion.cl | Encargada de laboratorio |
| camila.rojas@alumnos.institucion.cl | Estudiante |
| tomas.fuentes@alumnos.institucion.cl | Estudiante |
| valentina.soto@alumnos.institucion.cl | Estudiante con práctica terminada (cuenta inactiva) |
| d.paredes@institucion.cl | Administrador TI |

En "Opciones de prueba del prototipo", bajo el inicio de sesión, puedes simular una conexión desde fuera del recinto o fuera del horario.

## Módulos

- **Usuarios y perfiles:** cuentas con correo institucional, permisos por perfil configurables y desactivación automática al terminar la práctica.
- **Agenda:** citas con estados (agendado, recepcionado, en atención, atendido, no asiste, reagendado, abandona).
- **Consentimientos:** documento con folio único, firma en papel, escaneo y vinculación a la ficha.
- **Ficha clínica:** documento completo con identificación, consentimientos, antecedentes, registro cronológico de atenciones, registros históricos y citas.
- **Atención:** anamnesis y exámenes, con el audiograma dibujado en vivo.
- **Validación docente:** aprobar o devolver con observaciones, con el historial de cambios del estudiante.
- **Auditoría:** registro de cada acción (quién, cuándo, valor anterior y nuevo).
- **Reportes:** indicadores de atención, inasistencias y tiempos de validación.
- **Respaldos:** respaldos y pruebas de restauración simulados.

## Qué está simulado

- Los datos se guardan solo en el navegador de cada persona (localStorage). Lo que registra una persona no lo ve otra.
- La impresión, la carga de archivos, el código de verificación por celular, la red del laboratorio y el horario.
- Los dominios de correo son de ejemplo.

Para restablecer los datos iniciales, usa "Restablecer datos de ejemplo" en las opciones de prueba del inicio de sesión.
