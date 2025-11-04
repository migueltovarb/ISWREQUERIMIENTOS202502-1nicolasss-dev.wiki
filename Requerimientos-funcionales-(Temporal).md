# Requerimientos

## Autenticación y Seguridad
- **RF-001**: Autenticación de usuarios con credenciales (correo/usuario y contraseña)
- **RF-002**: Política de contraseñas seguras (mínimo 8 caracteres, mayúscula, minúscula, número y carácter especial)
- **RF-003**: Recuperación de contraseña mediante enlace temporal al correo
- **RF-004**: Cierre automático de sesión después de 30 minutos de inactividad
- **RF-005**: Gestión de roles de usuario (Administrador, Veterinario, Personal Administrativo, Propietario)

## Gestión de Propietarios
- **RF-006**: Registrar propietarios con información completa (nombre, documento único, teléfono, correo único, dirección opcional)
- **RF-007**: Modificar información del propietario (excepto documento de identidad)
- **RF-008**: Validar unicidad de documento y correo electrónico

## Gestión de Mascotas
- **RF-009**: Registrar mascotas con información básica y asociación a propietario único
- **RF-010**: Modificar información de mascotas
- **RF-011**: Transferir titularidad de mascota entre propietarios manteniendo historial

## Gestión de Citas
- **RF-012**: Agendar citas seleccionando propietario, mascota, servicio, veterinario, fecha y hora
- **RF-013**: Visualizar calendario por veterinario con disponibilidad en tiempo real
- **RF-014**: Validar automáticamente disponibilidad del veterinario y evitar doble reserva
- **RF-015**: Agendar citas el mismo día con mínimo 2 horas de anticipación
- **RF-016**: Reprogramar citas con mínimo 12 horas de anticipación
- **RF-017**: Cancelar citas con mínimo 6 horas de anticipación
- **RF-018**: Registrar emergencias sin validación de horario ni disponibilidad
- **RF-019**: Priorización automática de servicios (Emergencias > Cirugías > Servicios médicos > Peluquería > Venta de productos)
- **RF-020**: Gestionar lista de espera con notificación por prioridad
- **RF-021**: Marcar inasistencia con motivo y registro temporal

## Notificaciones
- **RF-022**: Enviar notificaciones automáticas (confirmación, recordatorio, cancelación, resultados)
- **RF-023**: Configurar canal de notificación preferido por propietario (WhatsApp, SMS, Email)
- **RF-024**: Registrar log de notificaciones enviadas

## Historial Clínico
- **RF-025**: Registrar historiales clínicos completos (diagnóstico, tratamiento, vacunas, procedimientos, evolución)
- **RF-026**: Adjuntar archivos al historial clínico (PDF, JPG, PNG hasta 10MB)
- **RF-027**: Consultar historial clínico completo de mascotas por propietario
- **RF-028**: Mantener auditoría inmutable de cambios en historial clínico

## Pagos y Facturación
- **RF-029**: Registrar pagos con información completa (monto, tipo, fecha, referencia)
- **RF-030**: Tokenización de datos de tarjeta (solo últimos 4 dígitos)
- **RF-031**: Generar factura PDF con desglose completo
- **RF-032**: Mantener historial de pagos consultable

## Gestión de Productos
- **RF-033**: Gestionar catálogo de productos con información completa y SKU único
- **RF-034**: Categorizar productos (Medicamentos, Alimentos, Accesorios, Higiene, Juguetes, Otros)

## Gestión de Inventario
- **RF-035**: Registrar entradas de inventario con información de proveedor y vencimiento
- **RF-036**: Control automático de salidas por ventas
- **RF-037**: Mantener stock actual con indicadores (disponible, mínimo, reservado)
- **RF-038**: Alertar cuando stock esté por debajo del mínimo
- **RF-039**: Alertar productos próximos a vencer (30 días antes)
- **RF-040**: Permitir ajustes de inventario con justificación y auditoría

## Proceso de Venta
- **RF-041**: Registrar ventas seleccionando cliente, productos y método de pago
- **RF-042**: Validar stock disponible antes de confirmar venta
- **RF-043**: Calcular automáticamente subtotal, descuentos, impuestos y total
- **RF-044**: Aplicar descuentos con justificación
- **RF-045**: Asociar ventas a citas específicas o venta directa
- **RF-046**: Generar ticket/factura de venta en PDF

## Gestión de Proveedores
- **RF-047**: Gestionar proveedores con información completa y NIT/RFC único
- **RF-048**: Asociar productos con proveedores para trazabilidad

## Reportes
- **RF-049**: Generar reportes de citas, servicios, pacientes y veterinarios con filtros
- **RF-050**: Generar reportes de inventario (stock, vencimientos, movimientos)
- **RF-051**: Generar reportes de ventas por producto, categoría y período
- **RF-052**: Generar reportes financieros (utilidad, costos vs ingresos)
- **RF-053**: Exportar reportes en formato PDF y Excel

## Gestión de Servicios
- **RF-054**: Gestionar servicios veterinarios (Consulta, Vacunación, Desparasitación, Cirugía, Control peso, Peluquería, Venta)
- **RF-055**: Definir duración específica por servicio en minutos
- **RF-056**: Activar/desactivar servicios sin eliminarlos

## Respaldo y Administración
- **RF-057**: Ejecutar respaldo automático diario de base de datos
- **RF-058**: Permitir recuperación manual de respaldos
- **RF-059**: Gestionar usuarios (crear, modificar, desactivar)

---

## Resumen Final
- **Total Requerimientos Funcionales**: 59
- **Categorías**: 14
- **Estado**: Corregido y Unificado