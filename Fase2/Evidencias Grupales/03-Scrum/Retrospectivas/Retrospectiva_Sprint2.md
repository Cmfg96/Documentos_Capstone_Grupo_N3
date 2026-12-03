# Retrospectiva — Sprint 2

| Campo | Valor |
|---|---|
| **Sprint** | 2 (05-oct → 18-oct-2026) |
| **Fecha** | 18-oct-2026 |
| **Facilitador (Scrum Master)** | Iván Rodríguez |
| **Participantes** | Iván Rodríguez · Carlos Fuentes · Felipe Moraga |
| **Formato** | Qué funcionó / Qué no funcionó / Qué cambiamos |

## 🎯 Cumplimiento del objetivo del sprint

> *Que un cliente pueda completar un pedido real y seguro (creado en el servidor, sin pago aún), con roles admin y chofer protegidos en la base de datos y el código integrado en `main`.*

| Parte del objetivo | Resultado | Evidencia |
|---|---|---|
| Pedido real y seguro creado en el servidor | ✅ Cumplido | `crear_pedido()` (SC-03) conectada al checkout (commit `c72ccac`); pedido #11 guardado en Supabase en estado `pendiente_pago` |
| Roles admin y chofer protegidos en la base | ✅ Cumplido | Migración `20261009_01_seguridad_roles` (SC-03); rol admin asignado a la cuenta del negocio; prueba RLS: el admin ve todos los pedidos y un cliente no ve pedidos ajenos |
| Código integrado en `main` | ❌ No cumplido | PR #19 y PR #24 abiertos, a la espera de aprobación |

**Resultado:** objetivo cumplido parcialmente (2 de 3). Lo funcional y lo crítico de seguridad se terminaron; queda pendiente la integración a `main`.

## ✅ Qué funcionó (mantener)

- **Seguridad antes que pagos.** La función `crear_pedido()` y los roles configurables (SC-03) se terminaron en la primera semana. El checkout se conectó a un pedido real sin que el navegador decida precios, despacho ni total.
- **El puente de datos único (`data.js`) volvió a dar resultado.** Pasar del modo demostración a pedidos reales solo exigió cambiar `data.js`; las pantallas del checkout y de "Mi cuenta" no se modificaron.
- **Las pruebas automatizadas encontraron un defecto real.** La prueba de entregas detectó que el checkout ofrecía feriados (por ejemplo, el lunes 12-oct). Se registró la mejora **M-01**, se corrigió (commit `388362f`) y se agregó la prueba **CP-U10c**: 32 de 32 pruebas aprobadas.
- **Configuración sin costo.** La compra como invitado (sesión anónima de Supabase) y el ingreso con Google se activaron en planes gratuitos, de acuerdo con la SC-04.
- **Docker y pruebas adelantados del Sprint 4 (HU-14).** El sitio se levanta con `docker compose up` y las pruebas corren con `npm test`.
- **Entrega a tiempo del Informe de Avance (12-oct),** con el Informe de Evidencias y la documentación de la Fase 2 en el repositorio.
- **Kanban y milestones ordenados:** cada tarjeta con responsable, estado y sprint, coherente con lo que se ve en Git.

## ⚠️ Qué no funcionó

| Situación | Efecto |
|---|---|
| El PR #19 no se integró a `main` al inicio del sprint, como se acordó en la retrospectiva del Sprint 1, y el PR #24 tampoco | `main` sigue mostrando el proyecto Flutter justo antes de la Auditoría GitHub #2 (19–24 oct) |
| Los commits del código y de la documentación siguen concentrados en una sola cuenta | La evidencia de aporte individual en Git (indicador de equidad, 15 %) sigue desigual |
| HU-05 quedó parcial: la dirección se guarda al comprar, pero el checkout todavía no la ofrece en la siguiente compra | El cliente frecuente vuelve a escribir su dirección |
| HU-04 (guardar el carrito del cliente con sesión en la base) no se alcanzó | El carrito solo vive en el navegador |
| El pago sigue simulado y la confirmación dice "Total pagado" aunque el pedido queda `pendiente_pago` | El mensaje al cliente no refleja todavía el estado real del pedido |
| Los feriados se validan solo en el navegador | `crear_pedido()` aún acepta un feriado si se llama directo a la API |
| El SQL Editor de Supabase falló por autenticación (15-oct) | Las revisiones de la base se hicieron con los scripts de migración y el Table Editor |
| Las credenciales de prueba de Mercado Pago y OpenFactura (riesgo R5) no se obtuvieron en este sprint | El Sprint 3 parte con esa tarea antes de poder programar los pagos |

