# ChoosePath — Backend

API REST en Node.js que alimenta el motor narrativo de ChoosePath. Gestiona el árbol de decisiones, el sistema de memorias persistentes y la integración con Claude API para generación de contenido en tiempo real.

---

## Índice

- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Variables de entorno](#variables-de-entorno)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Base de datos](#base-de-datos)
- [Endpoints](#endpoints)
- [Integración con Claude API](#integración-con-claude-api)
- [Sistema de memorias](#sistema-de-memorias)
- [Exportación HTML](#exportación-html)
- [Deploy en CubePath](#deploy-en-cubepath)
- [Scripts disponibles](#scripts-disponibles)

---

## Requisitos

- Node.js >= 18
- npm >= 9
- API Key de Anthropic (`claude-sonnet-4-20250514`)

---

## Instalación

```bash
cd backend
npm install
cp .env.example .env
# Editar .env con tu ANTHROPIC_API_KEY
npm run dev
```

El servidor arranca en `http://localhost:3000`.

---

## Variables de entorno

```env
# .env.example

ANTHROPIC_API_KEY=sk-ant-...        # Requerida
PORT=3000                           # Opcional, default 3000
DATABASE_PATH=./db/choosepath.sqlite
FRONTEND_URL=http://localhost:4200  # Para CORS en desarrollo
NODE_ENV=development
```

---

## Estructura del proyecto

```
backend/
├── index.js               # Entry point, configura Express
├── routes/
│   ├── stories.js         # CRUD de historias
│   ├── nodes.js           # CRUD de nodos del árbol
│   ├── memories.js        # Lectura de memorias por historia
│   └── ai.js              # Generación narrativa con Claude
├── db/
│   ├── database.js        # Conexión SQLite + inicialización de tablas
│   └── choosepath.sqlite  # Generado automáticamente al primer arranque
├── services/
│   ├── claude.js          # Lógica de llamada a Claude API
│   ├── memory.js          # Resolución de memorias relevantes por escena
│   └── export.js          # Generación de HTML jugable standalone
├── middleware/
│   └── errorHandler.js    # Manejo centralizado de errores
├── .env.example
├── package.json
└── README.md
```

---

## Base de datos

SQLite gestionado con el paquete `better-sqlite3` (síncrono, sin callbacks).

### Inicialización automática

Al arrancar, `db/database.js` ejecuta `CREATE TABLE IF NOT EXISTS` para todas las tablas. No requiere migraciones manuales en desarrollo.

### Esquema completo

```sql
-- Historia principal
CREATE TABLE IF NOT EXISTS stories (
  id          TEXT PRIMARY KEY,           -- UUID v4
  title       TEXT NOT NULL,
  genre       TEXT,                       -- 'aventura' | 'terror' | 'sci-fi' | 'fantasia'
  root_node_id TEXT,                      -- FK al nodo raíz
  created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Nodos del árbol de decisiones
CREATE TABLE IF NOT EXISTS nodes (
  id           TEXT PRIMARY KEY,
  story_id     TEXT NOT NULL REFERENCES stories(id) ON DELETE CASCADE,
  parent_id    TEXT,                      -- NULL = nodo raíz
  choice_taken TEXT,                      -- Texto de la opción que llevó aquí
  label        TEXT NOT NULL,             -- Nombre corto del nodo (para el árbol)
  scene        TEXT NOT NULL,             -- Texto narrativo completo (puede incluir HTML)
  events       TEXT DEFAULT '[]',         -- JSON: [{type, who, txt}]
  choices      TEXT DEFAULT '[]',         -- JSON: [{k, text}]
  mem_keys     TEXT DEFAULT '[]',         -- JSON: ["clave_mem_1", "clave_mem_2"]
  depth        INTEGER DEFAULT 0,
  is_ending    INTEGER DEFAULT 0,         -- 1 = rama finalizada
  created_at   DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Memorias persistentes por historia
CREATE TABLE IF NOT EXISTS memories (
  id         TEXT PRIMARY KEY,
  story_id   TEXT NOT NULL REFERENCES stories(id) ON DELETE CASCADE,
  key        TEXT NOT NULL,               -- Identificador único p.ej. "drace_agente_kael"
  who        TEXT NOT NULL,               -- Personaje que genera la memoria
  txt        TEXT NOT NULL,               -- Descripción corta de lo recordado
  node_id    TEXT REFERENCES nodes(id),   -- Nodo donde se generó
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(story_id, key)                   -- Una memoria por clave por historia
);
```

---

## Endpoints

### Historias

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/api/stories` | Listar todas las historias |
| `POST` | `/api/stories` | Crear nueva historia |
| `GET` | `/api/stories/:id` | Obtener historia con su árbol completo |
| `DELETE` | `/api/stories/:id` | Eliminar historia y todos sus nodos |

**POST `/api/stories`**
```json
// Request
{
  "title": "El Galeón de la Niebla",
  "genre": "aventura",
  "opening_scene": "El alba tiñe Portum Velorum de color melocotón y sal..."
}

// Response 201
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "El Galeón de la Niebla",
  "root_node_id": "node_abc123",
  "created_at": "2026-03-20T10:00:00.000Z"
}
```

---

### Nodos

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/api/stories/:storyId/nodes` | Árbol completo de nodos |
| `GET` | `/api/stories/:storyId/nodes/:id` | Nodo individual |
| `POST` | `/api/stories/:storyId/nodes` | Crear nodo manualmente |

**GET `/api/stories/:storyId/nodes`**
```json
// Response 200
{
  "nodes": [
    {
      "id": "node_abc123",
      "parent_id": null,
      "label": "Puerto",
      "depth": 0,
      "choices": [
        { "k": "A", "text": "Acercarte a la figura del muelle" },
        { "k": "B", "text": "Abordar a Drace" },
        { "k": "C", "text": "Colarte en la bodega" }
      ],
      "children": ["node_def456", "node_ghi789"]
    }
  ]
}
```

---

### Generación con IA

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/api/stories/:storyId/generate` | Generar siguiente nodo con Claude |

**POST `/api/stories/:storyId/generate`**
```json
// Request
{
  "parent_node_id": "node_abc123",
  "choice_text": "Acercarte a la figura del muelle siete"
}

// Response 200
{
  "node": {
    "id": "node_new999",
    "label": "Mira",
    "scene": "La figura aparta la capucha. Es Mira Solano...",
    "events": [
      { "type": "mystery", "who": "Mira Solano", "txt": "Viva. Dos años desaparecida." },
      { "type": "event",   "who": "Sello de cuervo", "txt": "Lacre negro. Solo el Juez puede abrirlo." }
    ],
    "choices": [
      { "k": "A", "text": "Buscar a Drace para cruzar a Isla Negra" },
      { "k": "B", "text": "Romper el sello y leer el mensaje" },
      { "k": "C", "text": "Seguir a Mira entre la niebla" }
    ],
    "depth": 1
  },
  "new_memories": [
    { "key": "mira_viva", "who": "Mira Solano", "txt": "Viva tras dos años desaparecida." }
  ]
}
```

---

### Memorias

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/api/stories/:storyId/memories` | Todas las memorias activas |
| `DELETE` | `/api/stories/:storyId/memories` | Limpiar memorias (reset) |

**GET `/api/stories/:storyId/memories`**
```json
// Response 200
{
  "memories": [
    {
      "key": "drace_agente_kael",
      "who": "Capitán Drace",
      "txt": "Confirmado como agente de Kael.",
      "node_id": "node_xyz",
      "created_at": "2026-03-20T10:15:00.000Z"
    }
  ]
}
```

---

### Exportación

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/api/stories/:storyId/export` | HTML jugable standalone (descarga) |
| `GET` | `/api/stories/:storyId/export/json` | Árbol completo en JSON |

---

## Integración con Claude API

El servicio `services/claude.js` construye el prompt con tres capas de contexto:

1. **Historia hasta el momento** — resumen de los últimos 5 nodos visitados
2. **Memorias activas** — lista de lo que el jugador ha descubierto
3. **Elección actual** — lo que acaba de decidir

```javascript
// services/claude.js
const Anthropic = require('@anthropic-ai/sdk');
const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

async function generateNextNode(storyContext, choiceText, activeMemories) {
  const memoriesText = activeMemories.length
    ? activeMemories.map(m => `- ${m.who}: ${m.txt}`).join('\n')
    : 'Ninguna aún.';

  const message = await client.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1024,
    messages: [{
      role: 'user',
      content: `Eres el narrador de una historia interactiva de aventuras. Escribe en español.

Historia reciente:
${storyContext}

Memorias activas del jugador (lo que ha descubierto):
${memoriesText}

El jugador elige: "${choiceText}"

Responde SOLO con JSON válido, sin texto adicional ni bloques de código:
{
  "label": "Nombre corto del nodo (1-3 palabras)",
  "scene": "Texto narrativo de 3-5 oraciones, inmersivo, en segunda persona. Puede referenciar memorias activas si es relevante.",
  "events": [
    { "type": "enemy|event|warning|mystery", "who": "Nombre del personaje o evento", "txt": "Descripción breve (1 oración)" }
  ],
  "choices": [
    { "k": "A", "text": "Opción A (máximo 8 palabras)" },
    { "k": "B", "text": "Opción B (máximo 8 palabras)" },
    { "k": "C", "text": "Opción C (máximo 8 palabras)" }
  ],
  "memories": [
    { "key": "clave_snake_case", "who": "Personaje", "txt": "Lo que este personaje recordará" }
  ],
  "isEnding": false
}`
    }]
  });

  const raw = message.content[0].text;
  return JSON.parse(raw);
}

module.exports = { generateNextNode };
```

### Manejo de errores de parseo

Claude puede devolver JSON con pequeñas imperfecciones. El servicio incluye un fallback de limpieza:

```javascript
function safeParseJSON(raw) {
  try {
    return JSON.parse(raw);
  } catch {
    // Eliminar bloques markdown si Claude los añade
    const clean = raw.replace(/```json\n?/g, '').replace(/```\n?/g, '').trim();
    return JSON.parse(clean);
  }
}
```

---

## Sistema de memorias

Las memorias resuelven cuáles son relevantes para una escena dada comparando las palabras clave del texto con los personajes en memoria:

```javascript
// services/memory.js
function getRelevantMemories(sceneText, allMemories) {
  const haystack = sceneText.toLowerCase();
  return allMemories.filter(mem => {
    const words = mem.who.toLowerCase().split(/\s+/);
    return words.some(w => w.length > 3 && haystack.includes(w));
  });
}

function buildMemoryEchoes(sceneText, memories) {
  const relevant = getRelevantMemories(sceneText, memories);
  return relevant.map(m => `◆ Memoria — ${m.who}: ${m.txt}`).join('\n');
}

module.exports = { getRelevantMemories, buildMemoryEchoes };
```

El resultado se inyecta en el prompt de Claude y también se devuelve al frontend para renderizado visual.

---

## Exportación HTML

`services/export.js` recorre el árbol completo de nodos y genera un único archivo `.html` autocontenido — sin dependencias externas, sin backend. El jugador puede descargarlo y jugarlo offline.

```javascript
// services/export.js
async function exportStoryAsHTML(storyId, db) {
  const story  = db.prepare('SELECT * FROM stories WHERE id = ?').get(storyId);
  const nodes  = db.prepare('SELECT * FROM nodes WHERE story_id = ?').all(storyId);

  const nodesJSON = JSON.stringify(
    nodes.map(n => ({
      ...n,
      events:  JSON.parse(n.events  || '[]'),
      choices: JSON.parse(n.choices || '[]'),
    }))
  );

  return `<!DOCTYPE html>
<html lang="es">
<head><meta charset="UTF-8"><title>${story.title}</title>
<!-- estilos y lógica del juego incrustados -->
</head>
<body>
<script>
  const STORY_DATA = ${nodesJSON};
  // lógica de navegación standalone
</script>
</body>
</html>`;
}
```

---

## Deploy en CubePath

### 1. Crear servidor Node.js en CubePath

En el panel de CubePath, crear un servidor de tipo **Node.js** con:

```
Build command:  npm install
Start command:  node index.js
Port:           3000
```

### 2. Variables de entorno en CubePath

```
ANTHROPIC_API_KEY   = sk-ant-...
NODE_ENV            = production
DATABASE_PATH       = /data/choosepath.sqlite
FRONTEND_URL        = https://choosepath-front.cubepath.app
PORT                = 3000
```

> En producción, usar el path `/data/` para que la base de datos sea persistente entre deploys.

### 3. Health check

```
GET /health
→ { "status": "ok", "uptime": 123.45 }
```

CubePath puede usar este endpoint para verificar que el servidor está activo.

---

## Scripts disponibles

```bash
npm run dev      # Nodemon — recarga automática en desarrollo
npm start        # Producción
npm run db:reset # Elimina y recrea la base de datos (¡borra todos los datos!)
npm run seed     # Carga historia de ejemplo en la base de datos
```

---

## Dependencias principales

```json
{
  "dependencies": {
    "@anthropic-ai/sdk": "^0.36.0",
    "better-sqlite3":    "^9.4.3",
    "cors":              "^2.8.5",
    "dotenv":            "^16.4.5",
    "express":           "^4.18.3",
    "uuid":              "^9.0.1"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  }
}
```

---

## Respuestas de error

Todos los errores siguen el mismo formato:

```json
{
  "error": {
    "code":    "NODE_NOT_FOUND",
    "message": "El nodo especificado no existe en esta historia.",
    "status":  404
  }
}
```

| Código | Significado |
|--------|-------------|
| `STORY_NOT_FOUND` | Historia no encontrada |
| `NODE_NOT_FOUND` | Nodo no encontrado |
| `CLAUDE_ERROR` | Fallo en la llamada a Claude API |
| `PARSE_ERROR` | Claude devolvió JSON inválido |
| `VALIDATION_ERROR` | Campos requeridos faltantes |

---

*Parte del proyecto ChoosePath — Hackatón CubePath 2026*
