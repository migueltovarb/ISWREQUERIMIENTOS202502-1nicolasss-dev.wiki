## HU-035: Generar Certificado de Vacunaci├│n

### Descripci├│n

**Como:** Veterinario
**Quiero:** generar un certificado de vacunaci├│n en PDF
**Para:** entregar al propietario un documento oficial que demuestre que su mascota est├í vacunada

---

### Criterios de aceptaci├│n

1. **Acceso desde Historial Cl├¡nico**
   - Desde el historial cl├¡nico de la mascota, debe haber una opci├│n 'Generar Certificado de Vacunaci├│n'.

2. **Selecci├│n de Vacunas**
   - Permitir seleccionar qu├® vacunas incluir en el certificado (mostrar lista de vacunas registradas).
   - Mostrar: Nombre de vacuna, Fecha de aplicaci├│n, Pr├│xima dosis (si aplica).

3. **Datos del Certificado**
   - El certificado debe incluir:
     - Logo de la veterinaria
     - Datos de la mascota: Nombre, Especie, Raza, Edad, Propietario
     - Tabla de vacunas seleccionadas
     - Firma y sello del veterinario
     - Fecha de emisi├│n
     - N├║mero de certificado ├║nico

4. **Generaci├│n en PDF**
   - Al confirmar, generar certificado en formato PDF.
   - Permitir descarga inmediata.

5. **Registro de Emisi├│n**
   - Registrar en el sistema: Fecha de emisi├│n, Veterinario que lo emiti├│, Vacunas incluidas.

6. **Vista Previa**
   - Mostrar vista previa antes de la generaci├│n final.

### Wireframe

## HU-033: Desactivar Usuario

### Descripci├│n

**Como:** Administrador
**Quiero:** desactivar un usuario
**Para:** restringir el acceso a personal que ya no labora en la veterinaria

---

### Criterios de aceptaci├│n

1. **Opci├│n de Estado**
   - En la gesti├│n de usuarios, debe existir un control (switch o bot├│n) para cambiar el estado entre 'Activo' y 'Inactivo'.

2. **Confirmaci├│n de Acci├│n**
   - Al intentar desactivar, solicitar confirmaci├│n: '┬┐Seguro que desea desactivar a este usuario?'.

3. **Restricci├│n de Acceso**
   - Un usuario con estado 'Inactivo' NO debe poder iniciar sesi├│n en el sistema.
   - Si intenta ingresar, mostrar mensaje: 'Su cuenta ha sido desactivada. Contacte al administrador'.

4. **Registro en Logs**
   - Registrar el cambio de estado con timestamp y motivo (opcional).

### Wireframe

## HU-034: Modificar Usuario

### Descripci├│n

**Como:** Administrador
**Quiero:** modificar los datos de un usuario existente
**Para:** mantener la informaci├│n actualizada y corregir errores

---

### Criterios de aceptaci├│n

1. **B├║squeda de Usuario**
   - El sistema debe permitir buscar usuarios por nombre o documento para su edici├│n.

2. **Edici├│n de Campos**
   - Permitir modificar: Nombre, Apellido, Rol.
   - El correo electr├│nico NO debe ser modificable (o requerir validaci├│n especial).
   - La contrase├▒a se gestiona por separado (recuperaci├│n).

3. **Validaciones**
   - Validar que los campos obligatorios no queden vac├¡os.

4. **Confirmaci├│n**
   - Mostrar mensaje de ├®xito al guardar cambios: 'Usuario actualizado correctamente'.

### Wireframe

## HU-032: Gesti├│n de Lista de Espera

### Descripci├│n

Como: Personal Administrativo
Quiero: Registrar pacientes en una lista de espera
Para: Optimizar la ocupaci├│n y atender pacientes cuando se liberen espacios

--------

### Criterios de aceptaci├│n

1. Registro en Lista de Espera
    ÔÇó Permitir agregar un paciente a la lista de espera indicando servicio y prioridad.

2. Prioridades
    ÔÇó Las prioridades deben ser: Emergencias > Cirug├¡as > Servicios m├®dicos > Peluquer├¡a > Venta de productos.

3. Notificaci├│n de Cupo
    ÔÇó Cuando se cancele una cita, el sistema debe sugerir pacientes de la lista de espera compatibles con el horario liberado.

--------

### Wireframe

## HU-031: Reasignar Cita por Indisponibilidad

### Descripci├│n

Como: Personal Administrativo
Quiero: Reasignar una cita a otro veterinario o reprogramarla
Para: Asegurar la atenci├│n del paciente cuando el veterinario original no est├í disponible

--------

### Criterios de aceptaci├│n

1. Detecci├│n de Indisponibilidad
    ÔÇó Si un veterinario marca indisponibilidad, el sistema debe alertar sobre las citas afectadas.

2. Reasignaci├│n
    ÔÇó Permitir seleccionar otro veterinario disponible en el mismo horario.
    ÔÇó O permitir reprogramar la cita con el mismo veterinario en otro horario.

3. Notificaci├│n
    ÔÇó Notificar al propietario sobre el cambio de veterinario o la necesidad de reprogramar.

--------

### Wireframe

## HU-030: Marcar Inasistencia

### Descripci├│n

Como: Personal Administrativo o Veterinario
Quiero: Marcar una cita como inasistencia
Para: Registrar que el propietario no se present├│ y liberar la agenda si es necesario

--------

### Criterios de aceptaci├│n

1. Opci├│n de Inasistencia
    ÔÇó En el detalle de la cita o agenda, debe haber una opci├│n para marcar 'Inasistencia'.

2. Confirmaci├│n
    ÔÇó El sistema debe solicitar confirmaci├│n antes de cambiar el estado.

3. Registro
    ÔÇó La cita debe cambiar de estado a 'Inasistencia'.
    ÔÇó Se debe registrar la fecha y hora del cambio.

4. Notificaci├│n (Opcional)
    ÔÇó Se podr├¡a notificar al propietario sobre la inasistencia registrada.

--------

### Wireframe

## HU-028: Respaldo autom├ítico diario y recuperaci├│n

### Descripci├│n

**Como:** Administrador
**Quiero:** respaldo autom├ítico y recuperaci├│n
**Para:** proteger la informaci├│n del sistema

Creado para enlazar con la wiki 4.-CaracterÔö£┬ísticas-del-Sistema.

## HU-026: Gestionar Estado de Servicios

### Descripci├│n

**Como:** Administrador
**Quiero:** activar y desactivar servicios veterinarios
**Para:** controlar qu├® servicios est├ín disponibles para ser agendados

---

### Criterios de aceptaci├│n

1. **Activar Servicio**
   - En servicios inactivos, opci├│n para activar.
   - Una vez activo, aparece inmediatamente en opciones de agendamiento.

2. **Desactivar Servicio**
   - En servicios activos, opci├│n para desactivar.
   - Validar que no haya citas futuras con este servicio.
   - Si hay citas, mostrar advertencia y no permitir desactivaci├│n.

3. **Estado Visible**
   - Indicador visual claro del estado (Activo/Inactivo).

