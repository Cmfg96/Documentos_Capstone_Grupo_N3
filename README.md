# Befine Store — Documentación del Proyecto

**Grupo N3 · Plaxi Solutions · Capstone PTY4614 · Sección 006V · Duoc UC Plaza Norte · 2026-2**

Repositorio de documentación y evidencias del proyecto, ordenado según la pauta de entregables de la asignatura (Fase 1, Fase 2 y Fase 3).
El código fuente está en **[IvnRP/befine-store](https://github.com/IvnRP/befine-store)** y la tienda funciona en producción en **[aguabefine.cl](https://aguabefine.cl)** desde el 17-nov-2026.

---

## ¿Qué es Befine Store?

Befine Store es una plataforma de comercio electrónico web propia (mobile-first) que reemplaza la tienda Shopify de **Agua Purificada Befine**, una microempresa que reparte agua purificada a domicilio en Quilicura y el sector norte de Santiago (≈ 450 clientes activos y ≈ 1.000 entregas al mes).

**Para quién:** el cliente final que compra agua desde el celular, y el dueño y el chofer de Befine, que operan el negocio desde un panel con roles.

**Problema que resuelve:** Shopify costaba ≈ $35.000 al mes y no se adaptaba a la operación; muchos pedidos llegaban por WhatsApp sin registro; no existía fidelización para clientes que compran cada semana; y el reparto se coordinaba de palabra, por lo que el dueño no podía delegar. Befine Store reúne en un solo sistema la tienda, el pago en línea con Mercado Pago, el correo de confirmación, el Club Befine (puntos, premios y referidos), el panel del dueño y la vista del chofer con aviso por WhatsApp, con una página sin costo fijo de plataforma.

---

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | HTML5, CSS3 y JavaScript vanilla, sin framework ni compilación (SC-02) |
| Backend / BaaS | Supabase: PostgreSQL con RLS, Auth (correo, Google e invitado), Storage y Edge Functions en Deno (plan gratuito, SC-04) |
| Pagos | Mercado Pago Checkout Pro + webhook |
| Correo | Resend (pedidos@ y cuentas@aguabefine.cl) |
| Otros servicios | Google (OAuth, reseñas, Search Console) y WhatsApp (wa.me) para avisos de reparto |
| Publicación | Cloudflare Pages (producción) · Docker + nginx (despliegue reproducible) |
| Calidad | node:test (Node.js ≥ 20) y GitHub Actions (CI obligatorio en cada Pull Request) |
| Gestión | GitHub Projects (Kanban), issues y Pull Requests con revisión |

La boleta electrónica automática (OpenFactura) quedó **fuera de alcance** por la situación financiera del cliente (SC-06): la boleta se emite de forma manual.

---

## Cómo ejecutar en local

Requisitos: Git, Docker Desktop (recomendado) y Node.js 20+ (para las pruebas).

**Con Docker (igual a producción):**

```bash
git clone https://github.com/IvnRP/befine-store.git
cd befine-store
cp .env.example .env      # opcional: cambiar el puerto con WEB_PORT
docker compose up -d --build
# Abrir http://localhost:8080 · detener: docker compose down
```

**Sin Docker:** `npm start` (http://localhost:8080). **Pruebas:** `npm test`.

La instalación, el despliegue en Cloudflare Pages, las migraciones y los secretos están en el [Manual Técnico](Capstone/Fase2/Evidencias%20Proyecto/Evidencias%20de%20documentacion/07-Operacion/Manual_Tecnico.docx) y en el README del repositorio de código.

---

## Integrantes y roles

| Integrante | Rol PMBOK | Rol Scrum | Aporte principal |
|---|---|---|---|
| **Iván Rodríguez Pinares** | Patrocinador (dueño de Befine) | Product Owner · Scrum Master Sprint 2 | Acta de Constitución; tienda, pagos con Mercado Pago, Club Befine, reparto, correo y Go-Live |
| **Carlos Fuentes González** | Coordinador de la planificación | Scrum Master Sprint 3 | Plan de Dirección y planes de alcance, cronograma, costos y configuración; arquitectura, modelo de datos, RLS, migraciones y panel de administración |
| **Felipe Moraga López** | Interfaz, requisitos y calidad | Scrum Master Sprints 1 y 4 | Prototipo mobile-first en Figma; planes de requisitos, calidad y comunicaciones; historias de usuario y revisión de PR |

---

## Metodología

Metodología **híbrida PMBOK + Scrum**:

- **PMBOK** para dirigir el proyecto: Acta de Constitución, registro de interesados, 12 planes de gestión, líneas base de alcance, tiempo y costo, y control integrado de cambios (6 solicitudes de cambio, SC-01 a SC-06, y 5 cambios menores, CM-01 a CM-05).
- **Scrum** para construir el producto: 4 sprints de 2 semanas (21-sep a 14-nov-2026) con Product Backlog, Sprint Backlog, Definition of Done, revisión y retrospectiva; liderazgo de sprint rotativo.

**¿Por qué híbrida?** Un cliente real con fecha fija de puesta en marcha exige líneas base y control (PMBOK), pero los requisitos se precisaron con el uso real del negocio, lo que pide entregas cortas (Scrum). Así se absorbieron seis cambios y el Go-Live se adelantó 4 días respecto del hito del 21-nov.

Detalle: [Metodología híbrida](Capstone/Fase2/Evidencias%20Proyecto/Evidencias%20de%20documentacion/02-Metodologia/Metodologia_Hibrida_PMBOK_Scrum.docx)

---

## Arquitectura

Regla central: **el navegador solo muestra; el servidor decide.**

```
Cliente, dueño y chofer (celular o computador)
  └── Sitio estático HTML/CSS/JS en Cloudflare Pages (aguabefine.cl, CDN, rollback)
        └── data.js / admin-data.js: único acceso a Supabase

Supabase
  ├── Auth: correo, Google e invitado
  ├── PostgreSQL: 28 tablas, todas con RLS (54 políticas); 13 permisos en 3 roles
  ├── Funciones SQL: crear_pedido() recalcula precios, despacho y descuentos; confirmar_pago() idempotente
  ├── Edge Functions: crear-pago · mp-webhook · enviar-correo · resenas-google
  └── Storage: fotos de productos

Servicios externos: Mercado Pago · Resend · Google · WhatsApp (wa.me)
Publicación: GitHub → CI (pruebas + imagen Docker) → Cloudflare Pages
```

Las claves secretas viven solo en las Edge Functions (Supabase → Secrets); la clave pública del frontend está protegida por RLS.

Detalle: [Arquitectura](Capstone/Fase2/Evidencias%20Proyecto/Evidencias%20de%20documentacion/05-Diseno/Arquitectura.docx) · [Diagramas UML](Capstone/Fase2/Evidencias%20Proyecto/Evidencias%20de%20documentacion/05-Diseno/Diagramas_UML.docx) · [Modelo de datos](Capstone/Fase2/Evidencias%20Proyecto/Evidencias%20de%20documentacion/05-Diseno/Modelo_Datos_Befine_Store.docx)

---

## Innovación

1. **Experiencia adaptativa por hora del día:** la portada cambia su imagen, paleta y saludo según la franja horaria y muestra los productos más pedidos en esa franja.
2. **Seguridad por diseño:** todo el dinero se calcula en el servidor (SC-03), RLS en todas las tablas y roles con permisos configurables por el dueño.
3. **Operación completa de una distribuidora en un solo sistema:** Club Befine (puntos, premios y "Trae un amigo"), panel del dueño y vista del chofer con aviso por WhatsApp.
4. **Página sin costo fijo de plataforma:** reemplaza la suscripción de Shopify usando planes gratuitos; el negocio solo paga la mantención y la comisión de Mercado Pago.

Detalle: [Innovación y valor](Capstone/Fase2/Evidencias%20Proyecto/Evidencias%20de%20documentacion/07-Operacion/Innovacion_y_Valor.docx)

---

## Resultados (al cierre del Informe Final)

Go-Live el 17-nov-2026 con una compra real · 138 pruebas automatizadas en verde · 15 migraciones con prueba en seco y reversa · 21 de 31 historias terminadas (todas las de prioridad 1) · 6 de 7 objetivos específicos cumplidos (el 7.º parcial por la SC-06). El desarrollo continúa en el repositorio de código.

---

## Estructura del repositorio

```
Capstone/
├── Fase1/
│   ├── Evidencias individuales/   Autoevaluaciones 1.1 y 1.3, diarios de reflexión 1.2
│   └── Evidencias Grupales/       Formativa 1.4, Guía 1.5 (Definición Proyecto APT), cronograma y presentación
├── Fase2/
│   ├── Evidencias individuales/   Diarios de reflexión 2.1
│   ├── Evidencias Grupales/       Guía 2.4 (Informe de Avance), Guía 2.6 (Informe Final) e Informe de Evidencias
│   └── Evidencias Proyecto/       Presentación, documentación, sistema, informe final y videos (ver su README)
│       ├── Presentación Proyecto.pptx
│       ├── Evidencias de documentacion/   01-Inicio … 08-Gestion-PMBOK
│       ├── Evidencias de sistema/         Aplicacion/ y Base de datos/
│       ├── Informe Final/
│       └── Videos/
└── Fase3/
    ├── Evidencias Individuales/   Diarios de reflexión 3.1
    └── Evidencias Grupales/       Planilla de Evaluación Fase 3 y Presentación Final (Español)
```

Contenido de `Evidencias de documentacion/`:

```
01-Inicio/          Acta de Constitución y documento de inicio (definición del proyecto)
02-Metodologia/     Metodología híbrida PMBOK + Scrum (declaración y justificación)
03-Scrum/           Product Vision, Product Backlog, Sprint Backlogs, DoD, informes de sprint y retrospectivas
04-Requisitos/      SRS, planilla de requerimientos, matriz de trazabilidad y requisitos no funcionales
05-Diseno/          Arquitectura, diagramas UML y modelo de datos
06-Calidad/         Plan de pruebas, informes de pruebas y registro de defectos
07-Operacion/       Manual técnico, manual de usuario, registro del Go-Live e innovación
08-Gestion-PMBOK/   12 planes de gestión, anexos y solicitudes de cambio SC-01 a SC-06
```

---

*Proyecto de Título — Ingeniería en Informática · Duoc UC Plaza Norte · Semestre 2026-2*
