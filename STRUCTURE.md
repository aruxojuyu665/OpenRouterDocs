# OpenRouter Documentation Structure

This repository contains a complete copy of the OpenRouter.ai documentation organized in a clear, hierarchical structure for easy navigation and reference.

## Repository Organization

```
OpenRouterDocs/
├── README.md                    # Main navigation and introduction
├── STRUCTURE.md                 # This file - documentation structure
└── docs/                        # All documentation files
    ├── index.md                 # Main documentation homepage
    ├── quickstart.md            # Quick start guide
    ├── faq.md                   # Frequently asked questions
    ├── overview/                # Overview section
    │   ├── principles.md        # OpenRouter principles
    │   └── models.md            # Available models
    ├── features/                # Features documentation
    │   ├── privacy-and-logging.md
    │   ├── zdr.md               # Zero Data Retention
    │   ├── model-routing.md
    │   ├── provider-routing.md
    │   ├── exacto-variant.md
    │   ├── latency-and-performance.md
    │   ├── presets.md
    │   ├── prompt-caching.md
    │   ├── structured-outputs.md
    │   ├── tool-calling.md
    │   ├── multimodal.md
    │   ├── message-transforms.md
    │   ├── uptime-optimization.md
    │   ├── web-search.md
    │   ├── zero-completion-insurance.md
    │   └── provisioning-api-keys.md
    ├── api-reference/           # API Reference documentation
    │   ├── overview.md
    │   ├── streaming.md
    │   ├── embeddings.md
    │   ├── limits.md
    │   ├── authentication.md
    │   ├── parameters.md
    │   ├── errors.md
    │   ├── responses-api.md
    │   └── beta-responses.md
    ├── use-cases/               # Use cases and examples
    │   ├── byok.md              # Bring Your Own Key
    │   ├── crypto-api.md
    │   ├── oauth-pkce.md
    │   ├── mcp-servers.md
    │   └── organization-management.md
    └── community/               # Community integrations
        ├── effect-ai-sdk.md
        ├── arize.md
        ├── langfuse.md
        ├── mastra.md
        ├── vercel-ai-sdk.md
        ├── xcode.md
        └── zapier.md
```

## Documentation Sections

### Overview
Core concepts and principles of OpenRouter, including available models and platform overview.

### Features
Detailed documentation of OpenRouter features including privacy controls, routing options, caching, structured outputs, and more.

### API Reference
Complete API documentation covering authentication, parameters, streaming, embeddings, error handling, and response formats.

### Use Cases
Practical guides for specific use cases such as BYOK (Bring Your Own Key), cryptocurrency payments, OAuth integration, and organization management.

### Community
Integration guides for popular frameworks and tools including Vercel AI SDK, Langfuse, Mastra, Arize, and others.

## Statistics

- **Total Documentation Files**: 42 markdown files
- **Main Sections**: 5 (Overview, Features, API Reference, Use Cases, Community)
- **Source**: https://openrouter.ai/docs/

## Notes

Some sections listed in the original documentation navigation were not available (returned 404 errors). This repository contains all publicly accessible documentation as of the collection date.

### Unavailable Sections
The following sections were listed in the navigation but are not currently available:
- Analytics section (credits, embeddings, generations, models)
- Endpoints section (parameters, providers, api-keys, oauth, chat, completions)
- SDK Reference section (python-sdk, typescript-sdk)
- For Providers section (reasoning-tokens, usage-accounting, user-tracking)
- Some community integrations (frameworks-and-integrations, langchain, livekit, openai-sdk, pydanticai, discord)
- Overview: Enterprise
- Features: App Attribution

These sections may be under development or may have been moved to different locations.
