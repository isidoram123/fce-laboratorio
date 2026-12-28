# FCE Laboratorio ORL — Prototipo

Prototipo funcional de una **ficha clínica electrónica (FCE)** para un laboratorio docente-asistencial de Otorrinolaringología (audiometría, VIII Par, VNG y VEMPs).

Muestra cómo podría funcionar el sistema. **No es un sistema en producción**: no tiene servidor ni base de datos, y todos los pacientes y usuarios son ficticios.

## Cómo probarlo

Abre `index.html` en el navegador o entra al enlace de GitHub Pages del repositorio.

Ingresa con una de estas cuentas de prueba. La contraseña de todas es `1234`.

| Correo | Perfil |
|---|---|
| r.vidal@institucion.cl | Director / Docente tutor y Administrador TI (dos perfiles: elige con cuál entrar) |
| p.fernandez@institucion.cl | Encargada de laboratorio |
| camila.rojas@alumnos.institucion.cl | Estudiante |
| tomas.fuentes@alumnos.institucion.cl | Estudiante |
| valentina.soto@alumnos.institucion.cl | Estudiante con práctica terminada (cuenta inactiva) |
| d.paredes@institucion.cl | Administrador TI |

En "Opciones de prueba del prototipo", bajo el inicio de sesión, puedes simular una conexión desde fuera del recinto o fuera del horario.

## Módulos

- **Usuarios y perfiles:** cuentas con correo institucional, permisos por perfil configurables y desactivación automática al terminar la práctica. Un mismo usuario puede tener dos perfiles (por ejemplo, docente y administrador) y elige con cuál trabajar.
- **Agenda:** citas con estados (agendado, recepcionado, en atención, atendido, no asiste, reagendado, abandona). Las alertas del paciente se ven en la agenda.
- **Consentimientos:** documento con folio único, firma en papel, escaneo y vinculación a la ficha.
- **Ficha clínica:** al abrirla se ven primero las alertas del paciente y luego los módulos, que se abren de a uno (también hay una vista de ficha completa). Son cinco módulos: identificación, antecedentes mórbidos, historia de atenciones (una línea por atención, se expande con la flecha), documentos adjuntos (exámenes, consentimientos, órdenes médicas y registros migrados) e historial de citas.
- **Atención:** anamnesis, exámenes, orden médica adjunta y audiograma dibujado en vivo.
- **Validación docente:** aprobar o devolver con observaciones, con el historial de cambios del estudiante.
- **Auditoría:** registro de cada acción (quién, cuándo, valor anterior y nuevo), con páginas de 10, 20 o 50 registros.
- **Reportes:** indicadores por día, mes, año o rango de fechas, con atajos rápidos.
- **Respaldos y conservación:** respaldos completos y de cambios, pruebas de restauración y control del plazo de conservación de 15 años (las fichas nunca se borran automáticamente).

## Cambios tras la reunión con la jefatura (22 de diciembre de 2026)

1. Alertas del paciente (alergias, condiciones) visibles al abrir la ficha, en la atención y en la agenda.
2. Ficha separada en cinco módulos que se abren de a uno, con las alertas siempre arriba.
3. Historia de atenciones compactada, con expandir y contraer.
4. "Registros históricos migrados" pasa a "Documentos adjuntos", con tipo de documento.
5. Historial de citas al final, con el recorrido de cada cita.
6. Reportes con selección de día, mes, año o rango de fechas.
7. Auditoría con páginas.
8. Usuario con dos perfiles.
9. Respaldos completos y control de conservación de 15 años.
10. El director también puede agendar horas y registrar pacientes.
11. La encargada puede adjuntar consentimientos informados en la ficha.
12. Filtros en la agenda, la bandeja de revisión, la historia de atenciones y el historial de citas.
13. Las cuentas de prueba completan solas el correo y la contraseña.

## Qué está simulado

- Los datos se guardan solo en el navegador de cada persona (localStorage). Lo que registra una persona no lo ve otra.
- La impresión, la carga de archivos, el código de verificación por celular, la red del laboratorio y el horario.
- Los dominios de correo son de ejemplo.

Para restablecer los datos iniciales, usa "Restablecer datos de ejemplo" en las opciones de prueba del inicio de sesión.
