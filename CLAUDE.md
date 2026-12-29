# VD Group · Sitio de administración

Leé este archivo completo antes de tocar código. Es la memoria común de todos los chats que trabajan en este repositorio.
Es un repositorio público: acá no van claves, datos de empleados, montos ni información financiera.

## 1. Qué es cada archivo

| Archivo | Qué contiene |
|---|---|
| `home.html` | Panel de accesos e inicio de sesión |
| `la-fortaleza.html` | Todos los módulos de La Fortaleza (pádel) |
| `che-mono.html` | Todos los módulos de Che Mono (restaurante) |
| `reset-password.html` | Restablecer contraseña |
| `index.html` | Entrada al sitio |

- Sitio publicado: https://panchovidal.github.io/vd-group-sitio/home.html (sale de la rama `main`).
- Cada página es un único HTML con estilos y JavaScript adentro. Los datos están en Supabase.
- Prefijo de tablas: `lf_` = La Fortaleza, `cm_` = Che Mono.
- Ventas: La Fortaleza usa ATC; Che Mono usa Maxirest.

## 2. Cómo trabajar sin pisar cambios

1. Partí siempre de la última versión de `main`. Nunca de un HTML adjunto, descargado o de otro chat.
2. Trabajá en una rama propia, una por tarea (ej. `stock-conteos`).
3. Editá solo las partes necesarias. Nunca regeneres ni reemplaces un HTML completo.
4. Antes de entregar, traé `main` de nuevo e integrá lo que haya cambiado. Si hay un conflicto, mostráselo a Pancho; no elijas vos.
5. Revisá el diff. Si se borran líneas ajenas a la tarea, frená y avisá.
6. Abrí un pull request con un resumen en castellano simple. No lo fusiones sin el OK de Pancho.
7. En el mismo pull request, actualizá la sección 6 de este archivo.
8. Si la tarea requiere cambiar tablas de Supabase, avisá antes: la base es una sola y no tiene ramas.

## 3. Dónde está cada módulo

Buscá el texto exacto dentro del HTML (los números de línea cambian todo el tiempo).

| Módulo | Buscar en `la-fortaleza.html` | Buscar en `che-mono.html` |
|---|---|---|
| Compras (configuración) | `CONFIGURACIÓN · COMPRAS` | `CONFIGURACIÓN · COMPRAS` |
| Pagos | `ÓRDENES DE PAGO`, `NUEVA ORDEN DE PAGO`, `PAGOS · extras` | `PAGOS (Che Mono)`, `NUEVA ORDEN DE PAGO`, `PAGOS · extras` |
| Cuentas corrientes | `CUENTAS CORRIENTES` | `CUENTAS CORRIENTES` |
| Ventas y resultados | `VENTAS — Resumen`, `ANÁLISIS DE RESULTADOS`, `ESTADO DE RESULTADOS` | `ANÁLISIS DE RESULTADOS` |
| Caja Mayor | `MÓDULO: CAJA MAYOR` | `MÓDULO: CAJA MAYOR` |
| Sueldos | `SUELDOS:`, `SUELDOS ·`, `PRESENTISMO SEMANAL`, `OBSERVACIONES DEL PERSONAL` | igual |
| Costeo | `COSTEO (La Fortaleza)`, `COSTEO DE PRODUCTOS`, `RECETAS`, `PRECIOS DE VENTA` | `COSTEO (Che Mono)` |
| Stock | `STOCK — adaptador`, `STOCK v2`, `STOCK ›` | igual |
| Tipo de gasto | `TIPO DE GASTO` | `TIPO DE GASTO` |
| Carta | `MÓDULO CARTA` | no tiene |
| Mercado Pago | `MERCADO PAGO · La Fortaleza` | no tiene |
| Facturación | `FACTURACIÓN · LO PERCIBIDO` | no tiene |
| Cuenta Oficina | `CUENTA OFICINA` | `CUENTA OFICINA` (sin Posnet ni extracto del Galicia) |

**Código compartido.** Los bloques marcados "mismo código en ambos sitios" (Stock v2, Presentismo, Observaciones, Historial de sueldos, Tipo de gasto, Contacto de proveedores, entre otros) están copiados en los dos HTML. Si cambiás uno, cambiá el otro igual, salvo que Pancho pida lo contrario.

