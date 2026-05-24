---
name: openclaw-plugin-api
description: Use when writing an OpenClaw plugin, implementing capability providers (text, speech, image, video, search, embeddings, realtime), registering HTTP routes, implementing context engines, or calling api.runtime.* helpers inside a plugin.
---

# OpenClaw Plugin API Reference

## Plugin Entry Point

```typescript
import type { OpenClawPluginDefinition } from "openclaw/plugin-sdk/plugin-entry";

const plugin: OpenClawPluginDefinition = {
  id: "my-vendor",
  name: "My Vendor",
  register(api) {
    // all registration calls go here
  },
};

export default plugin;
```

TypeScript uses Jiti as a fallback loader. Native plugins run **in-process** with the gateway — a plugin bug can crash the gateway.

## Architecture Principles

- **One plugin per vendor** — own all your surfaces in one plugin (text + speech + images), not separate plugins per capability.
- **Capability layering:** Core → Vendor plugin → Channel/feature plugin. Core owns orchestration; vendor owns API-specific logic.
- **Exports:** Use `plugin-sdk/gateway-runtime` and `plugin-sdk/security-runtime` for shared contracts. Don't rely on internal helpers.

---

## Capability Registration

### Text Inference — `api.registerProvider(config)`

```typescript
api.registerProvider({
  id: "my-provider",
  label: "My Provider",
  auth: [...],
  catalog: {
    order: "simple",
    run: async (ctx) => { /* return model list */ },
  },
  resolveDynamicModel: (ctx) => ({ /* model descriptor */ }),
  prepareRuntimeAuth: async (ctx) => ({ /* token exchange result */ }),
  resolveUsageAuth: async (ctx) => ({ /* usage credentials */ }),
  fetchUsageSnapshot: async (ctx) => ({ /* usage data */ }),
});
```

### Speech Synthesis — `api.registerSpeechProvider(config)`

```typescript
api.registerSpeechProvider({
  id: "my-tts",
  label: "My TTS",
  isConfigured: () => true,
  synthesize: async (req) => ({
    audioBuffer: Buffer.from([...]),
    outputFormat: "mp3",
  }),
});
```

### Media Understanding — `api.registerMediaUnderstandingProvider(config)`

```typescript
api.registerMediaUnderstandingProvider({
  id: "my-vision",
  capabilities: ["image", "audio", "video"],  // include only what you support
  describeImage:    async (req) => ({ text: "..." }),
  transcribeAudio:  async (req) => ({ text: "..." }),
  describeVideo:    async (req) => ({ text: "..." }),
});
```

### Other Capability Methods

| Method | Key config fields |
|---|---|
| `api.registerWebSearchProvider(config)` | Provider-specific search transport |
| `api.registerImageGenerationProvider(config)` | `id`, `label`, `generate()` |
| `api.registerVideoGenerationProvider(config)` | `id`, `label`, `generateVideo()` async fn |
| `api.registerEmbeddingProvider(config)` | Provider-specific |
| `api.registerRealtimeTranscriptionProvider(config)` | Provider-specific |
| `api.registerRealtimeVoiceProvider(config)` | Provider-specific |
| `api.registerChannel(config)` | Implements `ChannelMessageActionAdapter.describeMessageTool()` |
| `api.registerModelCatalogProvider(config)` | `provider`, `kinds`, `staticCatalog`, `liveCatalog` |

---

## Context Engine — `api.registerContextEngine(id, factory)`

```typescript
api.registerContextEngine("my-engine", (ctx) => ({
  info: { id: "my-engine", ownsCompaction: true },
  async ingest()               { return { ingested: true }; },
  async assemble({ ... })      { return { /* assembled context */ }; },
  async compact()              { return { ok: true }; },
}));
```

---

## HTTP Route — `api.registerHttpRoute(config)`

```typescript
api.registerHttpRoute({
  path: "/my-plugin/webhook",
  auth: "plugin",       // "gateway" | "plugin"
  match: "exact",       // "exact" (default) | "prefix"
  replaceExisting: false,
  handler: async (_req, res) => {
    res.statusCode = 200;
    return true;
  },
});
```

---

## Event Callback — `api.onConversationBindingResolved(callback)`

```typescript
api.onConversationBindingResolved(async (event) => {
  // event.status:   "approved" | "denied"
  // event.decision: "allow-once" | "allow-always" | "deny"
  // event.binding:  resolved binding (approved only) — has .conversationId
  // event.request:  original request details
});
```

---

## Runtime Helpers (`api.runtime.*`)

### TTS

```typescript
await api.runtime.tts.textToSpeech({ text, cfg })           // → {audioBuffer, sampleRate}
await api.runtime.tts.textToSpeechTelephony({ text, cfg })  // → telephony audio result
await api.runtime.tts.listVoices({ provider, cfg })         // → voice[] with metadata
```

### Media Understanding

```typescript
await api.runtime.mediaUnderstanding.describeImageFile({ filePath, cfg, agentDir? })   // → {text}
await api.runtime.mediaUnderstanding.describeVideoFile({ filePath, cfg })               // → {text}
await api.runtime.mediaUnderstanding.transcribeAudioFile({ filePath, cfg, mime? })      // → {text?}
await api.runtime.mediaUnderstanding.extractStructuredWithModel({
  provider, model,
  input,           // media input array
  instructions,    // string
  schemaName,      // string
  jsonSchema,      // JSON Schema object
  cfg,
})                                                                                       // → structured result
```

### Subagent

```typescript
await api.runtime.subagent.run({
  sessionKey,           // string
  message,              // string
  provider?,            // optional override
  model?,               // optional override
  deliver,              // boolean
})                      // → subagent result

await api.runtime.subagent.deleteSession(sessionId)
```

### Web Search

```typescript
api.runtime.webSearch.listProviders(config)                   // → provider[]
await api.runtime.webSearch.search(config, { query, count })  // → search results
```

### Image Generation

```typescript
await api.runtime.imageGeneration.generate(config, { prompt, size })  // → image result
api.runtime.imageGeneration.listProviders(config)                      // → provider[] with capabilities
```