### Wireframe

## HU-025: Configuraci├│n de servicios y duraciones

### Descripci├│n

**Como:** Administrativo
**Quiero:** configurar servicios y duraciones
**Para:** definir oferta de atenci├│n

Creado para enlazar con la wiki 4.-CaracterÔö£┬ísticas-del-Sistema.

## HU-024: Generaci├│n y Exportaci├│n de Reportes

### Descripci├│n

**Como:** Administrador
**Quiero:** generar reportes y exportarlos en diferentes formatos
**Para:** analizar citas, servicios, pacientes y veterinarios

---

### Criterios de aceptaci├│n

1. **Tipos de Reportes**
   - Citas (por fecha, estado, servicio, veterinario).
   - Servicios m├ís solicitados.
   - Pacientes (por especie, propietario).
   - Veterinarios (por cantidad de citas atendidas).

2. **Filtros**
   - Permite filtrar por rango de fechas, estado, servicio o veterinario.

3. **Exportaci├│n**
   - Exportar en formato PDF y Excel.

4. **Visualizaci├│n**
   - Mostrar vista previa antes de exportar.

### Wireframe

## HU-029: Registrar Emergencias

### Descripci├│n

**Como:** Administrativo
**Quiero:** registrar emergencias
**Para:** priorizar atenci├│n urgente sin restricciones de anticipaci├│n

Creado para enlazar con la wiki 4.-CaracterÔö£┬ísticas-del-Sistema.

## HU-027: Registrar Usuario

### Descripci├│n

**Como:** Administrador
**Quiero:** registrar nuevos usuarios en el sistema
**Para:** permitir que el personal acceda a las funcionalidades seg├║n su rol

---

### Criterios de aceptaci├│n

1. **Formulario de Registro**
   - El sistema debe presentar un formulario con los siguientes campos obligatorios:
     - **Nombre y Apellido:** Texto.
     - **Correo Electr├│nico:** Texto con validaci├│n de formato y unicidad.
     - **Rol:** Lista desplegable (Veterinario, Personal Administrativo, Propietario).
     - **Contrase├▒a:** M├¡nimo 8 caracteres.

2. **Validaci├│n de Unicidad**
   - El sistema debe validar que el correo electr├│nico no est├® registrado previamente.
   - Si existe, mostrar mensaje: 'El correo ya est├í registrado'.

3. **Creaci├│n Exitosa**
   - Al guardar, el sistema debe crear el usuario con estado 'Activo'.
   - Mostrar mensaje de ├®xito: 'Usuario registrado correctamente'.

4. **Registro en Logs**
   - Registrar la acci├│n de creaci├│n con timestamp y usuario administrador responsable.

### Wireframe

## HU-023: Consulta de Historial de Pagos

### Descripci├│n

**Como:** Administrativo
**Quiero:** consultar historial de pagos
**Para:** auditar cobros y estados

## DescripciÔö£Ôöén
Como propietario de mascota o personal administrativo autorizado quiero poder consultar el historial completo de pagos para realizar seguimiento financiero y verificar el estado de las transacciones.

## Criterios de aceptaciÔö£Ôöén
- Los propietarios deben poder consultar solo su propio historial de pagos asociado a sus mascotas
- El personal administrativo (administradores, coordinadores y personal financiero) debe poder consultar el historial de pagos de todos los propietarios
- El historial debe mostrar para cada pago: monto, tipo de pago, fecha, referencia/comprobante, estado y factura asociada
- El sistema debe permitir filtrar los pagos por: rango de fechas, tipo de pago, monto mÔö£┬ínimo/mÔö£├¡ximo y estado
- Los resultados deben ordenarse por fecha de mÔö£├¡s reciente a mÔö£├¡s antigua
- Cada entrada del historial debe incluir un enlace para descargar la factura PDF correspondiente
- Para pagos con tarjeta, solo deben mostrarse los Ôö£Ôòæltimos 4 dÔö£┬ígitos del nÔö£Ôòæmero de tarjeta
- El sistema debe proporcionar opciones de bÔö£Ôòæsqueda por nÔö£Ôòæmero de factura, referencia o nombre del propietario
- Los usuarios administrativos deben poder exportar el historial de pagos en formato CSV para anÔö£├¡lisis externos
- El sistema debe mostrar totales acumulados (nÔö£Ôòæmero de pagos, monto total) segÔö£Ôòæn los filtros aplicados
- Los propietarios deben poder ver el estado de cada pago (completado, pendiente, fallido)
- La consulta del historial debe ser rÔö£├¡pida y responsive incluso con grandes volÔö£Ôòæmenes de datos

**Wireframe**

## HU-022: Generaci├│n de Facturas en PDF

### Descripci├│n

**Como:** Administrativo
**Quiero:** emitir facturas PDF
**Para:** generar comprobantes fiscales

## DescripciÔö£Ôöén
Como administrador o personal autorizado quiero poder generar facturas en formato PDF con toda la informaciÔö£Ôöén fiscal requerida para proporcionar comprobantes formales a los propietarios de mascotas.

## Criterios de aceptaciÔö£Ôöén
- El sistema debe generar facturas en formato PDF descargable
- La factura debe incluir: fecha de emisiÔö£Ôöén, datos completos del propietario (nombre, documento, direcciÔö£Ôöén), nombre de la mascota, lista detallada de servicios y productos
- La factura debe mostrar cÔö£├¡lculos claros: subtotal, impuestos aplicables y total a pagar
- El diseÔö£ÔûÆo del PDF debe ser profesional e incluir el logo de la organizaciÔö£Ôöén y informaciÔö£Ôöén fiscal
- Cada factura debe tener un nÔö£Ôòæmero Ôö£Ôòænico y consecutivo
- El sistema debe permitir generar la factura automÔö£├¡ticamente despuÔö£┬«s de registrar un pago exitoso
- Los usuarios autorizados deben poder re-generar facturas desde el historial de pagos
- El PDF generado debe ser compatible con lectores estÔö£├¡ndar y mantener el formato al imprimir
- La factura debe incluir desglose de impuestos por Ôö£┬ítem cuando corresponda
- El sistema debe almacenar una copia digital de cada factura generada
- Los propietarios deben poder descargar sus facturas desde su Ôö£├¡rea personal
- La generaciÔö£Ôöén de la factura debe ser rÔö£├¡pida y no demorar mÔö£├¡s de 10 segundos

**Wireframe**

## HU-021: Registro Seguro de Pagos

### Descripci├│n

**Como:** Administrativo
**Quiero:** registrar pagos
**Para:** mantener el control de cobranzas

## DescripciÔö£Ôöén
Como administrador o personal autorizado del sistema quiero poder registrar los pagos realizados por los servicios veterinarios de forma segura manteniendo la confidencialidad de los datos sensibles.

