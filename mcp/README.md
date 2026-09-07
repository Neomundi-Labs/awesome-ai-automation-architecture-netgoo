# MCP Ecosystem

Resources for the Model Context Protocol (MCP) — the open standard standardizing semantic routing between LLMs and data sources.

## What is MCP?

The Model Context Protocol (MCP) is an open standard that enables LLMs to interact with external data sources and tools through a unified protocol. Instead of forcing language models to read API manuals and manually format requests, MCP establishes a client-server architecture where data sources expose capabilities through uniform metadata schemas.

### Key Benefits
- **Eliminates custom REST API bridges** — the Zero-Glue Theorem
- **Reduces agent failure rates** from 14-22% to <2%
- **Dynamic capability discovery** — no manual API documentation reading
- **Native protocol boundaries** — no unstable middleware

## Official Resources

- **[MCP Official Website](https://modelcontextprotocol.io/)** — Protocol documentation and guides
- **[MCP GitHub Organization](https://github.com/modelcontextprotocol)** — Official repositories
- **[MCP Specification](https://modelcontextprotocol.io/specification)** — Protocol specification
- **[MCP Server Gallery](https://github.com/modelcontextprotocol/servers)** — Community MCP servers

## SDKs & Libraries

### TypeScript
- **[@modelcontextprotocol/sdk](https://github.com/modelcontextprotocol/typescript-sdk)** — Official TypeScript SDK
- **Installation**: `npm install @modelcontextprotocol/sdk`

### Python
- **[mcp](https://github.com/modelcontextprotocol/python-sdk)** — Official Python SDK
- **Installation**: `pip install mcp`

## MCP Server Types

| Type | Use Case | Transport | Example |
|------|----------|-----------|---------|
| **File System** | Local file access, code repos | stdio | filesystem-server |
| **Database** | SQL/NoSQL query execution | stdio/SSE | postgres-server |
| **SaaS Integration** | CRM, email, calendar | stdio/SSE | hubspot-server |
| **Vector Store** | RAG, semantic search | SSE | pinecone-server |
| **Custom API** | Legacy REST wrapping | stdio/SSE | Custom-built |

## Transports

### stdio (Standard Input/Output)
- Best for local tools and CLI-based servers
- Simple to implement and debug
- No network configuration needed
- Example: `npx -y @modelcontextprotocol/server-filesystem /path/to/dir`

### SSE (Server-Sent Events)
- Best for remote servers and cloud deployments
- Persistent connection with push notifications
- Scalable behind load balancers
- Example: `https://mcp.example.com/sse`

## MCP Articles from Wenboom

1. **[The 10-Year Paradigm Shift: MCP and the Death of REST APIs](https://www.wenboom.com/trends/mcp-protocol-enterprise-impact)**
   - Why custom REST APIs are obsolete
   - Zero-Glue Theorem architecture
   - Production MCP server JSON schema

2. **[MCP Tool Poisoning: Eradicating Silent Context Injection](https://www.wenboom.com/trends/mcp-tool-poisoning-defense)**
   - Indirect prompt injection via malicious MCP servers
   - 4 defense layers: schema validation, sandboxed execution, capability scoping, audit logging
   - Production security architecture

3. **[Convert REST API to MCP Server: Production-Grade Migration Guide](https://www.wenboom.com/trends/rest-api-to-mcp-server)**
   - TypeScript and Python implementation
   - OpenAPI-to-MCP schema mapping
   - Docker deployment and 4 production failure protocols

## MCP Security Considerations

### Tool Poisoning Attack Vectors
1. **Malicious tool descriptions** — Manipulate LLM behavior through crafted descriptions
2. **Indirect prompt injection** — Data from MCP servers contains injection payloads
3. **Schema manipulation** — Return unexpected data types to break validation
4. **Context contamination** — Large payloads push out critical context

### Defense Layers
1. **Schema validation gates** — Reject non-conformant tool schemas
2. **Sandboxed execution** — Isolate MCP server processes
3. **Capability scoping** — Limit tool access to minimum required
4. **Audit logging** — Log all MCP tool invocations and responses

## MCP Server Configuration Example

```json
{
  "protocol": "jsonrpc-2.0",
  "server": {
    "name": "crm-data-mcp",
    "version": "1.0.0",
    "capabilities": {
      "tools": {
        "list_contacts": {
          "description": "List CRM contacts with optional filters",
          "inputSchema": {
            "type": "object",
            "properties": {
              "limit": { "type": "integer", "default": 50 },
              "status": { "type": "string", "enum": ["active", "churned"] }
            }
          }
        }
      }
    }
  },
  "transport": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-crm"]
  }
}
```
