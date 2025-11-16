# Create a response | OpenRouter | Documentation

**Source:** https://openrouter.ai/docs/api-reference/beta-responses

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
API Reference
beta.responses
Create a response
Copy page
POST
https://openrouter.ai/api/v1
/
responses
POST
/api/v1
/
responses
Python
1
import requests
2
3
url = "https://openrouter.ai/api/v1/responses"
4
5
payload = {
6
"input": [
7
{
8
"type": "message",
9
"role": "user",
10
"content": "Hello, how are you?"
11
}
12
],
13
"tools": [
14
{
15
"type": "function",
16
"name": "get_current_weather",
17
"description": "Get the current weather in a given location",
18
"parameters": {
19
"type": "object",
20
"properties": { "location": { "type": "string" } }
21
}
22
}
23
],
24
"model": "anthropic/claude-4.5-sonnet-20250929",
25
"temperature": 0.7,
26
"top_p": 0.9
27
}
28
headers = {
29
"Authorization": "Bearer <token>",
30
"Content-Type": "application/json"
31
}
32
33
response = requests.post(url, json=payload, headers=headers)
34
35
print(response.json())
Try it
200
Successful
1
{
2
"created_at": 1704067200,
3
"error": {},
4
"id": "resp-abc123",
5
"incomplete_details": {},
6
"instructions": {},
7
"metadata": {},
8
"model": "gpt-4",
9
"object": "response",
10
"parallel_tool_calls": true,
11
"temperature": {},
12
"tool_choice": "auto",
13
"tools": [],
14
"top_p": {},
15
"max_output_tokens": {},
16
"output": [
17
{
18
"id": "msg-abc123",
19
"role": "assistant",
20
"type": "message",
21
"status": "completed",
22
"content": [
23
{
24
"type": "output_text",
25
"text": "Hello! How can I help you today?",
26
"annotations": []
27
}
28
]
29
}
30
],
31
"status": "completed",
32
"usage": {
33
"input_tokens": 10,
34
"input_tokens_details": {
35
"cached_tokens": 0
36
},
37
"output_tokens": 25,
38
"output_tokens_details": {
39
"reasoning_tokens": 0
40
},
41
"total_tokens": 35
42
}
43
}
Creates a streaming or non-streaming response using OpenResponses API format
Authentication
Authorization
Bearer
API key as bearer token in Authorization header
Request
This endpoint expects an object.
input
string or list of objects
Optional
Input for a response request - can be a string or array of items
Show 2 variants
instructions
string or null
Optional
metadata
map from strings to strings
Optional
Metadata key-value pairs for the request. Keys must be ≤64 characters and cannot contain brackets. Values must be ≤512 characters. Maximum 16 pairs allowed.
tools
list of maps from strings to any or objects
Optional
Show 5 variants
tool_choice
enum or object
Optional
Show 5 variants
parallel_tool_calls
boolean or null
Optional
model
string
Optional
models
list of strings
Optional
text
object
Optional
Text output configuration including format and verbosity
Show 2 properties
reasoning
object
Optional
Configuration for reasoning mode in the response
Show 4 properties
max_output_tokens
double or null
Optional
temperature
double or null
Optional
0-2
top_p
double or null
Optional
>=0
top_k
double
Optional
prompt_cache_key
string or null
Optional
previous_response_id
string or null
Optional
prompt
object
Optional
Show 2 properties
include
list of enums or null
Optional
Allowed values
:
file_search_call.results
message.input_image.image_url
computer_call_output.output.image_url
reasoning.encrypted_content
code_interpreter_call.outputs
background
boolean or null
Optional
safety_identifier
string or null
Optional
store
boolean or null
Optional
service_tier
object
Optional
truncation
object
Optional
stream
boolean
Optional
Defaults to
false
provider
object or null
Optional
When multiple model providers are available, optionally indicate your routing preference.
Show 11 properties
plugins
list of objects
Optional
Plugins you want to enable for this request, including their settings.
Show 3 variants
user
string
Optional
<=128 characters
A unique identifier representing your end-user, which helps distinguish between different users of your app. This allows your app to identify specific users in case of abuse reports, preventing your entire app from being affected by the actions of individual users. Maximum of 128 characters.
Response
Successful response
created_at
double
error
object
Error information returned from the API
Show 2 properties
id
string
incomplete_details
object
Show 1 properties
instructions
string or list of objects or any
Show 3 variants
metadata
map from strings to strings
Metadata key-value pairs for the request. Keys must be ≤64 characters and cannot contain brackets. Values must be ≤512 characters. Maximum 16 pairs allowed.
model
string
object
enum
Allowed values
:
response
parallel_tool_calls
boolean
temperature
double or null
tool_choice
enum or object
Show 5 variants
tools
list of maps from strings to any or objects
Show 5 variants
top_p
double or null
background
boolean or null
max_output_tokens
double or null
max_tool_calls
double or null
output
list of objects
or null
Show 6 variants
output_text
string
or null
previous_response_id
string or null
prompt
object
or null
Show 2 properties
prompt_cache_key
string or null
reasoning
object
or null
Show 2 properties
safety_identifier
string or null
service_tier
enum
or null
Allowed values
:
auto
default
flex
priority
scale
status
enum
or null
Show 6 enum values
store
boolean
or null
text
object
or null
Text output configuration including format and verbosity
Show 2 properties
top_logprobs
double
or null
truncation
enum
or null
Allowed values
:
auto
disabled
usage
object
or null
Token usage information for the response
Show 8 properties
user
string or null
Errors
400
Bad Request Error
401
Unauthorized Error
402
Payment Required Error
404
Not Found Error
408
Request Timeout Error
413
Content Too Large Error
422
Unprocessable Entity Error
429
Too Many Requests Error
500
Internal Server Error
502
Bad Gateway Error
503
Service Unavailable Error
Was this page helpful?
Yes
No
Previous
Get user activity grouped by endpoint
Next
Build with