## Criterios de aceptaciÔö£Ôöén
- Solo usuarios autorizados (administradores, coordinadores y personal financiero) deben poder registrar pagos
- El formulario de registro debe incluir campos para: monto, tipo de pago (Efectivo/Tarjeta/Transferencia), fecha y referencia/comprobante
- El monto debe ser un valor numÔö£┬«rico positivo y obligatorio
- La fecha de pago no debe ser futura y debe validarse como fecha vÔö£├¡lida
- Para pagos con tarjeta, el sistema debe implementar tokenizaciÔö£Ôöén almacenando solo los Ôö£Ôòæltimos 4 dÔö£┬ígitos
- La informaciÔö£Ôöén completa de la tarjeta no debe almacenarse en la base de datos bajo ninguna circunstancia
- Los pagos deben asociarse automÔö£├¡ticamente a la factura o servicio correspondiente
- La referencia/comprobante es obligatoria para transferencias y opcional para efectivo
- El sistema debe generar un nÔö£Ôòæmero de transacciÔö£Ôöén Ôö£Ôòænico para cada pago registrado
- Todos los registros de pago deben incluir timestamp de creaciÔö£Ôöén y usuario que lo realizÔö£Ôöé
- El sistema debe mostrar confirmaciÔö£Ôöén inmediata del pago registrado exitosamente
- Debe existir validaciÔö£Ôöén para evitar registros duplicados de pagos

**Wireframe**

## HU-020: Adjuntar Archivos al Historial Cl├¡nico

### Descripci├│n

**Como:** Veterinario/Administrativo
**Quiero:** adjuntar documentos al historial
**Para:** conservar resultados y ├│rdenes m├®dicas

## DescripciÔö£Ôöén
Como veterinario quiero poder adjuntar archivos de apoyo al historial clÔö£┬ínico para complementar la informaciÔö£Ôöén mÔö£┬«dica con evidencia visual y documental.

## Criterios de aceptaciÔö£Ôöén
- Solo veterinarios y coordinadores deben poder adjuntar archivos al historial clÔö£┬ínico
- El sistema debe permitir adjuntar archivos en formatos: PDF, JPG, PNG con tamaÔö£ÔûÆo mÔö£├¡ximo de 10MB por archivo
- Cada adjunto debe asociarse a un registro especÔö£┬ífico del historial clÔö£┬ínico
- El sistema debe mostrar una lista de archivos adjuntos para cada registro del historial
- Debe mantenerse una auditorÔö£┬ía inmutable que registre: quÔö£┬« archivo fue adjuntado, por quiÔö£┬«n, cuÔö£├¡ndo y a quÔö£┬« registro pertenece
- Los usuarios deben poder visualizar los archivos adjuntos directamente en la plataforma
- El sistema debe validar el tipo y tamaÔö£ÔûÆo de archivo antes de permitir la carga
- Los archivos adjuntos no deben poder eliminarse para mantener la integridad del historial
- Los propietarios deben poder ver los archivos adjuntos de sus mascotas pero no modificarlos

**Wireframe**

## HU-019: Consulta de Historiales Cl├¡nicos por Propietario

### Descripci├│n

**Como:** Veterinario/Administrativo
**Quiero:** consultar historiales por mascota/propietario
**Para:** apoyar decisiones cl├¡nicas

## DescripciÔö£Ôöén
Como propietario de una mascota o veterinario autorizado quiero poder consultar el historial clÔö£┬ínico completo de las mascotas para realizar seguimiento de su estado de salud.

## Criterios de aceptaciÔö£Ôöén
- Los propietarios deben poder consultar solo el historial de sus propias mascotas
- Los veterinarios y coordinadores deben poder consultar historiales de todas las mascotas
- La consulta debe mostrar el historial completo ordenado cronolÔö£Ôöégicamente (mÔö£├¡s reciente primero)
- Cada entrada del historial debe mostrar: fecha, diagnÔö£Ôöéstico, tratamiento, vacunas, procedimientos, evoluciÔö£Ôöén y veterinario responsable
- El sistema debe permitir filtrar el historial por rango de fechas o tipo de consulta
- Los propietarios no deben poder modificar el historial clÔö£┬ínico, solo consultarlo
- La informaciÔö£Ôöén debe presentarse de forma clara y legible para no profesionales
- Debe existir opciÔö£Ôöén para exportar el historial completo en formato PDF

**Wireframe**

## HU-018: Registro de Historiales Cl├¡nicos de Mascotas

### Descripci├│n

**Como:** Veterinario
**Quiero:** registrar diagn├│sticos y tratamientos
**Para:** documentar la atenci├│n m├®dica

# Historia de Usuario: Registro de Historiales ClÔö£┬ínicos de Mascotas

## DescripciÔö£Ôöén
Como veterinario o coordinador de la organizaciÔö£Ôöén quiero poder registrar y actualizar los historiales clÔö£┬ínicos de las mascotas para mantener un seguimiento completo de su salud y tratamientos.

## Criterios de aceptaciÔö£Ôöén
- Solo usuarios autorizados (veterinarios y coordinadores) deben poder registrar historiales clÔö£┬ínicos
- El formulario de registro debe incluir campos para: fecha de consulta, diagnÔö£Ôöéstico, tratamiento, vacunas aplicadas, procedimientos realizados, evoluciÔö£Ôöén y veterinario responsable
- Todos los campos deben ser obligatorios excepto vacunas y procedimientos
- El sistema debe validar que la fecha de consulta no sea futura
- Cada registro debe asociarse automÔö£├¡ticamente a una mascota especÔö£┬ífica del sistema
- El veterinario responsable debe seleccionarse de una lista de veterinarios autorizados
- El sistema debe mantener un historial completo de todas las consultas de cada mascota ordenado por fecha
- Los registros deben incluir timestamp de creaciÔö£Ôöén y Ôö£Ôòæltima modificaciÔö£Ôöén
- Solo el veterinario que creÔö£Ôöé el registro o un coordinador deben poder modificarlo

**Wireframe**

## HU-017: Configurar Preferencias de Notificaci├│n

### Descripci├│n

**Como:** Veterinario, Personal Administrativo o Propietario
**Quiero:** configurar mis preferencias de notificaci├│n
**Para:** elegir c├│mo y cu├índo recibir las notificaciones del sistema

---

### Criterios de aceptaci├│n

1. **Opciones de Canal**
   - Seleccionar canal preferido: Email, SMS o WhatsApp.

2. **Tipos de Notificaci├│n**
   - Activar/Desactivar por tipo: Confirmaciones, Recordatorios, Cancelaciones, Resultados.

3. **Guardado**
   - Al guardar, aplicar preferencias inmediatamente.

### Wireframe

## HU-016: Notificaciones del Sistema

### Descripci├│n

**Como:** Veterinario, Personal Administrativo o Propietario
**Quiero:** recibir y consultar notificaciones del sistema
**Para:** estar informado sobre confirmaciones, recordatorios, cancelaciones y resultados

---

### Criterios de aceptaci├│n

1. **Env├¡o Autom├ítico**
   - Confirmaci├│n al agendar cita.
   - Recordatorio 1-2 d├¡as antes de la cita.
   - Notificaci├│n de cancelaci├│n o reprogramaci├│n.
   - Notificaci├│n de resultados disponibles.

