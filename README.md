# Legal Argentina — asistente de trabajo jurídico para Claude Code

Skill de [Claude Code](https://claude.com/claude-code) pensada como **herramienta de trabajo para abogadas y abogados matriculados en Argentina**, con foco en **derecho tributario**, laboral, civil, familia y sucesiones.

No es un chatbot que responde suelto: es un **flujo de trabajo guiado**. La primera vez te pide tus datos profesionales y los guarda; después, cada sesión arranca con un menú de tareas y te va acompañando paso a paso, verificando en fuentes oficiales en tiempo real antes de afirmar nada.

## Qué hace

**Menú de tareas** al iniciar cada sesión:

1. **Redactar un escrito** — demanda, contestación, recurso, carta documento, nota
2. **Revisar un documento** — contrato, escrito de la contraparte, resolución, cédula
3. **Consulta jurídica** — qué dice hoy una norma, cómo está la jurisprudencia
4. **Tema tributario** — ARCA, determinaciones de oficio, recursos, moratorias, IIBB
5. **Plazos y vencimientos** — calcular un plazo, chequear prescripción
6. **Preparar una consulta con cliente** — qué documentación pedir, qué preguntar
7. **Otra cosa** — contale directamente qué necesitás

**Tres reglas que la hacen confiable para uso profesional:**

- **Verifica antes de afirmar.** Busca en InfoLEG, SAIJ, Boletín Oficial, ARCA y fiscos provinciales en el momento, corrobora con al menos dos fuentes (una oficial) y cierra cada trabajo con un **control de fuentes** para que puedas auditar de dónde salió cada dato.
- **Nunca inventa jurisprudencia.** Si un fallo no fue verificado en la sesión, no se cita: deja un marcador visible con qué buscar y dónde. Los montos en pesos tampoco se citan de memoria — siempre busca el vigente.
- **Vos revisás y firmás.** Todo sale como borrador, con los datos faltantes entre `[CORCHETES]` y una lista de lo que queda pendiente.

## Instalación

### Lo que necesitás antes

1. **Una cuenta de Claude** con un plan que incluya Claude Code (Pro o Max). Se crea en [claude.ai](https://claude.ai).
2. **Claude Code instalado.** Hay dos formas:
   - **App de escritorio (la más simple, recomendada):** descargala de [claude.com/claude-code](https://claude.com/claude-code) e instalala como cualquier programa de Windows. No hace falta usar la terminal.
   - **Por terminal:** requiere [Node.js](https://nodejs.org) versión 18 o superior y después el comando `npm install -g @anthropic-ai/claude-code`.

No hace falta nada más: la skill no usa programas adicionales ni instala dependencias.

### Instalar la skill

**La forma más simple: que Claude Code la instale solo.** Abrí Claude Code y pegale este mensaje tal cual:

```text
Instalá la skill de Claude Code que está en https://github.com/lkl03/claude-legal-argentina
dentro de mi carpeta de skills personales, en ~/.claude/skills/legal-argentina
(en Windows: %USERPROFILE%\.claude\skills\legal-argentina).

Si tengo git instalado, cloná el repositorio ahí. Si no tengo git, descargá el ZIP del
branch main y extraelo en esa ruta, sin la carpeta contenedora que agrega GitHub.
La carpeta final tiene que quedar con SKILL.md directamente adentro, más la carpeta references/.
Creá las carpetas que falten y confirmame al final que quedó bien instalada.
```

Claude Code se encarga del resto. Cuando termine, escribí `/legal-argentina` para empezar. Si no aparece, cerrá y volvé a abrir Claude Code.

**Alternativa manual, sin depender de Claude:**

1. En esta página, botón verde **Code → Download ZIP**.
2. Descomprimí el ZIP. Vas a obtener una carpeta `claude-legal-argentina-main`: **renombrala a `legal-argentina`**.
3. En el Explorador de Windows, pegá `%USERPROFILE%\.claude\skills` en la barra de dirección y dale Enter (si no existe, creá `.claude` y adentro `skills`).
4. Movés ahí la carpeta. Tiene que quedar: `C:\Users\TU-USUARIO\.claude\skills\legal-argentina\SKILL.md`

**Con git, en una línea** (en Mac o Linux la ruta es la misma):

```bash
git clone https://github.com/lkl03/claude-legal-argentina ~/.claude/skills/legal-argentina
```

## Primera vez que la usás

Abrí Claude Code y escribí:

```
/legal-argentina
```

La primera vez te va a hacer tres preguntas —tu nombre y matrícula(s), dónde y en qué trabajás, y datos opcionales para encabezar escritos— y las guarda en tu computadora (en `.claude/legal-argentina/perfil.md`) para no volver a pedírtelas. **Esos datos quedan solo en tu máquina; no se suben a este repositorio.**

Después vas a ver el menú y ya podés trabajar. También podés saltear el menú y pedirle directamente lo que necesitás, por ejemplo:

> *"Me llegó una vista del art. 17 de la 11.683 por diferencias en IVA de 2023. Notificada el martes. ¿Qué plazo tengo y cómo armamos el descargo?"*

> *"Revisá este contrato antes de que lo firme mi cliente: D:\casos\locacion.pdf"*

> *"Necesito una demanda por despido. Trabajó 6 años, la despidieron el 20 de julio, estaba registrada."*

Podés pasarle archivos escribiendo la ruta: lee PDF y Word.

## Comandos

Escribilos en cualquier momento, como palabra suelta:

| Comando | Qué hace |
|---|---|
| `ayuda` | Explica qué hace la skill y cómo se trabaja paso a paso |
| `menú` | Vuelve al menú de tareas |
| `perfil` | Muestra tus datos guardados y te deja modificarlos |
| `verificar` | Corre el chequeo de fuentes sobre lo último que produjo |
| `fuentes` | Lista las fuentes oficiales del tema, con links |
| `formal` | Reescribe lo último en registro de escrito judicial |
| `simple` | Reescribe lo último en lenguaje llano, para explicárselo a un cliente |

## Qué incluye

```
legal-argentina/
├── SKILL.md                        # Flujo de trabajo, verificación, reglas
└── references/
    ├── tributario.md               # ARCA, Ley 11.683, recursos, IIBB, ejecución fiscal
    ├── redaccion-escritos.md       # Estructura y fórmulas de escritos argentinos
    ├── normativa.md                # Jerarquía, prescripción, reformas 2023–2026
    ├── laboral.md                  # Despidos, indemnizaciones, registración
    ├── consumidor.md               # Garantías, reclamos, bancos, servicios
    ├── civil-contratos.md          # Alquileres, compraventa, daños, consorcio
    ├── familia-sucesiones.md       # Divorcio, alimentos, herencias
    ├── previsional-tramites.md     # ANSES, jubilaciones, red institucional
    ├── modelos.md                  # Cartas documento, telegramas, reclamos
    └── fuentes.md                  # InfoLEG, SAIJ, ARCA y cómo verificar
```

## Advertencia

Es una herramienta de asistencia para el trabajo de un profesional matriculado, no un sustituto del criterio profesional. **El contenido de los archivos de referencia refleja el estado del derecho al momento de escribirse y el derecho argentino cambia muy rápido** — sobre todo en materia tributaria, laboral y locativa. Por eso la skill verifica en fuentes oficiales durante el uso, pero la revisión final, la firma y la presentación son siempre de quien la usa.

## Licencia

MIT — ver [LICENSE](LICENSE).