## 🚀 Qué cambiamos (acciones de mejora)

| Acción | Responsable | Plazo |
|---|---|---|
| Aprobar el PR #19 (Carlos) y el PR #24 (Felipe) con un comentario de revisión; integrar ambos a `main` | Carlos Fuentes · Felipe Moraga · Iván Rodríguez (merge) | Antes del 19-oct |
| Volver a subir la documentación de cada integrante con su propia cuenta | Carlos Fuentes · Felipe Moraga | Antes del 24-oct |
| Obtener las credenciales de prueba de Mercado Pago y crear los usuarios de prueba | Iván Rodríguez | Inicio del Sprint 3 |
| Solicitar el ambiente de certificación de OpenFactura | Felipe Moraga · Iván Rodríguez | Sprint 3 |
| Ofrecer en el checkout la dirección ya guardada del cliente (cierre de HU-05) | Felipe Moraga · Carlos Fuentes | Sprint 3 |
| Validar los feriados también en `crear_pedido()` con una migración que lea `parametros.feriados` | Carlos Fuentes | Sprint 3 |
| Mostrar el estado real del pago en la confirmación al conectar Mercado Pago (HU-08 y HU-09) | Carlos Fuentes · Iván Rodríguez | Sprint 3 |
| Toda acción de mejora queda como tarjeta en el Kanban, con responsable y fecha | Scrum Master de cada sprint | Continuo |

## 🔁 Seguimiento de las acciones del Sprint 1

| Acción acordada en el Sprint 1 | Estado al cierre del Sprint 2 |
|---|---|
| Integrar el PR #19 a `main` al inicio del sprint | ❌ Pendiente (se repite como acción, con plazo antes de la auditoría) |
| Crear el pedido solo en el servidor antes de conectar Mercado Pago | ✅ SC-03 y checkout conectado a `crear_pedido()` |
| Definir roles admin y chofer en la base | ✅ SC-03; rol admin asignado a la cuenta del negocio |
| Cada integrante sube su trabajo con su propia cuenta y revisa los PR de otro | 🟨 En curso |
| Una issue por historia en GitHub Projects, actualizada en cada avance | 🟨 En curso (faltan las issues HU-16 a HU-31) |

## 📊 Métricas del sprint

| Indicador | Valor |
|---|---|
| Tareas planificadas | 17 (más la mejora M-01, agregada durante el sprint) |
| Terminadas | 10 + M-01 |
| En curso (pasan al Sprint 3) | 6 |
| No iniciadas | 1 (HU-04, carrito en la base) |
| Pruebas unitarias | 32 de 32 aprobadas (31 al inicio del sprint + CP-U10c) |
| Defectos encontrados por las pruebas | 1 (M-01, corregido) |

## Lecciones aprendidas (registro PMBOK)

1. Probar las reglas de negocio con fechas reales detecta defectos que una revisión visual no ve (los feriados).
2. Calcular precios y totales solo en el servidor permite conectar el checkout sin exponer los ingresos del negocio.
3. Una acción de mejora sin responsable ni fecha concreta no se cumple: la integración a `main` se arrastró dos sprints.
4. Los secretos de servicios externos (Google, Mercado Pago, OpenFactura) se guardan fuera del repositorio y se cambian de inmediato si quedan expuestos.