2. **Panel de Notificaciones**
   - Mostrar lista de notificaciones (le├¡das/no le├¡das).
   - Marcar como le├¡da al hacer clic.

3. **Canales Configurables**
   - Seg├║n preferencias del usuario: Email, SMS o WhatsApp.

### Wireframe

## HU-015: Cancelar Citas con Anticipaci├│n M├¡nima

### Descripci├│n

**Como:** Personal Administrativo, Veterinario o Propietario  
**Quiero:** cancelar citas existentes con m├¡nimo 6 horas de anticipaci├│n  
**Para:** liberar espacios en la agenda cuando no se pueda asistir, permitiendo que otros puedan utilizar ese horario

---

### Criterios de aceptaci├│n

1. **Acceso a la cancelaci├│n**
   - El sistema debe permitir seleccionar una cita existente desde la agenda visual o lista de citas
   - Debe mostrarse un bot├│n/opci├│n "Cancelar" en los detalles de cada cita

2. **Validaci├│n de la regla de 6 horas**
   - El sistema debe validar autom├íticamente que la cancelaci├│n se realice con al menos 6 horas de anticipaci├│n a la fecha/hora original
   - Si se intenta cancelar con menos de 6 horas de anticipaci├│n, mostrar mensaje: "La cancelaci├│n requiere al menos 6 horas de anticipaci├│n"

3. **Proceso de cancelaci├│n**
   - Al seleccionar "Cancelar", el sistema debe solicitar confirmaci├│n y un motivo de cancelaci├│n (obligatorio)
   - El motivo debe seleccionarse de una lista predefinida (ej: "Propietario no puede asistir", "Mascota enferma", "Problema de agenda", etc.) con opci├│n de "Otro" para texto libre

4. **Confirmaci├│n y notificaciones**
   - Al confirmar, el sistema debe cancelar la cita y liberar el horario en la agenda
   - Mostrar mensaje: "Cita cancelada exitosamente"
   - Enviar notificaci├│n autom├ítica al propietario sobre la cancelaci├│n seg├║n sus preferencias

5. **Manejo de excepciones**
   - Para emergencias, el sistema debe permitir cancelaci├│n sin la restricci├│n de 6 horas (requiere autorizaci├│n especial)
   - El administrador puede anular la regla de 6 horas en casos justificados

6. **Efectos de la cancelaci├│n**
   - La cita debe marcarse como "Cancelada" en el sistema, sin eliminarla, para mantener historial
   - El horario debe quedar disponible para nuevas citas
   - Si la cita ten├¡a productos asociados (medicamentos recetados), se debe mantener el registro para auditor├¡a

7. **Registro en logs de auditor├¡a**
   - El sistema debe registrar cada cancelaci├│n con:
     - **Timestamp**
     - **Usuario** que realiz├│ la cancelaci├│n
     - **Cita** cancelada
     - **Motivo** de cancelaci├│n
     - **IP** desde donde se realiz├│

8. **Diferenciaci├│n por rol**
   - **Personal Administrativo:** Puede cancelar cualquier cita
   - **Veterinarios:** Pueden cancelar solo sus propias citas
   - **Propietarios:** Pueden cancelar solo sus propias citas (v├¡a portal)

---

### Wireframe

## HU-014: Reprogramar Citas con Anticipaci├│n M├¡nima

### Descripci├│n

**Como:** Personal Administrativo, Veterinario o Propietario  
**Quiero:** reprogramar citas existentes con m├¡nimo 12 horas de anticipaci├│n  
**Para:** ajustar la agenda cuando surgen imprevistos, respetando el tiempo necesario para la reorganizaci├│n de recursos

---

### Criterios de aceptaci├│n

1. **Acceso a la reprogramaci├│n**
   - El sistema debe permitir seleccionar una cita existente desde la agenda visual o lista de citas
   - Debe mostrarse un bot├│n/opci├│n "Reprogramar" en los detalles de cada cita

2. **Validaci├│n de la regla de 12 horas**
   - El sistema debe validar autom├íticamente que la reprogramaci├│n se realice con al menos 12 horas de anticipaci├│n a la fecha/hora original
   - Si se intenta reprogramar con menos de 12 horas de anticipaci├│n, mostrar mensaje: "La reprogramaci├│n requiere al menos 12 horas de anticipaci├│n"

3. **Proceso de reprogramaci├│n**
   - Al seleccionar "Reprogramar", el sistema debe mostrar un formulario con:
     - Fecha y hora actual de la cita (solo lectura)
     - Selector para nueva fecha y hora
     - Campo para motivo de reprogramaci├│n (opcional)
   - Mostrar la disponibilidad del veterinario en tiempo real para la nueva fecha

4. **Confirmaci├│n y notificaciones**
   - Al confirmar, el sistema debe actualizar la cita con la nueva fecha/hora
   - Mostrar mensaje: "Cita reprogramada exitosamente"
   - Enviar notificaci├│n autom├ítica al propietario sobre el cambio seg├║n sus preferencias

5. **Manejo de excepciones**
   - Para emergencias, el sistema debe permitir reprogramaci├│n sin la restricci├│n de 12 horas (requiere autorizaci├│n especial)
   - El administrador puede anular la regla de 12 horas en casos justificados

6. **Validaciones adicionales**
   - La nueva fecha/hora debe estar dentro del horario laboral
   - Validar que no genere conflictos con otras citas del mismo veterinario
   - Permitir reprogramaci├│n m├║ltiple para la misma cita (cumpliendo siempre la regla de 12 horas)

7. **Registro en logs de auditor├¡a**
   - El sistema debe registrar cada reprogramaci├│n con:
     - **Timestamp**
     - **Usuario** que realiz├│ la reprogramaci├│n
     - **Cita** reprogramada
     - **Fecha/hora anterior** y **nueva fecha/hora**
     - **Motivo** de reprogramaci├│n (si se proporcion├│)
     - **IP** desde donde se realiz├│

8. **Diferenciaci├│n por rol**
   - **Personal Administrativo:** Puede reprogramar cualquier cita
   - **Veterinarios:** Pueden reprogramar solo sus propias citas
   - **Propietarios:** Pueden reprogramar solo sus propias citas (v├¡a portal)

---

### Wireframe

## HU-013: Visualizar Agenda de Veterinarios en Calendario

### Descripci├│n

**Como:** Veterinario o Personal Administrativo  
**Quiero:** visualizar la agenda de citas de los veterinarios en un calendario visual  
**Para:** tener una vista clara de las citas programadas y planificar mi trabajo diario

---

### Criterios de aceptaci├│n

1. **Vista de calendario**
   - El sistema debe mostrar un calendario visual semanal o mensual con las citas agendadas
   - Cada cita debe mostrarse como un bloque con informaci├│n b├ísica: mascota, servicio y hora

2. **Filtrado por veterinario**
   - Debe permitir seleccionar un veterinario espec├¡fico para ver su agenda individual
   - Opci├│n de ver la agenda de todos los veterinarios simult├íneamente (con colores diferenciados)

3. **Navegaci├│n en el calendario**
   - Botones para navegar entre semanas y meses
   - Vista r├ípida del d├¡a actual
   - Opci├│n de cambiar entre vista semanal y mensual

