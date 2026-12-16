# HuellaVet — Mercado y benchmark competitivo

**Fecha de consolidación:** 2026-12-15  
**Mercado inicial:** México | **Estado:** investigación secundaria preliminar  
**Documento relacionado:** [Auditoría del producto](../README.md)

> **Decisión de producto:** HuellaVet será un portal público para encontrar y reservar servicios veterinarios, conectado con herramientas de gestión profesional. No será únicamente un software administrativo de clínicas.

## 1. Resumen ejecutivo

- México cuenta con una amplia población de animales de compañía y una base importante de consumidores digitales.
- Existe competencia tanto en software clínico como en marketplaces; Dogtoralia, DirectorioVet y Vetty son los referentes directos identificados.
- La oportunidad que debemos validar es generar nuevos pacientes para veterinarios y facilitar una atención confiable y continua para los tutores.
- No es necesario sustituir el software existente de las clínicas: HuellaVet podría complementarlo como canal de adquisición, reservas y retención.
- Priorizar profesionales independientes y clínicas pequeñas como segmentos de investigación; comenzar con un piloto geográfico concentrado.
- La demanda, disposición a pagar y diferenciación todavía no están validadas con clientes reales.

## 2. Mercado mexicano

| Indicador | Referencia de investigación |
|---|---:|
| Mascotas, ENBIARE 2025 | 77.3 millones |
| Perros | 41.2 millones |
| Gatos | 19.2 millones |
| Otras mascotas | 16.9 millones |
| Viviendas con mascotas | 66.4% |
| Usuarios de internet, ENDUTIH 2025 | 104.9 millones |
| Población de 6 años o más usuaria de internet | 86.1% |
| Hogares con internet, CDMX | 90.5% |

Encuesta UVM (enero de 2024, 540 participantes en línea; publicada en marzo de 2024): 69% consulta al veterinario como fuente de información de salud animal; 48% busca sitios especializados; 43% visitó al veterinario 2–3 veces en el último año y 14% entre 4–6 veces. 87% visitó veterinarias locales al menos una vez al año para adquirir productos y 70% considera profesionales a las clínicas locales. Gasto médico de tres meses reportado: 51% entre $1–999, 22% entre $1,000–2,999 y 11% superior a $3,000 MXN; categorías no exhaustivas. Estos resultados describen la muestra, no a toda la población.

**Implicación:** el tamaño del mercado y la recurrencia de la atención justifican investigar la oportunidad, pero no prueban demanda ni rentabilidad de HuellaVet.

**Dimensionamiento B2B pendiente:** obtener del DENUE la cantidad de establecimientos de la actividad SCIAN 541941 (servicios veterinarios privados para mascotas), validar edición y segmentar por zona y tamaño. No confundir número de establecimientos con número de profesionales ni usar población de mascotas como mercado pagador.

**Piloto propuesto:** Naucalpan, Tlalnepantla y Miguel Hidalgo por facilidad de investigación y captación concentrada; expansión potencial a CDMX/Edomex, Guadalajara y Monterrey, sujeta a evidencia.

## 3. Benchmark competitivo

### Posicionamiento y precios de referencia

Precios mensuales publicados en MXN recopilados en el análisis preliminar del 14 de diciembre de 2026; **no constituyen cotizaciones vigentes verificadas en esta consolidación**. Revisar impuestos, promociones, límites de usuarios y complementos antes de decidir precios.

