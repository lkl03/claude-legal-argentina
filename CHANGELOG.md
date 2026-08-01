# Changelog

## v1.1.0 — 2026-08-01

Ajustes salidos de dos pruebas del flujo (alta inicial y caso tributario con plazo corriendo).

- **Instalación en un paso**: el README trae un prompt listo para pegar en Claude Code, que instala la skill sola (clona el repo o baja el ZIP según haya git). Se mantienen la copia manual y `git clone` como alternativas.
- **Domicilio fiscal electrónico**: se incorporó la regla de perfeccionamiento de la notificación (RG 4280/2018) — apertura del documento o cero horas del lunes inmediato posterior —, de la que depende todo cómputo tributario nacional.
- **Plazos judiciales vs. administrativos**: separados explícitamente en el modo 5. La feria judicial no corre en sede administrativa, pero sí los feriados nacionales y los asuetos del organismo.
- Nueva sección de **calendarios** en `fuentes.md` (feriados, asuetos, ferias) y advertencia sobre los textos "TEXTO ORIGINAL" de InfoLEG.
- **Esqueleto completo del descargo del art. 17** de la Ley 11.683 en `redaccion-escritos.md`, más acreditación de representación ante ARCA.
- Tributario: la prórroga de la vista tratada como jugada temprana, advertencia sobre el **sumario instruido junto con la vista**, y regla de cómputo de la prescripción (desde el 1 de enero siguiente al vencimiento).
- **Triage de verificación**: el doble chequeo se aplica a lo que sostiene la conclusión; lo no verificado se declara siempre.
- **Urgencia con datos faltantes**: se responde con escenarios y se pide el dato, en lugar de esperar.

## v1.0.0 — 2026-08-01

Reorientación completa: de orientación jurídica para público general a **herramienta de trabajo para profesional matriculado**.

- **Workflow guiado**: alta inicial en tres pasos (nombre y matrículas, jurisdicciones y áreas, datos para escritos) con perfil persistente en `~/.claude/legal-argentina/perfil.md`; menú de siete tareas al inicio de cada sesión; preguntas mínimas antes de producir; cierre de cada entrega con pendientes y próximos pasos.
- **Comandos**: `ayuda`, `menú`, `perfil`, `verificar`, `fuentes`, `formal`, `simple`.
- **Protocolo de verificación en tiempo real**: fuentes oficiales primero, corroboración en dos fuentes independientes con al menos una oficial, control de fechas, y bloque de control de fuentes al pie de cada entrega.
- **Regla de jurisprudencia**: prohibición de citar fallos no verificados en la sesión; marcadores explícitos en su lugar.
- **Nuevo `references/tributario.md`**: ARCA, Ley 11.683 (determinación de oficio, recursos del art. 76, repetición, prescripción, infracciones, clausura, ejecución fiscal), impuestos nacionales, Ingresos Brutos y Convenio Multilateral, tasas municipales, regímenes de regularización y checklist de apertura de caso.
- **Nuevo `references/redaccion-escritos.md`**: estructura de demanda y contestación, fórmulas forenses, escritos administrativos y tributarios, checklist de cierre.
- Registro profesional en todas las referencias: se eliminaron las derivaciones a abogado y el lenguaje divulgativo.
- Correcciones de precisión: garantía y flete (art. 11 in fine Ley 24.240), rescisión anticipada del locatario (CCyC art. 1221), plazo mínimo legal (CCyC art. 1198), consolidación del régimen locativo por Ley 27.742, y advertencias de reforma sobre la Ley 24.240.

## v0.1.0 — 2026-08-01

Versión inicial, orientada a público sin formación legal.

- SKILL.md con reglas de comunicación en lenguaje claro, manejo de urgencias, verificación de vigencia normativa, estructura de respuesta, revisión de contratos con semáforo de riesgo y redacción de borradores.
- 8 archivos de referencia: normativa y prescripción (con irretroactividad, art. 7 CCyC), laboral (con reformas Ley Bases 27.742 y Ley 27.802/2026, kit post-despido y diferencias CABA/PBA), consumidor, civil/contratos (con regímenes de alquiler por fecha de firma, incl. DNU 70/2023 y continuación post-vencimiento art. 1218), familia y sucesiones, previsional y trámites (con fin de la moratoria 27.705 en marzo 2025), modelos de documentos, y fuentes oficiales.
- Afinada con dos casos de prueba (despido en PBA y cambio de índice de alquiler bajo DNU) ejecutados contra la skill antes de publicar.
