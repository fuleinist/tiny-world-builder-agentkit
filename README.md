# tiny-world-builder-agentkit

> Universal agent tool SDK â€” expose tiny-world-builder as LLM-native tools.

## Concept

Wrap tiny-world-builder's world model and mutation API as a first-class tool definition any LLM agent can use. Implement once; plug into OpenClaw, Claude Code, Cursor, HermÃ¨s, Roo Code.

## Tool schema

```json
{
  "name": "place_object",
  "description": "Place an object or terrain on a world cell",
  "parameters": {
    "type": "object",
    "properties": {
      "x": { "type": "integer", "description": "Grid X coordinate" },
      "z": { "type": "integer", "description": "Grid Z coordinate" },
      "kind": { "type": "string", "enum": ["house","tree","rock","water","grass","path","dirt","bridge","fence","crop","flower","bush","cow","sheep","erf","stone","lava","sand","snow","tuft","flower","pumpkin","carrot","sunflower"] },
      "terrain": { "type": "string", "enum": ["grass","water","stone","dirt","sand","snow","lava"] }
    },
    "required": ["x","z","kind"]
  }
}
```

```json
{
  "name": "query_world",
  "description": "Get all objects and terrain in a rectangular region",
  "parameters": {
    "type": "object",
    "properties": {
      "x1": { "type": "integer" },
      "z1": { "type": "integer" },
      "x2": { "type": "integer" },
      "z2": { "type": "integer" }
    },
    "required": ["x1","z1","x2","z2"]
  }
}
```

```json
{
  "name": "pathfind",
  "description": "Find a path between two cells avoiding terrain obstacles",
  "parameters": {
    "type": "object",
    "properties": {
      "fromX": { "type": "integer" },
      "fromZ": { "type": "integer" },
      "toX": { "type": "integer" },
      "toZ": { "type": "integer" }
    },
    "required": ["fromX","fromZ","toX","toZ"]
  }
}
```

```json
{
  "name": "get_world_summary",
  "description": "Get a text summary of the entire world state",
  "parameters": { "type": "object", "properties": {} }
}
```

## Architecture

```
agent (Claude/Cursor/OpenClaw)
  â†’ tool call (place_object, query_world, ...)
  â†’ agentkit adapter (this repo)
    â†’ world.json (world state)
      â†’ tiny-world-builder (rendered in browser)
```

## Implementations

- [tiny-world-memory](https://github.com/fuleinist/tiny-world-memory) â€” agent memory world
- [tiny-world-taskmap](https://github.com/fuleinist/tiny-world-taskmap) â€” task dependency map
- [tiny-world-sandbox](https://github.com/fuleinist/tiny-world-sandbox) â€” human/agent playground
- [tiny-world-sim](https://github.com/fuleinist/tiny-world-sim) â€” test suite as world

## Status

SDK in progress â€” core schema and adapters under development.