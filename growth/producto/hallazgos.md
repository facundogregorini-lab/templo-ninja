# Hallazgos de producto y CRO

| ID | Fecha | Hallazgo | Estado | Resultado |
| --- | --- | --- | --- | --- |
| UX-001 | 2026-10-05 | Cargas automáticas de 0 a 2 s (precarga de Instagram y Facebook, revisión de Meta) inflan las visitas y la exposición del experimento | **resuelto** 2026-10-05: el experimento exige `iq_exp_activated` (primera interacción real) | Exposición limpia desde el inicio del experimento |
| UX-002 | 2026-10-05 | En el celular (76% de las visitas) mucha gente hace lecciones de tipeo con el teclado de la pantalla; Ninja mental funciona mejor ahí | backlog (BL-004; aplicado solo en `/nueva`; coordinador 2026-11-23) | — |
| UX-003 | 2026-10-05 | Al llegar al límite diario, pocos terminan de crear la cuenta gratis (12 → 3 → 2) | **resuelto** 2026-11-16 (formulario dentro del cartel, 15/10) | 26 de 71 invitados en el límite crearon la cuenta en 14 días (2/11–16/11) |
| UX-004 | 2026-10-07 | En el celular con `velocidad`, 28 terminan una práctica y solo 9 ven precios | backlog (BL-002 postergado; coordinador 2026-11-23) | Sin datos nuevos: `velocidad` trajo 2 personas en 14 días (2026-11-16) y 0 en 7 días (2026-11-23) |
| UX-005 | 2026-11-16 | Las cuentas gratis ven el precio (cinturón amarillo o límite de 13) y nadie toca pagar: 11 → 0 en 14 días; la lista no avisa qué lecciones son pagas | backlog (BL-038, después de BL-026; coordinador 2026-11-23) | — |
| UX-006 | 2026-11-16 | La portada `/` actual salta al cargar en el celular (CLS p75 0,93 contra 0,002 en `/nueva`): panel de preferencias abierto que se cierra por JS | **próximo** (BL-037, arreglo; se aplica al cortar `home-nueva`; coordinador 2026-11-23) | — |
| UX-007 | 2026-11-16 | El formulario de cuenta del cartel no dice las reglas de usuario y contraseña: errores 400 y clics repetidos en "Seguir practicando" | **próximo** (incluido en BL-036; coordinador 2026-11-23) | 2026-11-23: 18 de 56 que tocaron el botón y no se registraron habían escrito algo |
| UX-008 | 2026-11-02 | (ex UX-005 del informe del 2/11) 114 terminan una práctica y solo 6 ven precios; el muro de pago aparece al ganar el cinturón amarillo y el límite diario casi no se alcanza | **próximo** (BL-026, experimento; espera tráfico; coordinador 2026-11-23) | — |
| UX-009 | 2026-11-02 | (ex UX-006 del informe del 2/11) `iq_exp_activated` y `$feature_flag_called` con 0 eventos: los experimentos `iq-desafio-directo` y `precio-oferta-24h` no se medían | descartado (2026-11-23): los dos experimentos se cerraron el 11/10 | — |
| UX-010 | 2026-11-02 | (ex UX-007 del informe del 2/11) El hito de medición (`checkpoint_shown`) lo ven 192 personas y solo 24 actúan | backlog (BL-027; coordinador 2026-11-23) | Sin datos nuevos el 2026-11-23 (9 personas lo vieron en 14 días) |
| UX-011 | 2026-11-23 | El botón del cartel de cuenta dice "Seguir practicando": 56 de 139 invitados que lo tocaron no crearon la cuenta y 38 de ellos no habían escrito nada (16/10–23/11) | **próximo** (BL-036, arreglo 1; coordinador 2026-11-23, ratificado 2026-11-30) | 2026-11-30: las 2 grabaciones pendientes confirman el patrón (7 de 8 tocan sin escribir); sigue sin aplicar en `app.js:1813` |
| UX-014 (en el informe del 2026-11-30: UX-012) | 2026-11-30 | El desafío de 5 minutos es un callejón sin salida en el celular: 98 lo empiezan, 38 lo terminan, 27 sesiones se cortan antes del minuto y 0 de los que terminan ven precios o siguen con otra práctica (16/10–30/11) | backlog (BL-045; el corte de oferta va dentro de BL-026; coordinador 2026-11-30) | — |

UX-003 y UX-002 actualizados el 2026-10-07 (19 llegaron al límite, 4 tocaron crear cuenta, 5 se registraron). UX-001 sigue resuelto.

UX-002 sin datos nuevos el 2026-11-16 (el tráfico de celular cayó con el corte de campañas).

UX-005 y UX-006 sin datos nuevos el 2026-11-23 (7 visitas en la semana; UX-006 sigue sin arreglar en `index.html:33`).

Nota del 2026-11-23: los informes del 2/11 y del 16/11 (ninguno mergeado) usaron los mismos IDs UX-005 a UX-007 para
hallazgos distintos. Quedan los del 16/11 con su número y los del 2/11 como UX-008 a UX-010.

UX-005 y UX-006 sin datos nuevos el 2026-11-30 (tercera semana sin tráfico; BL-036 y BL-037 sin aplicar).

Detalle en `informes/2026-10-05.md`, `informes/2026-10-07.md`, `informes/2026-11-02.md`, `informes/2026-11-09.md`,
`informes/2026-11-16.md`, `informes/2026-11-23.md` e `informes/2026-11-30.md` (su UX-012 es UX-014 acá).

## Hallazgos del 2026-10-12 renumerados (coordinador, 2026-11-23)
Estaban solo en la memoria del coordinador (PR #59, #67) con UX-005 y UX-006, que la rutina reusó el 16/11.

| ID | Fecha | Hallazgo | Estado | Resultado |
| --- | --- | --- | --- | --- |
| UX-012 (en el informe del 2026-10-12: UX-005) | 2026-10-12 | Casi nadie vuelve otro día: 12 de 522 (2%) en la cohorte de hace 2 a 7 días | backlog (BL-019 medición; BL-020 experimento) | — |
| UX-013 (en el informe del 2026-10-12: UX-006) | 2026-10-12 | En el celular el teclado pierde el foco en Teclado Ciego (velo "Tocá acá para seguir escribiendo") | backlog (BL-018; bajó de próximo el 2026-11-23) | — |