4. **Detalles de las citas**
   - Al hacer clic en una cita, debe mostrar informaci├│n completa: propietario, mascota, servicio, observaciones
   - Opciones r├ípidas desde el calendario: reprogramar, cancelar, ver historial

5. **Indicadores visuales**
   - Diferentes colores para distintos tipos de servicios (consulta, emergencia, cirug├¡a, etc.)
   - Indicadores para citas de emergencia, inasistencias, citas confirmadas

6. **Informaci├│n contextual**
   - Mostrar el horario laboral configurado en el calendario
   - Indicar d├¡as festivos o d├¡as con horario especial

7. **Accesibilidad**
   - Los veterinarios deben poder ver solo su propia agenda completa
   - El personal administrativo puede ver todas las agendas

---

### Wireframe

## HU-011: Agendar Citas B├ísicas

### Descripci├│n

**Como:** Personal Administrativo  
**Quiero:** agendar citas seleccionando propietario, mascota, servicio, veterinario, fecha y hora  
**Para:** organizar la atenci├│n de las mascotas y gestionar la agenda de la veterinaria

---

### Criterios de aceptaci├│n

1. **Formulario de agendamiento**
   - El sistema debe presentar un formulario con los siguientes campos:
     - **Propietario:** Campo de b├║squeda y selecci├│n obligatoria (debe buscar y permitir seleccionar un propietario existente)
     - **Mascota:** Lista desplegable obligatoria que se carga con las mascotas del propietario seleccionado
     - **Servicio:** Lista desplegable obligatoria con servicios activos (consulta, vacunaci├│n, etc.)
     - **Veterinario:** Lista desplegable obligatoria con veterinarios activos
     - **Fecha:** Selector de fecha obligatorio (solo fechas futuras, dentro del horario laboral)
     - **Hora:** Selector de hora obligatorio (en intervalos de 15 minutos, dentro del horario laboral)

2. **Validaciones b├ísicas**
   - No se pueden agendar citas en fechas pasadas
   - Las citas deben estar dentro del horario laboral configurado (lunes a s├íbado 8:00-18:00)
   - Validaci├│n de que todos los campos obligatorios est├®n completos

3. **Confirmaci├│n de agendamiento**
   - Al hacer clic en "Agendar Cita", el sistema debe guardar la cita y mostrar mensaje: "Cita agendada exitosamente"
   - En caso de error, mostrar mensaje espec├¡fico indicando la causa del problema

4. **Notificaci├│n autom├ítica**
   - Al agendar exitosamente, enviar notificaci├│n de confirmaci├│n al propietario seg├║n sus preferencias

5. **Registro en logs**
   - El sistema debe registrar cada cita agendada con:
     - **Timestamp**
     - **Usuario** que realiz├│ el agendamiento
     - **Detalles de la cita** (propietario, mascota, servicio, veterinario, fecha, hora)
     - **IP** desde donde se realiz├│ el agendamiento

---

### Wireframe

## HU-010: Transferir Mascota

### Descripci├│n

**Como:** Personal Administrativo
**Quiero:** transferir una mascota de un propietario a otro
**Para:** actualizar la propiedad cuando cambia el due├▒o y mantener historial de transferencias

---

### Criterios de aceptaci├│n

1. **Selecci├│n**
   - Seleccionar la mascota y el nuevo propietario.

2. **Confirmaci├│n**
   - Solicitar confirmaci├│n mostrando datos de ambos propietarios.

3. **Registro de Historial**
   - Registrar: Propietario anterior, Propietario nuevo, Fecha de transferencia, Usuario que realiz├│ la transferencia.

4. **Consulta de Historial**
   - Desde el perfil de la mascota, mostrar historial completo de transferencias.

### Wireframe

## HU-009: Modificaci├│n de Informaci├│n de Mascotas

### Descripci├│n

**Como:** Personal Administrativo o Veterinario  
**Quiero:** modificar la informaci├│n de mascotas existentes en el sistema  
**Para:** mantener actualizados los datos de las mascotas cuando haya cambios en su informaci├│n m├®dica o personal

---

### Criterios de aceptaci├│n

1. **Acceso a la modificaci├│n**
   - El sistema debe permitir buscar mascotas existentes por nombre, especie, raza o propietario
   - Al seleccionar una mascota, debe mostrarse un formulario con sus datos actuales precargados

2. **Campos editables y restricciones**
   - **Nombre:** Campo editable (2-50 caracteres, obligatorio)
   - **Especie:** Lista desplegable editable (obligatorio)
   - **Raza:** Campo de texto editable (obligatorio)
   - **Edad:** Campo num├®rico editable (ÔëÑ0, obligatorio)
   - **Peso:** Campo num├®rico editable (valor positivo, opcional)
   - **Sexo:** Lista desplegable editable (opcional)
   - **Observaciones:** Campo de texto editable (m├íximo 300 caracteres, opcional)
   - **Propietario original:** Campo de solo lectura, no editable

3. **Validaciones de modificaci├│n**
   - El sistema debe validar en tiempo real los formatos y longitudes de los campos
   - Mostrar mensajes de error espec├¡ficos para cada campo que no cumpla las validaciones
   - El bot├│n "Guardar Cambios" debe estar deshabilitado si hay errores de validaci├│n

4. **Confirmaci├│n de cambios**
   - Al hacer clic en "Guardar Cambios", el sistema debe actualizar la informaci├│n y mostrar: "Informaci├│n de la mascota actualizada exitosamente"
   - Debe existir un bot├│n "Cancelar" que descarte los cambios y regrese a la lista de mascotas

5. **Transferencia de propiedad**
   - Si se necesita cambiar el propietario, el sistema debe mostrar un mensaje: "Para transferir la mascota a otro propietario, use la funci├│n de transferencia espec├¡fica"
   - Incluir un enlace o bot├│n que redirija a la funci├│n de transferencia de mascotas

6. **Manejo de errores**
   - Si hay errores de validaci├│n, mostrar mensajes espec├¡ficos para cada campo afectado
   - En caso de error del sistema, mostrar: "No se pudieron guardar los cambios. Intente nuevamente"

7. **Registro de auditor├¡a**
   - El sistema debe registrar cada modificaci├│n con:
     - **Timestamp**
     - **Usuario** que realiz├│ la modificaci├│n
     - **Mascota** modificada
     - **Campos cambiados** (antes y despu├®s)
     - **IP** desde donde se realiz├│ la modificaci├│n

8. **Visualizaci├│n de informaci├│n relacionada**
   - Mostrar alerta si la mascota tiene citas pendientes que podr├¡an verse afectadas por los cambios
   - Indicar el n├║mero de historiales cl├¡nicos asociados a la mascota

---

### Wireframe

## HU-008: Registro de Mascotas

### Descripci├│n

**Como:** Personal Administrativo o Veterinario  
**Quiero:** registrar nuevas mascotas en el sistema asoci├índolas a un propietario  
**Para:** mantener un historial completo de las mascotas y poder gestionar sus citas y tratamientos

