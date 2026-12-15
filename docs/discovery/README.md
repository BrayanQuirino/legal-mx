# HuellaVet — Product Discovery

## 1. Auditoría del estado actual
Fecha: 2026-12-14. Rama: main. Método: inspección estática del árbol, componentes principales y documentación; no se ejecutaron pruebas, revisión visual, pentest ni mediciones de rendimiento.

**Diagnóstico:** POC interactiva, no MVP operativo. Identidad visual y experiencia de búsqueda y agenda aprovechables; sin backend, persistencia ni autenticación real. No admitir datos reales.

### Inventario y decisiones preliminares
P = preservar; M = mejorar; R = rediseñar; V = validar con discovery; I = implementar antes de producción si aplica. Funcional significa únicamente dentro de la POC.

| Dominio | Capacidades existentes y decisión | Capacidades ausentes o no identificadas |
|---|---|---|
| Descubrimiento | Home y marca (P); búsqueda sintética (M); filtros especialidad, especie y precio (P); ubicación (M); modalidad (V); disponibilidad hoy (R); coincidencias por síntomas (V, no diagnóstico) | |
| Directorio | 40 perfiles ficticios (M); mapa, radio y tarjetas (P); perfil y servicios parciales (M) | Ubicaciones reales, reseñas verificadas y entidad clínica independiente (V) |
| Tutor | Portal simulado (M); mascotas, reservas y listado de citas sintéticos (P) | Alta de mascotas (M); historial, cartilla, recordatorios, comunicación y urgencias (V) |
| Veterinario | Panel simulado, calendario 7×24, selección múltiple, bloqueos y recurrencias, descansos (P); precios (M); modalidad (V); confirmar/cancelar citas (M); pacientes parciales (V) | Expediente, tratamientos, ingresos, inventario, empleados (V) |
| Citas | Fecha/hora, mascota, motivo (P); confirmación/cancelación (M); colisiones controladas solo en cliente (R) | Reprogramación, notificaciones, inasistencias (V); duración variable (M) |
| Administración | Panel (R); listados sintéticos (M); verificación simulada (R) | Verificación real de cédula y auditoría (I); incidencias (V) |
| Identidad y datos | Acceso, registro, roles y consentimiento simulados (R) | Persistencia, protección de datos, recuperación y respaldos (I) |
| Negocio | Sin modelo validado | Suscripciones, comisiones, pagos, facturación, adquisición, retención, analítica (V) |

### Arquitectura
React 19 + TypeScript + Vite; vistas tutor, veterinario y administración comparten React Context (DemoStore) con fixtures JSON. Leaflet/OpenStreetMap y CARTO para mapas; imágenes externas. GitHub Actions y Pages para CI y publicación estática; Vitest para pruebas unitarias. Backend solo planeado en apps/api/README.md, documentación heredada de Legal MX. No se justifica reescritura del frontend todavía.

### Registro de hallazgos
| ID | Hallazgo | Severidad para producción | Evidencia |
|---|---|---|---|
| AUD-001 | Estado en memoria, cambios perdidos al recargar | Crítica | DemoStore.tsx |
| AUD-002 | Selección libre de roles sin autorización servidor | Crítica | Portal.tsx |
| AUD-003 | Sin reserva transaccional ni control concurrente | Crítica | DemoStore.tsx |
| AUD-004 | Horas futuras abiertas por defecto incluso fuera del horario profesional | Alta | lib/availabilityPolicy.ts, WeeklyCalendar.tsx |
| AUD-005 | Reglas distintas para disponibilidad hoy y fechas futuras | Alta | lib/availabilityToday.ts, lib/availabilityPolicy.ts, DemoStore.tsx |
| AUD-006 | Verificación de cédula e identidad exclusivamente simulada | Alta | VerificationFlow.tsx |
| AUD-007 | Nomenclatura jurídica heredada (Lawyer, lawyer_id) | Media | DemoStore.tsx, LawyerMap.tsx, DemoDashboards.tsx |
| AUD-008 | Cinco hojas globales de estilos; revisar duplicidades | Media | main.tsx |
| AUD-009 | Documentación arquitectónica del producto jurídico | Media | docs/architecture/overview.md, apps/api/README.md, docs/decisions/0001-mvp.md |
| AUD-010 | Zona horaria fija de CDMX | Media | lib/scheduling.ts |
| AUD-011 | Intervalos de una hora | Media | lib/scheduling.ts |
| AUD-012 | Workflow Pages compila pero no ejecuta pruebas explícitamente; CI separado | Media | .github/workflows/pages.yml, ci.yml |

Los archivos frontend están bajo apps/web/src/. README raíz describe 40 profesionales, 100 tutores, 100 mascotas y 25 consultas sintéticas vinculadas a cinco agendas. index.html contiene noindex,nofollow. No confundir fixtures con mercado real.

### UX y calidad
Marca e identidad emocional prometedoras, directorio y agenda reutilizables. Validar navegación, complejidad de calendario, accesibilidad (hay atributos ARIA, sin auditoría), responsive y manejo de errores mediante pruebas reales. Verificar CI y cobertura de recorridos end-to-end. Evitar perfeccionamiento decorativo antes de validar necesidades.

### Decisiones y límites
Conservar marca, agenda, directorio, mapa, vistas, catálogos, reserva, pruebas y fixtures aislados. No iniciar IA diagnóstica, telemedicina, expediente completo, inventario, facturación, pagos, app nativa o monetización avanzada sin evidencia. No se modificó código ni se crearon tickets. Todas las decisiones son preliminares.

### Plan de discovery
1. Auditoría estática realizada; pruebas dinámicas pendientes.
2. Investigación de mercado mexicano.
3. Benchmark.
4. Necesidades y problemas de usuarios.
5. Validación de oportunidades.
6. Visión y estrategia.
7. Mapa de funcionalidades.
8. MVP.
9. Backlog priorizado.
10. Roadmap.

Pregunta rectora: ¿quién pagaría por HuellaVet, qué problema resolvería y por qué elegiría la plataforma en lugar de sus herramientas actuales?
