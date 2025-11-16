# OpenRouter Responses API Beta | OpenRouter | Documentation

**Source:** https://openrouter.ai/docs/api-reference/responses-api

---

Overview
Quickstart
FAQ
Principles
Models
Enterprise
Features
Privacy and Logging
Zero Data Retention (ZDR)
Model Routing
Provider Routing
Exacto Variant
Latency and Performance
Presets
Prompt Caching
Structured Outputs
Tool Calling
Multimodal
Message Transforms
Uptime Optimization
Web Search
Zero Completion Insurance
Provisioning API Keys
App Attribution
API Reference
Overview
Streaming
Embeddings
Limits
Authentication
Parameters
Errors
Responses API
beta.responses
Analytics
Credits
Embeddings
Generations
Models
Endpoints
Parameters
Providers
API Keys
O Auth
Chat
Completions
SDK Reference (BETA)
Python SDK
TypeScript SDK
Use Cases
BYOK
Crypto API
OAuth PKCE
MCP Servers
Organization Management
For Providers
Reasoning Tokens
Usage Accounting
User Tracking
Community
Frameworks and Integrations Overview
Effect AI SDK
Arize
LangChain
LiveKit
Langfuse
Mastra
OpenAI SDK
PydanticAI
Vercel AI SDK
Xcode
Zapier
Discord
Light
On this page
Base URL
Authentication
Core Features
Basic Usage
Reasoning
Tool Calling
Web Search
Error Handling
Rate Limits
API Reference
Responses API
Responses API Beta
Copy page
OpenAI-compatible Responses API (Beta)
Beta API
This API is in
beta stage
and may have breaking changes. Use with caution in production environments.
Stateless Only
This API is
stateless
- each request is independent and no conversation state is persisted between requests. You must include the full conversation history in each request.
OpenRouter’s Responses API Beta provides OpenAI-compatible access to multiple AI models through a unified interface, designed to be a drop-in replacement for OpenAI’s Responses API. This stateless API offers enhanced capabilities including reasoning, tool calling, and web search integration, with each request being independent and no server-side state persisted.
Base URL
https://openrouter.ai/api/v1/responses
Authentication
All requests require authentication using your OpenRouter API key:
TypeScript
Python
cURL
1
const response = await fetch('https://openrouter.ai/api/v1/responses', {
2
method: 'POST',
3
headers: {
4
'Authorization': 'Bearer YOUR_OPENROUTER_API_KEY',
5
'Content-Type': 'application/json',
6
},
7
body: JSON.stringify({
8
model: 'openai/o4-mini',
9
input: 'Hello, world!',
10
}),
11
});
Core Features
Basic Usage
Learn the fundamentals of making requests with simple text input and handling responses.
Reasoning
Access advanced reasoning capabilities with configurable effort levels and encrypted reasoning chains.
Tool Calling
Integrate function calling with support for parallel execution and complex tool interactions.
Web Search
Enable web search capabilities with real-time information retrieval and citation annotations.
Error Handling
The API returns structured error responses:
1
{
2
"error": {
3
"code": "invalid_prompt",
4
"message": "Missing required parameter: 'model'."
5
},
6
"metadata": null
7
}
For comprehensive error handling guidance, see
Error Handling
.
Rate Limits
Standard OpenRouter rate limits apply. See
API Limits
for details.
Was this page helpful?
Yes
No
Previous
Basic Usage
Getting started with the Responses API Beta
Next
Build with