---

### Criterios de aceptaci├│n

1. **Formulario de registro de mascotas**
   - El sistema debe presentar un formulario con los siguientes campos:
     - **Propietario:** Campo de b├║squeda y selecci├│n obligatoria (debe buscar y permitir seleccionar un propietario existente)
     - **Nombre:** Campo de texto obligatorio (2-50 caracteres)
     - **Especie:** Lista desplegable obligatoria con opciones predefinidas (por ejemplo: Perro, Gato, Ave, Roedor, Reptil, Otro)
     - **Raza:** Campo de texto obligatorio (con sugerencias basadas en la especie seleccionada)
     - **Edad:** Campo num├®rico obligatorio (ÔëÑ0, con unidad seleccionable: a├▒os o meses)
     - **Peso:** Campo num├®rico opcional (valor positivo, con unidad seleccionable: kg o lb)
     - **Sexo:** Lista desplegable opcional (Macho, Hembra)
     - **Observaciones:** Campo de texto opcional (m├íximo 300 caracteres)

2. **Validaciones en tiempo real**
   - El sistema debe validar la longitud del nombre (2-50 caracteres)
   - La edad debe ser un n├║mero mayor o igual a 0
   - El peso, si se ingresa, debe ser un n├║mero positivo
   - Las observaciones no deben exceder los 300 caracteres

3. **Asociaci├│n con propietario**
   - La mascota debe estar asociada a un ├║nico propietario, el cual debe ser seleccionado de la lista de propietarios existentes
   - El campo de propietario debe permitir b├║squeda por nombre, documento o correo

4. **Comportamiento del formulario**
   - El bot├│n "Registrar" debe estar deshabilitado hasta que los campos obligatorios sean v├ílidos
   - Debe existir un bot├│n "Cancelar" que limpie todos los campos del formulario

5. **Confirmaci├│n de registro**
   - Al hacer clic en "Registrar", el sistema debe guardar la mascota y mostrar mensaje: "Mascota registrada exitosamente"
   - En caso de error, mostrar mensaje espec├¡fico indicando la causa del problema

6. **Registro en logs**
   - El sistema debe registrar cada registro exitoso con:
     - **Timestamp**
     - **Usuario** que realiz├│ el registro
     - **Mascota** registrada
     - **Propietario** asociado
     - **IP** desde donde se realiz├│ el registro

---

### Wireframe

<img width="1021" height="1236" alt="Image" src="https://github.com/user-attachments/assets/6b17d6cc-12f4-4cc1-a7f7-cfd0d5a2b544" />

## HU-007: Consultar Propietarios

### Descripci├│n

**Como:** Personal Administrativo o Veterinario
**Quiero:** consultar y buscar propietarios con filtros
**Para:** encontrar r├ípidamente la informaci├│n necesaria para agendar citas o gestionar historiales

---

### Criterios de aceptaci├│n

1. **B├║squeda B├ísica**
   - Permitir b├║squeda por nombre, documento o tel├®fono.
   - Mostrar resultados en tiempo real mientras se escribe.

2. **Filtros Avanzados**
   - Filtrar por: Activo/Inactivo, N├║mero de mascotas, Fecha de registro.

3. **Resultados**
   - Mostrar lista con: Nombre, Documento, Tel├®fono, Correo, N├║mero de mascotas.
   - Permitir seleccionar un resultado para ver detalles completos.

### Wireframe

## HU-006: Modificaci├│n de Informaci├│n de Propietarios

### Descripci├│n

**Como:** Personal Administrativo  
**Quiero:** modificar la informaci├│n de propietarios existentes en el sistema  
**Para:** mantener actualizados los datos de contacto y informaci├│n personal de los due├▒os de mascotas cuando haya cambios

---

### Criterios de aceptaci├│n

1. **Acceso a la modificaci├│n** (corregir, es otra historia de usuario)
   - El sistema debe permitir buscar propietarios existentes por nombre, documento o correo electr├│nico
   - Al seleccionar un propietario, debe mostrarse un formulario con sus datos actuales precargados

2. **Campos editables y restricciones**
   - **Nombre:** Campo editable (3-100 caracteres, obligatorio)
   - **Tel├®fono:** Campo editable (7-15 d├¡gitos num├®ricos, obligatorio)
   - **Correo electr├│nico:** Campo editable (formato v├ílido, ├║nico en el sistema, obligatorio)
   - **Direcci├│n:** Campo editable (m├íximo 200 caracteres, opcional)
   - **Documento de identidad:** Campo de solo lectura, no editable

3. **Validaciones de modificaci├│n**
   - El sistema debe validar la unicidad del correo electr├│nico excluyendo el correo actual del propietario
   - Mostrar mensaje de error: "El correo electr├│nico ya se encuentra registrado por otro propietario" si hay duplicado
   - Validar en tiempo real los formatos de tel├®fono y correo electr├│nico

4. **Confirmaci├│n de cambios**
   - Al hacer clic en "Guardar Cambios", el sistema debe actualizar la informaci├│n y mostrar: "Informaci├│n del propietario actualizada exitosamente"
   - Debe existir un bot├│n "Cancelar" que descarte los cambios y regrese a la lista de propietarios

5. **Manejo de errores**
   - Si hay errores de validaci├│n, mostrar mensajes espec├¡ficos para cada campo afectado
   - En caso de error del sistema, mostrar: "No se pudieron guardar los cambios. Intente nuevamente"

6. **Registro de auditor├¡a**
   - El sistema debe registrar cada modificaci├│n con:
     - **Timestamp**
     - **Usuario administrativo** que realiz├│ la modificaci├│n
     - **Propietario** modificado
     - **Campos cambiados** (antes y despu├®s)
     - **IP** desde donde se realiz├│ la modificaci├│n

7. **Visualizaci├│n de historial**
   - El sistema debe mostrar la fecha de la ├║ltima modificaci├│n en el formulario
   - Opcional: permitir ver el historial completo de cambios del propietario

---

### Wireframe

<img width="1024" height="768" alt="Image" src="https://github.com/user-attachments/assets/578bbc2b-679a-42ac-afae-59d9878fd5a9" />

## HU-005: Registro de Propietarios

### Descripci├│n

**Como:** Personal Administrativo  
**Quiero:** registrar nuevos propietarios en el sistema con toda su informaci├│n requerida  
**Para:** mantener un registro completo y actualizado de los due├▒os de las mascotas y poder contactarlos cuando sea necesario

---

### Criterios de aceptaci├│n

1. **Formulario de registro**
   - El sistema debe presentar un formulario con los siguientes campos:
     - **Nombre:** Campo de texto obligatorio (3-100 caracteres)
     - **Documento:** Campo de texto obligatorio, ├║nico en el sistema (m├íximo 20 caracteres)
     - **Tel├®fono:** Campo de texto obligatorio (7-15 d├¡gitos num├®ricos)
     - **Correo electr├│nico:** Campo de texto obligatorio, ├║nico en el sistema, con formato v├ílido
     - **Direcci├│n:** Campo de texto opcional (m├íximo 200 caracteres)