## 4. Reglas de datos

- Devengamiento: todo se imputa al período al que pertenece, nunca a la fecha de carga o de cierre.
- Ante un posible error de coherencia (ej. renombrar un rubro con órdenes ya cargadas), avisar ANTES de avanzar.
- Ante una duda contable o de interpretación, preguntar. No asumir.
- La categoría y el rubro los define el insumo; los rubros del proveedor surgen de sus insumos.
- Al crear un insumo no se pide proveedor: se registra al cargar la factura.
- Unidades permitidas: `kg`, `lts`, `un`, `pq`.
- Insumos en MAYÚSCULAS y sin tildes; semi-elaborados en minúsculas.
- Un conteo de stock representa el inicio del día.
- El punto y la coma funcionan como separador decimal.

## 5. Reglas de pantalla

- Globos de filtro con selección múltiple, arrastrables; su orden define el orden de las tablas.
- Tablas con posición editable, manija para arrastrar y encabezados siempre fijos.
- Vista en cuadrícula o lista. Los nombres se leen completos, nunca cortados.
- El título de una columna abre un filtro; no ordena.
- Excel descargado: una sola pestaña, tabla continua, una fila por registro y todas las celdas completas.

## 6. Estado actual

Se actualiza en cada pull request. Dejar solo los últimos 15 cambios.

### En curso
| Módulo | Sitio | Qué se está haciendo | Rama |
|---|---|---|---|
| Nada por ahora | | | |

### Últimos cambios
| Fecha | Módulo | Sitio | Qué cambió |
|---|---|---|---|
| 29/12/2026 | Comparativa de proveedores | LF y `home.html` | Se quitó el módulo (era una pantalla sin desarrollar) del menú y de los permisos. Che Mono lo conserva |
| 29/12/2026 | Estado de resultados | LF | En "Información complementaria", "Otros gastos" muestra cada carga con fecha, detalle, observación, insumos, quién la cargó y monto |
| 29/12/2026 | Consumo Personal y Estado de resultados | LF | Cada "Otro consumo" lleva tipo (dueños, invitación, empleado, otro). "Información complementaria" abre lo consumido en productos de venta, personal y otros gastos. Menú del día, personal y otros cuentan enteros en su fecha de carga, sin prorratear ni esperar el cómputo confirmado |
| 28/12/2026 | Caja Mayor | CM | Cierre a prueba de cortes y con fecha elegible, igual que LF; solo ofrece órdenes de "Efectivo - Caja Mayor" |
| 28/12/2026 | Historial (Actividad) | CM | Al eliminar una orden queda qué se eliminó; el filtro por usuario busca en todo el historial |
| 28/12/2026 | Cuenta Oficina | CM y `home.html` | Módulo nuevo en Caja Mayor, aviso "A cobrar" en Pagos y "Por cuenta de terceros" fuera de los gastos |
| 28/12/2026 | Compras (configuración) | CM | Categorías, rubros, proveedores e insumos en orden de creación, igual que LF |
| 28/12/2026 | Guía del repositorio | Ambos | Se sumó este archivo (`CLAUDE.md`) |
| 28/12/2026 | Inicio de sesión | LF y `home.html` | Se quitaron el usuario y la clave de ejemplo |
| 21/12/2026 | Métricas operativas | LF | Botón "Actualizar" y reintento automático si falla la lectura de ATC |
| 18/12/2026 | Cuenta Oficina | LF | Formato de montos y transferencias con Banco Galicia |
| 16/12/2026 | Cuenta Oficina | LF | Módulo nuevo |
| 11/12/2026 | Estado de resultados | LF | Lo percibido |
| 09/12/2026 | Facturación | LF | Lo percibido |
| 01–02/12/2026 | Mercado Pago | LF | Módulo nuevo |

### Pendientes
- **La Fortaleza:** pasar a la carga automática de datos de ATC, después de comprobar que coincida con los Excel de fin de mes.
- **Che Mono:** conectar Maxirest para que las ventas se carguen solas.