| Competidor | Directorio público multiclínica identificado | Propuesta principal | Entrada | Otros planes / condiciones | Prueba anunciada |
|---|---|---|---:|---|---|
| [DirectorioVet](https://directoriovet.com/para-veterinarios) | Sí | Directorio, reservas y adquisición | Gratis / $249 | $699; integración Mascotas Vet | Perfil gratuito |
| [Vetty](https://vetty.mx/membresias) | Sí | Ecosistema de mascotas y gestión | Gratis / $299 | $459; clínica en despliegue progresivo | 90 días |
| [Dogtoralia](https://dogtoralia.mx/precios) | Sí | Marketplace y gestión clínica | $599 | +$399 por veterinario; más IVA | 30 días |
| [PixelVet](https://pixelvetsos.com/precio/) | No identificado | Gestión integral de clínicas | $399 | $499; complementos | 15 días |
| [Petly](https://petly.mx/precios) | No identificado | Gestión y conexión con tutores | $390 | $789 / $1,590 | 30 días |
| [VetDoc](https://vetdoc.mx/) | No identificado | Gestión clínica modular | $350 | Personalizado; plan clínico | Demo |
| [VetNova](https://vetnova.mx/) | No identificado | Gestión y automatización | $999 | $1,899 / $3,499 | 14 días |
| [VetTrack](https://vettrack.mx/) | No identificado | Expedientes y seguimiento | $699 | $1,299 / cotización; descuento anunciado | Por verificar |
| [Kinnu](https://kinnu.vet/planes) | No identificado | Citas, clínica y cobros | $799 | Plan clínico | 14 días |
| [TeriumVet](https://teriumvet.com/) | No identificado | Gestión y automatización | $490 | $1,490 / $2,490; promocionales, más IVA | Demo |

### Matriz de capacidades

**S** = oferta reportada; **P** = parcial, asociada o condicionada; **—** = no identificada (no demuestra ausencia); **H** = hipótesis propuesta para HuellaVet, no funcionalidad productiva. Matriz basada en el benchmark anterior, sin prueba de uso ni nueva verificación en esta consolidación.

| Plataforma | Reserva online | Portal tutor | Reseñas verificadas | Captación | Agenda | Expediente | Vacunas | WhatsApp | Inventario | POS | CFDI | IA |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| HuellaVet | H | H | H | H | H | H | H | H | — | — | — | — |
| DirectorioVet | S | P | S | S | S | P | P | S | P | P | P | — |
| Vetty | S | S | P | S | S | P | P | S | — | — | — | — |
| Dogtoralia | S | S | S | S | S | S | S | — | — | — | — | — |
| PixelVet | S | S | — | P | S | S | P | S | S | S | S | S |
| Petly | S | S | — | P | S | S | P | S | S | S | — | S |
| VetDoc | — | — | — | — | S | S | S | — | S | S | — | — |
| VetNova | P | S | — | P | S | S | S | S | S | S | S | — |
| VetTrack | — | S | — | P | P | S | S | S | P | P | — | — |
| Kinnu | S | S | — | P | S | S | S | S | S | S | S | — |
| TeriumVet | S | S | S | S | S | S | S | S | S | S | S | S |

**Lectura competitiva:** segmento de entrada de pago orientativo $249–399, intermedio $400–799 y avanzado $800–3,500. No comparar exclusivamente por precio o cantidad de módulos. Dogtoralia compite directamente en búsqueda y reserva; DirectorioVet en visibilidad y captación; Vetty en amplitud del ecosistema. PixelVet y otros gestores pueden ser tanto sustitutos parciales como futuros sistemas complementarios.

## 4. Visión y propuesta de valor

**HuellaVet: encontrar al profesional veterinario adecuado, organizar la atención y facilitar su continuidad.**

| Usuario | Valor esperado |
|---|---|
| Tutor | Descubrir y comparar profesionales por especie, especialidad, ubicación, precio y disponibilidad; reservar y gestionar mascotas. |
| Veterinario independiente | Visibilidad, nuevos pacientes, agenda y seguimiento sin adoptar un ERP completo. |
| Clínica | Captación, coordinación de profesionales y atención organizada. |
| Recepción | Menos coordinación manual de citas y comunicaciones. |
| Especialista | Visibilidad ante tutores con necesidades específicas. |

Tres pilares conectados: **Adquisición → Operación → Retención**. El portal público y el panel profesional deben compartir disponibilidad y reservas; la confianza profesional es transversal.

## 5. Registro de oportunidades

| ID | Hipótesis de diferenciación | Prioridad de investigación |
|---|---|---|
| OPP-001 | Búsqueda por profesional individual además de clínica | Alta |
| OPP-002 | Identidad y cédula verificadas de manera transparente | Alta |
| OPP-003 | Filtros por especie, especialidad, servicio y ubicación | Alta |
| OPP-004 | Disponibilidad real sincronizada con agenda | Alta |
| OPP-005 | Herramientas accesibles para independientes | Alta |
| OPP-006 | Comparación transparente de precios | Alta |
| OPP-007 | Historial centrado en la mascota, con permisos | Alta |
| OPP-008 | Medición de pacientes nuevos generados | Alta |
| OPP-009 | Adopción sin sustituir el software de la clínica | Alta |
| OPP-010 | Recordatorios y seguimiento preventivo | Media |
| OPP-011 | Descubrimiento de atención para especies exóticas | Media |
| OPP-012 | Integraciones con sistemas existentes | Media |

Problemas por validar: HYP-001 captación; HYP-002 coordinación manual; HYP-003 inasistencias; HYP-004 información dispersa; HYP-005 seguimiento; HYP-006 búsqueda de especialistas; HYP-007 precios y disponibilidad inciertos; HYP-008 olvido de cuidados; HYP-009 confianza profesional; HYP-010 adopción de herramientas complejas.

## 6. Modelo comercial preliminar

- Tutor: búsqueda y reserva gratuitas como hipótesis.
- Profesional Free: perfil público, búsqueda, verificación, contacto y agenda/reservas limitadas.
- Professional: hipótesis de $249–399 MXN/mes por agenda, reservas automatizadas, recordatorios, gestión de pacientes, estadísticas y retención; probar límites y unidad de cobro.
- Verificación profesional no debe depender del pago. No confundir posición patrocinada con acreditación.
- Evaluar suscripción frente a comisión por cita y otros esquemas, sin decidir antes de entrevistar clientes.

Escenario ilustrativo a $299 mensuales: 10 clientes = $2,990 MRR; 50 = $14,950; 100 = $29,900; 250 = $74,750; 500 = $149,500; 1,000 = $299,000. Ingresos brutos hipotéticos, no previsión ni utilidad. Pendientes CAC, churn, soporte, infraestructura, mensajería, impuestos y margen.

## 7. Alcance y medición

**Candidatos para MVP:** directorio público, perfiles verificados, búsqueda y mapa, reservas y agenda sincronizadas, mascotas básicas y panel profesional. Condiciones de producción: autenticación, autorización, persistencia, control de concurrencia, privacidad y verificación real (ver AUD-001 a AUD-006).

**Investigar antes de comprometer:** estadísticas de adquisición, recordatorios, historial clínico e integraciones. **Posponer:** inventario, POS, CFDI, hospitalización e IA clínica; no competir por volumen de funciones.

**North Star propuesta:** consultas efectivamente atendidas y originadas en HuellaVet al mes. KPIs: profesionales activos verificados, búsquedas exitosas, conversión búsqueda-reserva, citas atendidas, nuevos pacientes por profesional, recurrencia de tutores, conversión a pago y cancelación de suscripciones.

## 8. Siguiente fase: investigación primaria

Entrevistar a independientes, clínicas pequeñas, recepción, especialistas y tutores. Observar cómo consiguen pacientes, gestionan citas, atienden mensajes, manejan cancelaciones y eligen herramientas. Probar un recorrido búsqueda → reserva → atención y disposición a pagar. Medir la capacidad de captar oferta y demanda en una zona antes de ampliar. Revisar normativa mexicana, privacidad, verificación profesional y condiciones de marketplace antes del piloto.

**Criterio de avance:** evidencia de problemas frecuentes y relevantes, una ventaja valorada frente a alternativas, voluntad de participar en un piloto y señales de pago. Después definir estrategia, mapa de capacidades, MVP, backlog y roadmap. No crear tickets ni modificar código durante discovery.

## 9. Fuentes y calidad de evidencia

Referencias recopiladas en las investigaciones anteriores; las cifras, enlaces y características comerciales se conservan para trazabilidad y requieren cotejo directo antes de utilizarlas como evidencia definitiva. Esta consolidación no realizó una nueva búsqueda ni pruebas funcionales de competidores.

- [INEGI ENBIARE 2025](https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2026/enbiare/ENBIARE2025_CP.pdf), publicación referida: 14 julio 2026, México.
- [INEGI ENDUTIH 2025](https://operaintercensal.inegi.org.mx/2026/06/18/resultados-de-la-encuesta-nacional-sobre-disponibilidad-y-uso-de-tecnologias-de-la-informacion-en-los-hogares-endutih-2025/), publicación referida: 18 junio 2026, México.
- [INEGI DENUE](https://www.inegi.org.mx/app/mapa/denue/), México; edición y conteo pendientes de corroboración.
- [UVM — Animales de compañía](https://opinionpublica.uvm.mx/estudios/animales-de-compania-de-la-interaccion-familiar-a-una-nueva-dinamica-social-y-economica/), publicación referida: 1 marzo 2024, México, encuesta en línea.
- [PetDesk/Vetstoria — State of Veterinary Practice Management](https://petdesk.com/state-of-veterinary-practice-management), referencia internacional 2026 (400 profesionales norteamericanos según el análisis anterior); no extrapolar a México.
- Sitios comerciales de cada competidor enlazados en la tabla. Fecha de referencia del benchmark: 14 diciembre 2026; precios variables y afirmaciones de proveedores, no evidencia independiente.

**Estado:** auditoría estática documentada; mercado y benchmark preliminares documentados; entrevistas, validación comercial, cuantificación B2B, revisión legal y estrategia definitiva pendientes.
