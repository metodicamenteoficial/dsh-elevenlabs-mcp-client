# DSH × ElevenLabs MCP — OAuth client metadata

Public OAuth Client ID Metadata Document (CIMD) used by a local installation of
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) to connect to
ElevenLabs' hosted MCP server at `https://api.elevenlabs.io/v1/mcp`.

ElevenLabs' authorization server supports CIMD but not Dynamic Client
Registration. This document is the public client identity (`client_id`) for
that local DSH instance; it contains no secrets, tokens or user data. Only
loopback redirect URIs on the two local DSH web-server ports are registered.

Metadata: [`oauth/mcp-client.json`](oauth/mcp-client.json)

Served through jsDelivr for an `application/json` response:

`https://cdn.jsdelivr.net/gh/metodicamenteoficial/dsh-elevenlabs-mcp-client@main/oauth/mcp-client.json`
