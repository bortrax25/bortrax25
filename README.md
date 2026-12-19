### Hola, soy Bortrax 👋

Soy un desarrollador joven que construye **backends y agentes de IA que actúan en sistemas reales**: servidores MCP, LLMs con herramientas y permisos acotados, y sistemas multiagente con validación estricta.

**La mayoría de lo que ves aquí lo construí trabajando con IA** (Claude Code y otros modelos), y no lo escondo: es mi forma de trabajar.
Yo diseño la arquitectura, tomo las decisiones, defino los contratos y las pruebas, y verifico cada resultado en uso real. La IA escribe gran parte del código. Así llevo de cero a funcionando, en semanas, proyectos que antes requerían un equipo.

## Lo que aporto

- **Aprendo rápido.** No sabía de cifrado de voz en Discord, de whisper.cpp con GPU ni del SDK de agentes de pi, y los puse a funcionar en uso real en días o pocas semanas. Domino una herramienta nueva usándola en un proyecto real.
- **Ideas nuevas.** Busco la forma simple que nadie probó: que un agente solo pueda citar un fragmento que existe en su fuente, o que una búsqueda determinista reemplace a una agéntica y el consumo de tokens baje casi 10 veces.
- **Formas nuevas de trabajar.** Trabajo con varios agentes en paralelo, por fases cortas y con evals que miden cada cambio. Si algo no mejora la métrica, se descarta.
- **Criterio con agentes que actúan.** Mis asistentes ejecutan acciones reales, así que les doy solo los permisos necesarios, valido cada argumento y dejo fuera de su alcance lo que no se puede deshacer.

## Proyectos destacados

### [camitop](https://github.com/bortrax25/camitop): asistente de reuniones con voz y MCP
Graba a cada participante de una llamada de Discord, transcribe en local con Whisper (GPU) y genera un informe PDF con decisiones y tareas. Cuando alguien dice «camitop, …», **responde por voz en plena llamada** y actúa sobre el tablero del equipo mediante **servidores MCP propios**: puede crear y mover tareas, pero no borrarlas. Lo usa mi equipo en sus reuniones.
`TypeScript` `Node.js` `Claude + MCP` `tool calling` `whisper.cpp` `SQLite` `vitest`

### [pi-investiga](https://github.com/bortrax25/pi-investiga): investigación multiagente con evidencia verificable
Un Director y 8 agentes operarios, cada uno con solo las herramientas de su rol. Cada frase del informe apunta a un fragmento literal de su fuente (SQLite + FTS5), toda salida de modelo se valida contra un JSON Schema y las descargas están protegidas contra SSRF. Con evals medí cada cambio: **98,1 % de citas respaldadas** y un costo de **$2,25 → $0,26** por investigación.
`TypeScript` `SQLite FTS5` `JSON Schema` `MCP` `seguridad de agentes` `evals`

### Más
- **Agente de la tele** (Python): Claude Agent SDK + servidor MCP en Python que controla mi tele LG por lenguaje natural y comprueba en pantalla lo que hizo.
- **[python-finanzas-cuantitativas](https://github.com/bortrax25/python-finanzas-cuantitativas):** curso de 43 unidades, de Python básico a DCF, LBO, opciones, machine learning y trading algorítmico.

## Stack

**Backend:** Python · TypeScript / Node.js · SQLite · APIs · Cloudflare Workers
**IA:** MCP · tool calling · Claude API y Agent SDK · multiagente · evals · Whisper · TTS
**Forma de trabajo:** Claude Code · agentes en paralelo · fases cortas · tests y métricas en cada cambio
