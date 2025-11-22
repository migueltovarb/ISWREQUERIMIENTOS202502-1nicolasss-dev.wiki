# Requerimientos Funcionales Corregidos

## Enunciado del profesor


hola
## Autenticación y Seguridad

**RF-001:** El sistema debe permitir a los usuarios autenticarse con credenciales (correo/usuario y contraseña)

**RF-002:** El sistema debe permitir recuperar contraseñas olvidadas mediante envío de enlace temporal al correo registrado

**RF-003:** El sistema debe gestionar sesiones de usuario con cierre automático después de 30 minutos de inactividad

**RF-004:** El sistema debe gestionar roles y permisos de usuario (Administrador, Veterinario, Personal Administrativo, Propietario)

## Gestión de Propietarios

**RF-005:** El sistema debe permitir registrar propietarios (nombre: 3-100 caracteres, documento único: máx 20 caracteres, teléfono: 7-15 dígitos, correo único con formato válido, dirección opcional: máx 200 caracteres)

**RF-006:** El sistema debe permitir modificar información de propietarios (excepto documento de identidad, validando unicidad de correo)

**RF-007:** El sistema debe permitir consultar información de propietarios con filtros y búsquedas

## Gestión de Mascotas

**RF-008:** El sistema debe permitir registrar mascotas (nombre: 2-50 caracteres, especie, raza, edad numérica ≥0, peso numérico positivo opcional, sexo opcional, observaciones opcionales: máx 300 caracteres) asociadas a un único propietario

**RF-009:** El sistema debe permitir modificar información de mascotas (excepto propietario original)

**RF-010:** El sistema debe permitir transferir mascotas entre propietarios manteniendo historial de transferencias

## Gestión de Citas

**RF-011:** El sistema debe permitir agendar citas (seleccionando propietario, mascota, servicio, veterinario, fecha y hora) validando disponibilidad en tiempo real

**RF-012:** El sistema debe permitir visualizar agenda y disponibilidad por veterinario en calendario visual

**RF-013:** El sistema debe permitir reprogramar citas con mínimo 12 horas de anticipación

**RF-014:** El sistema debe permitir cancelar citas con mínimo 6 horas de anticipación

**RF-015:** El sistema debe permitir registrar emergencias sin validación de horario ni disponibilidad

**RF-016:** El sistema debe gestionar lista de espera notificando según prioridad (Emergencias > Cirugías > Servicios médicos > Peluquería > Venta de productos)

**RF-017:** El sistema debe permitir registrar inasistencias con motivo y timestamp

## Notificaciones

**RF-018:** El sistema debe enviar notificaciones automáticas (confirmación al agendar, recordatorio 1-2 días antes, cancelación/reprogramación, resultados disponibles)

**RF-019:** El sistema debe permitir configurar preferencias de notificación (canal preferido: WhatsApp, SMS o Email)

## Historial Clínico

**RF-020:** El sistema debe permitir registrar historiales clínicos (fecha, diagnóstico, tratamiento, vacunas, procedimientos, evolución, veterinario responsable)

**RF-021:** El sistema debe permitir consultar historiales clínicos completos de mascotas por propietario

**RF-022:** El sistema debe permitir adjuntar archivos al historial clínico (PDF, JPG, PNG máx 10MB) manteniendo auditoría inmutable de cambios

## Pagos y Facturación

**RF-023:** El sistema debe permitir registrar pagos (monto, tipo: Efectivo/Tarjeta/Transferencia, fecha, referencia/comprobante) con tokenización para tarjetas (solo últimos 4 dígitos)

**RF-024:** El sistema debe generar facturas PDF (fecha, propietario, mascota, servicios, productos, subtotal, impuestos, total)

**RF-025:** El sistema debe mantener historial de pagos consultable por propietario y personal administrativo

## Gestión de Productos

**RF-026:** El sistema debe gestionar catálogo de productos (nombre, código SKU único, categoría, descripción, marca, presentación, precio compra, precio venta)

**RF-027:** El sistema debe categorizar productos (Medicamentos, Alimentos, Accesorios, Higiene, Juguetes, Otros)

## Gestión de Inventario

**RF-028:** El sistema debe gestionar entradas de inventario (producto, cantidad, precio compra, proveedor, lote, fecha vencimiento)

**RF-029:** El sistema debe controlar niveles de stock (disponible, mínimo, reservado) con alertas cuando stock < mínimo configurado

**RF-030:** El sistema debe gestionar salidas de inventario automáticamente al realizar ventas

**RF-031:** El sistema debe alertar sobre inventario (productos próximos a vencer 30 días antes, ajustes con justificación y auditoría)

## Proceso de Venta

**RF-032:** El sistema debe permitir registrar ventas (cliente opcional, productos + cantidad, método de pago) validando stock disponible

**RF-033:** El sistema debe procesar transacciones de venta (cálculo automático de subtotal, descuentos, impuestos, total) con aplicación de descuentos justificados

**RF-034:** El sistema debe generar comprobantes de venta en PDF asociados a citas específicas o venta directa

## Gestión de Proveedores

**RF-035:** El sistema debe gestionar información de proveedores (nombre, NIT/RFC único, teléfono, correo, dirección, contacto)

**RF-036:** El sistema debe asociar productos con proveedores para trazabilidad

## Reportes

**RF-037:** El sistema debe generar reportes de citas y servicios (filtros por fecha, estado, servicio, veterinario, mascota, pago)

**RF-038:** El sistema debe generar reportes de inventario (stock actual, productos por vencer, bajo mínimo, movimientos)

**RF-039:** El sistema debe generar reportes de ventas (por producto, categoría, período, más vendidos)

**RF-040:** El sistema debe generar reportes financieros (utilidad por producto/período, costos vs ingresos)

**RF-041:** El sistema debe exportar reportes en formato PDF y Excel

## Gestión de Servicios

**RF-042:** El sistema debe gestionar servicios veterinarios (Consulta, Vacunación, Desparasitación, Cirugía, Control peso, Peluquería, Venta productos)

**RF-043:** El sistema debe configurar servicios (duración específica en minutos, activar/desactivar sin eliminarlos)

## Respaldo y Administración

**RF-044:** El sistema debe realizar respaldos automáticos diarios de base de datos completa

**RF-045:** El sistema debe permitir recuperar respaldos manualmente por administrador

**RF-046:** El sistema debe permitir administrar usuarios (crear, modificar, desactivar)