2. **Validaciones en tiempo real**
   - El sistema debe validar el formato del correo electr├│nico (debe contener @ y dominio v├ílido)
   - Debe verificar la unicidad del documento y correo electr├│nico mientras se escribe
   - Mostrar mensajes de error espec├¡ficos para cada campo que no cumpla las validaciones

3. **Comportamiento del formulario**
   - El bot├│n "Registrar" debe estar deshabilitado hasta que todos los campos obligatorios sean v├ílidos
   - Debe existir un bot├│n "Cancelar" que limpie todos los campos del formulario

4. **Confirmaci├│n de registro**
   - Al hacer clic en "Registrar", el sistema debe guardar la informaci├│n y mostrar mensaje: "Propietario registrado exitosamente"
   - En caso de error, mostrar mensaje espec├¡fico indicando la causa del problema

5. **Manejo de duplicados**
   - Si el documento ya existe en el sistema, mostrar: "El n├║mero de documento ya se encuentra registrado"
   - Si el correo electr├│nico ya existe, mostrar: "El correo electr├│nico ya se encuentra registrado"

6. **Registro en logs**
   - El sistema debe registrar cada registro exitoso con:
     - **Timestamp**
     - **Usuario administrativo** que realiz├│ el registro
     - **Propietario** registrado
     - **IP** desde donde se realiz├│ el registro

---

### Wireframe

<img width="1024" height="768" alt="Image" src="https://github.com/user-attachments/assets/46695659-bdf2-4e06-ad9a-1007c11f84ff" />

## HU-004: Asignaci├│n de Roles y Permisos de los usuarios del sistema

### Descripci├│n

**Como:** Administrador  
**Quiero:** gestionar los roles y permisos de los usuarios del sistema  
**Para:** controlar el acceso a las funcionalidades seg├║n las responsabilidades de cada rol

---

### Criterios de aceptaci├│n

1. **Gesti├│n de roles del sistema**
   - El sistema debe contar con los roles predefinidos: **Administrador, Veterinario, Personal Administrativo y Propietario**.  
   - Cada rol debe tener un conjunto de permisos espec├¡ficos que no puedan ser modificados.  

2. **Asignaci├│n de roles a usuarios**
   - Al crear un nuevo usuario, el Administrador debe poder asignarle uno de los roles disponibles.  
   - El campo de rol es **obligatorio** y debe presentarse como una lista desplegable.  

3. **Permisos por rol**
   - **Administrador:** Acceso completo a todos los m├│dulos y configuraciones del sistema.  
   - **Veterinario:** Acceso a gesti├│n de citas, historiales cl├¡nicos y consultas de inventario.  
   - **Personal Administrativo:** Acceso a gesti├│n de citas, propietarios, mascotas, ventas y pagos.  
   - **Propietario:** Acceso limitado a consulta de sus mascotas, historiales y agendamiento de citas.  

4. **Restricci├│n de acceso**
   - El sistema debe **restringir autom├íticamente** el acceso a funcionalidades no permitidas para cada rol.  
   - Los botones y enlaces a funciones no permitidas deben estar **ocultos** para cada rol.  

5. **Modificaci├│n de roles**
   - Solo el **Administrador** puede modificar el rol de un usuario existente.  
   - No se permite modificar el rol del propio Administrador actual.  

6. **Visualizaci├│n de permisos**
   - En la pantalla de gesti├│n de usuarios, debe mostrarse una **leyenda clara** de los permisos de cada rol.  
   - Al asignar un rol, debe mostrarse un **resumen** de los permisos que incluye.  

7. **Registro en logs de auditor├¡a**
   - El sistema debe registrar todos los cambios en asignaci├│n de roles con:  
     - **Timestamp**  
     - **Usuario administrador** que realiz├│ el cambio  
     - **Usuario modificado**  
     - **Rol anterior** y **nuevo rol**  

---

### Wireframe

<img width="1024" height="768" alt="Image" src="https://github.com/user-attachments/assets/22cd1b1f-f134-43f1-b1e8-6ce6577b2965" />

## HU-003: Gesti├│n de Cierre Autom├ítica de Sesi├│n

### Descripci├│n

**Como:** Cualquier rol autenticado (Administrador, Veterinario, Personal Administrativo o Propietario)  
**Quiero:** que el sistema cierre autom├íticamente mi sesi├│n despu├®s de 30 minutos de inactividad  
**Para:** proteger mi informaci├│n y prevenir accesos no autorizados en caso de que olvide cerrar sesi├│n

---

### Criterios de aceptaci├│n

1. **Temporizador de inactividad**
   - El sistema debe iniciar un temporizador de **30 minutos** al cargar la sesi├│n del usuario.  
   - Cualquier interacci├│n del usuario (clic, tecleo, movimiento de mouse) debe **reiniciar** el temporizador.  

2. **Advertencia previa al cierre**
   - A los **25 minutos** de inactividad, el sistema debe mostrar un modal de advertencia con:  
     - Mensaje: *"Su sesi├│n expirar├í en 5 minutos por inactividad. ┬┐Desea permanecer conectado?"*  
     - Botones: **[Permanecer Conectado]** y **[Cerrar Sesi├│n]**.  

3. **Comportamiento de la advertencia**
   - Si el usuario selecciona **"Permanecer Conectado"**, el temporizador se reinicia y el modal se cierra.  
   - Si el usuario elige **"Cerrar Sesi├│n"**, la sesi├│n se cierra inmediatamente y se redirige al login.  

4. **Cierre autom├ítico de sesi├│n**
   - Si el usuario **no responde** despu├®s de los 30 minutos completos de inactividad:  
     - La sesi├│n se cierra **autom├íticamente**.  
     - Se redirige al usuario a la p├ígina de inicio de sesi├│n.  
     - Se muestra el mensaje: *"Sesi├│n cerrada por inactividad."*  

5. **Manejo de trabajo en progreso**
   - Si el usuario estaba editando un formulario o registro al momento del cierre, el sistema debe:  
     - **Intentar guardar** autom├íticamente los datos (si es posible).  
     - En caso contrario, mostrar un mensaje informando que los cambios no guardados se perdieron.  

6. **Configuraci├│n por administrador**
   - El **Administrador** debe poder modificar el tiempo de inactividad (valor por defecto: 30 minutos).  
   - El rango permitido ser├í entre **15 y 60 minutos**.  

7. **Registro en logs de auditor├¡a**
   - El sistema debe registrar cada cierre de sesi├│n autom├ítico con:  
     - **Timestamp**  
     - **Usuario**  
     - **Rol**  
     - **Direcci├│n IP**  
     - **Motivo**: "Inactividad"  

---

### Wireframe

<img width="1024" height="768" alt="Image" src="https://github.com/user-attachments/assets/e4391ce8-88c3-460b-80d8-bb28b9809f04" />

## HU-002: Recuperaci├│n de Contrase├▒a

### Descripci├│n

