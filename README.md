### Hola, soy Bortrax 👋

Desarrollo **backends en TypeScript / Node.js** y **sistemas con LLMs que usan herramientas** (tool calling, MCP, multiagente). Construyo productos completos que uso en el día a día con mi equipo en S1express, una consultora de IA para pymes en Perú.

## Proyectos destacados

### [camitop](https://github.com/bortrax25/camitop): asistente de reuniones para Discord
Graba a cada participante, transcribe en local con Whisper (GPU), genera un informe PDF con decisiones y tareas, y **responde por voz en plena llamada** cuando alguien dice «camitop, …». El asistente usa Claude con **servidores MCP propios** para crear y mover tareas en el tablero del equipo.
`TypeScript` `Node.js` `discord.js` `Claude + MCP` `whisper.cpp` `SQLite` `Playwright` `vitest`

### [pi-investiga](https://github.com/bortrax25/pi-investiga): investigación multiagente con evidencia citada
Un Director y 8 operarios con herramientas acotadas por rol. Cada frase del informe apunta a un fragmento literal de su fuente (SQLite + FTS5), y toda salida de modelo se valida contra un JSON Schema. Con evals medí cada mejora: **98,1 % de citas respaldadas** y el costo bajó de $2,25 a **$0,26** por investigación.
`TypeScript` `SQLite FTS5` `JSON Schema` `tool calling` `MCP` `evals`

### [python-finanzas-cuantitativas](https://github.com/bortrax25/python-finanzas-cuantitativas): curso de Python para finanzas
43 unidades, desde los fundamentos hasta DCF, LBO, opciones, machine learning y trading algorítmico.

## Stack

**Backend:** TypeScript · Node.js · Python · SQLite / FTS5 · REST · Cloudflare Workers
**IA:** Claude API y Agent SDK · tool calling · MCP · sistemas multiagente · evals · Whisper · TTS
**Frontend:** React · Astro · Vite · HTML/CSS