**Como:** Personal Administrativo, Veterinario, Administrador o Propietario  
**Quiero:** recuperar mi contrase├▒a olvidada mediante el env├¡o de un enlace temporal al correo registrado  
**Para:** poder restablecer mi acceso al sistema de forma segura sin necesidad de intervenci├│n del administrador  

---

### Criterios de aceptaci├│n

1. **Acceso al proceso de recuperaci├│n**
   - Desde la pantalla de inicio de sesi├│n, debe mostrarse un enlace **"┬┐Olvidaste tu contrase├▒a?"**.  
   - Al seleccionarlo, el sistema mostrar├í un formulario que solicite el **correo electr├│nico registrado**.  

2. **Validaciones del formulario**
   - El campo de correo es **obligatorio** y debe cumplir con el formato v├ílido de correo electr├│nico.  
   - Si el correo no est├í registrado en el sistema, se muestra el mensaje:  
     `"El correo ingresado no se encuentra registrado en el sistema."`  

3. **Env├¡o del enlace temporal**
   - Si el correo es v├ílido y pertenece a un usuario registrado, el sistema enviar├í un **enlace temporal de restablecimiento** al correo.  
   - El enlace tendr├í una **vigencia m├íxima de 15 minutos**.  
   - El mensaje mostrado ser├í:  
     `"Se ha enviado un enlace temporal a su correo para restablecer la contrase├▒a."`  

4. **Restablecimiento de la contrase├▒a**
   - Al acceder al enlace, el usuario deber├í ingresar y confirmar una nueva contrase├▒a.  
   - La nueva contrase├▒a debe tener al menos **8 caracteres**, incluir **una may├║scula, una min├║scula, un n├║mero y un car├ícter especial**.  
   - Si las contrase├▒as no coinciden o no cumplen con los criterios, se mostrar├í el mensaje correspondiente.  

5. **Confirmaci├│n del cambio**
   - Una vez restablecida la contrase├▒a correctamente, el sistema mostrar├í el mensaje:  
     `"Su contrase├▒a ha sido actualizada exitosamente."`  
   - El usuario ser├í redirigido autom├íticamente a la p├ígina de inicio de sesi├│n.  

6. **Registro en logs de auditor├¡a**
   - El sistema debe registrar los siguientes datos para cada solicitud y cambio de contrase├▒a:
     - **Timestamp**  
     - **Usuario (correo)**  
     - **Direcci├│n IP**  
     - **Resultado del proceso** (├®xito o fallo)  

---

### Wireframe

<img width="1024" height="768" alt="Image" src="https://github.com/user-attachments/assets/777d1390-c5fe-4a13-89cf-b22c8bd3fa6f" />

## HU-001: Iniciar Sesi├│n en el Sistema

### Descripci├│n

**Como:** Usuario del sistema (Administrador, Veterinario, Personal Administrativo o Propietario)  
**Quiero:** autenticarme con mis credenciales (correo/usuario y contrase├▒a)  
**Para:** acceder de forma segura a las funcionalidades del sistema seg├║n mi rol  

---

### Criterios de aceptaci├│n

1. **P├ígina de login**
   - Debe presentarse una p├ígina de inicio de sesi├│n con un formulario que contenga los siguientes campos:
     - **Correo/Usuario:** campo de texto obligatorio, m├¡nimo 4 caracteres, m├íximo 100 caracteres.  
     - **Contrase├▒a:** campo de contrase├▒a obligatorio, m├¡nimo 1 car├ícter, con opci├│n de mostrar/ocultar contrase├▒a.  
     - **Checkbox "Recordar mis datos"** (opcional).  

2. **Bot├│n "Iniciar Sesi├│n"**
   - Al presionar el bot├│n, el sistema debe validar y autenticar al usuario.  
   - Si la autenticaci├│n es exitosa, se redirige seg├║n el rol:
     - **Administrador:** Dashboard administrativo.  
     - **Veterinario:** Agenda de citas del d├¡a.  
     - **Personal Administrativo:** M├│dulo de citas.  
     - **Propietario:** Vista de sus mascotas.  
   - Si la autenticaci├│n falla por credenciales incorrectas, se muestra el mensaje:  
     `"Credenciales incorrectas. Verifique su usuario y contrase├▒a."`  

3. **Bloqueo de cuenta**
   - Despu├®s de **5 intentos fallidos consecutivos**, el sistema debe bloquear la cuenta por **15 minutos**.  
   - Debe mostrarse el mensaje:  
     `"Cuenta temporalmente bloqueada por seguridad. Intente nuevamente en 15 minutos."`  

4. **Recuperaci├│n de contrase├▒a**
   - Debe presentarse un enlace **"┬┐Olvidaste tu contrase├▒a?"** que redirija al proceso de recuperaci├│n.  

5. **Validaciones en tiempo real**
   - Todos los campos deben tener validaci├│n inmediata con los siguientes mensajes de error:
     - `"El campo usuario/correo es obligatorio."`  
     - `"La contrase├▒a es obligatoria."`  

6. **Registro en logs de auditor├¡a**
   - El sistema debe registrar la siguiente informaci├│n por cada intento de autenticaci├│n:
     - **Timestamp**  
     - **Usuario**
     - **IP**  
     - **Resultado** (├®xito o fallo)

### Wireframe
<img width="1024" height="768" alt="Image" src="https://github.com/user-attachments/assets/2ad6026c-5352-4ab8-9ad4-1773c5f27db3" />

## HU-012: Validaci├│n de Disponibilidad en Tiempo Real

### Descripci├│n

**Como:** Personal Administrativo o Veterinario  
**Quiero:** validar la disponibilidad en tiempo real al agendar citas  
**Para:** evitar conflictos de horario y garantizar que los veterinarios no tengan citas solapadas

---

### Criterios de aceptaci├│n

1. **Validaci├│n en tiempo real**
   - El sistema debe validar autom├íticamente la disponibilidad del veterinario mientras se selecciona fecha y hora
   - Mostrar indicador visual (Ô£ô disponible, Ô£ù no disponible) en tiempo real

2. **Reglas de validaci├│n**
   - No permitir citas fuera del horario laboral (8:00-18:00)
   - Validar que no existan citas existentes para el mismo veterinario en el mismo horario
   - Considerar el tiempo de duraci├│n del servicio seleccionado

3. **Mensajes de error**
   - Si no hay disponibilidad: "El veterinario no est├í disponible en este horario"
   - Si es fuera de horario: "Horario no laboral (8:00-18:00)"
   - Si conflicto con otra cita: "Conflicto con cita existente"

4. **Visualizaci├│n de disponibilidad**
   - Mostrar calendario con slots disponibles/no disponibles
   - Usar colores: verde (disponible), rojo (no disponible), gris (fuera de horario)

5. **Consideraci├│n de emergencias**
   - Permitir override de validaci├│n para citas marcadas como emergencia
   - Requerir autorizaci├│n de administrador para override

6. **Performance**
   - La validaci├│n debe ser instant├ínea (<500ms)
   - No debe afectar la experiencia de usuario

7. **Registro en logs**
   - Registrar intentos de agendamiento en horarios no disponibles
   - Registrar overrides de validaci├│n por emergencias

---

### Wireframe

