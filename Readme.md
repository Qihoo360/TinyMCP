# TinyMCP 🧩

## 📖 What is TinyMCP?
TinyMCP is a lightweight C++ SDK for implementing the MCP Server.

## 🤔 What is MCP?
MCP is an open protocol that standardizes how applications provide context to LLMs. Think of MCP like a USB-C port for AI applications. Just as USB-C provides a standardized way to connect your devices to various peripherals and accessories, MCP provides a standardized way to connect AI models to different data sources and tools.
> 🔗 [Reference for details](https://modelcontextprotocol.io/introduction)

## 💻 TinyMCP supported system platforms
* Windows
* Linux
* MacOS
* Android
* Other platforms that support standart c++...

## 🚀 Usage Guide
Please check the [wiki](https://github.com/Qihoo360/TinyMCP/wiki) for more information.

## 📦 Dependencies
* [jsoncpp 1.9.5](https://github.com/open-source-parsers/jsoncpp/tree/1.9.5)
* [cpp-httplib v0.44.0](https://github.com/yhirose/cpp-httplib/tree/v0.44.0)

## 📌 MCP protocol version

| Version | Transports | Session model |
| --- | --- | --- |
| [2024-11-05](https://modelcontextprotocol.io/specification/2024-11-05/index) | stdio, HTTP+SSE | Handshake with a session state machine |
| [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/index) | stdio only | Stateless, per-request `_meta` |

`2026-07-28` is served over stdio only; the streamable HTTP transport is not implemented in this release. The legacy HTTP+SSE transport keeps working unchanged for 2024-11-05 clients, so existing clients see no behavioral change.

### Selecting protocol versions
Declare the revisions your server serves through `CMCPServer`; the SDK builds the internal profile table from that declaration, so registry and profile types never appear in application code.

```cpp
// Serve both eras over stdio. Modern support is opt-in, so the declaration is
// required for 2026-07-28 even though 2024-11-05 works by default.
server.SetSupportedProtocolVersions({
    MCP::PROTOCOL_VER_2024_11_05,
    MCP::PROTOCOL_VER_2026_07_28,
});

// Handshake era only (the default when this call is omitted).
server.SetSupportedProtocolVersions({ MCP::PROTOCOL_VER_2024_11_05 });
```

Call it before `Start()`. Unknown revisions, and declaring `2026-07-28` on a handshake-only transport such as HTTP+SSE, are rejected with `ERRNO_INVALID_PARAMS`.

### What 2026-07-28 adds

* **Per-request `_meta`**: stateless requests carry `protocolVersion`, `clientCapabilities`, and optional client information in `params._meta`. No defaults are filled in when a required field is missing.
* **Discovery**: `server/discover` reports the supported versions and capabilities; `serverInfo` lives in the result `_meta`.
* **Subscriptions**: `subscriptions/listen` replaces `resources/subscribe`, `resources/unsubscribe`, and the HTTP GET stream.
* **Caching**: cacheable list/read results carry `ttlMs` and `cacheScope`; defaults are `ttlMs = 0` and `cacheScope = "private"`, overridden by `SetServerCacheOptions`.
* **MRTR**: a tool can answer with `resultType: "input_required"` and an opaque `requestState`; the client retries with `inputResponses`. Applications call `NotifyInputRequired` or `NotifyMissingClientCapability`.
* **Richer results**: `structuredContent`, output schemas, titles, icons, annotations, and `audio`, `resource_link`, `tool_use`, and `tool_result` content.
* **Extensions**: MCP Apps (`io.modelcontextprotocol/ui`) is opt-in through `RegisterServerAppsCapabilities()` or the one-stop `RegisterServerApp()`.
* **Deprecated features**: `logging` uses request-level `_meta.logLevel`; `roots` and `sampling` are expressed through MRTR.

### Extensions and MCP Apps
MCP Apps is supported only on `2026-07-28` and is off by default. `RegisterServerApp()` advertises `io.modelcontextprotocol/ui`, registers the tool and its `ui://` resource, binds the tool task, and serves the HTML through a built-in `resources/read` task. `RegisterServerAppFromFile()` reads the HTML from a local file instead. Legacy sessions never emit `Tool._meta.ui`, `Resource._meta.ui`, or `text/html;profile=mcp-app` content, and never declare the extension in `initialize`.

## 🗂️ Code structure brief
| directory | brief |
| --- | --- |
| Public | SDK public directory, used to store global type definitions, global constant resources, helper classes, etc. |
| Internal | Internal protocol version registry, feature gates, and accessors shared by the SDK; not part of the public API. |
| Message | Definition and implementation of the basic data structures of the MCP protocol, mainly including the implementation of protocol data such as standard requests, responses, and notifications that follow the JSON-RPC 2.0 protocol. |
| Session | Definition and implementation of MCP protocol interaction sessions, mainly including the implementation of stateful sessions based on the C/S architecture and the maintenance of the complete MCP session lifecycle (initialization phase, running phase, and closing phase). |
| Transport | Definition of data transmission channels between various endpoints based on the C/S architecture, including an implementation scheme for the default standard stdio transmission channel and an optional SEE transmission channel. |
| Task | Definition and implementation of various MCP tasks, such as the three - way handshake and capability negotiation task during the initialization phase, and the processing tasks for major requests like Prompts, Resources, Tools, etc. Time - consuming tasks are executed asynchronously, while ordinary tasks are executed synchronously. |
| Entity | Definition of various protocol entity classes for MCP, mainly including the base class of the Server following the Singleton pattern. |

## ✅ Feature support brief
> 🎉 All features defined by the [MCP 2024-11-05 specification](https://modelcontextprotocol.io/specification/2024-11-05/index) are fully implemented.

| Feature | Remarks | Essential Features | Supported or not |
| --- | --- | --- | --- |
| Base Protocol | Core JSON-RPC message types | Yes | Yes |
| Lifecycle Management | Connection initialization, capability negotiation, and session control | Yes | Yes |
| Transports | stdio | Yes | Yes |
| Cancellation | Cancellation of in-progress requests through notification messages. | Yes | Yes |
| Progress | Progress tracking for long-running operations through notification messages. | Yes | Yes |
| Tools | Tools enable models to interact with external systems, such as querying databases, calling APIs, or performing computations. | Yes | Yes |
| Resources | Resources allow servers to share data that provides context to language models, such as files, database schemas, or application-specific information. | Yes | Yes |
| Transports | HTTP with Server-Sent Events (SSE) | No | Yes |
| Pagination | Pagination allows servers to yield results in smaller chunks rather than all at once. | No | Yes |
| Ping | Ping mechanism that allows either party to verify that their counterpart is still responsive and the connection is alive. | No | Yes |
| Custom Notifications | JSON-RPC 2.0 notifications that are sent by an MCP Server or Client using custom method names, intended for transmitting arbitrary business data. | No | Yes |
| Prompts | Prompts allow servers to provide structured messages and instructions for interacting with language models. | No | Yes |
| Completion | A standardized way for servers to offer argument autocompletion suggestions for prompts and resource URIs. | No | Yes |
| Logging | A standardized way for servers to send structured log messages to clients. | No | Yes |

### MCP 2026-07-28
The table below lists the `2026-07-28` features implemented by this release. The modern era is stdio only; the streamable HTTP transport, the Tasks extension, and authorization flows are not part of this SDK.

| Feature | Remarks | Essential Features | Supported or not |
| --- | --- | --- | --- |
| Base Protocol | Core JSON-RPC message types, stateless requests, and per-request capability metadata | Yes | Yes |
| Transports | stdio | Yes | Yes |
| Cancellation | Cancellation of in-progress requests through notification messages. | Yes | Yes |
| Progress | Progress tracking for long-running operations through notification messages. | Yes | Yes |
| Tools | Tools enable models to interact with external systems, including structured output and tool annotations. | Yes | Yes |
| Resources | Resources allow servers to share data that provides context to language models. | Yes | Yes |
| Prompts | Prompts allow servers to provide structured messages and instructions for interacting with language models. | No | Yes |
| Elicitation | Server-initiated requests for user input, carried by MRTR `inputRequests`. | No | Yes |
| Completion | A standardized way for servers to offer argument autocompletion suggestions for prompts and resource URIs. | No | Yes |
| Pagination | Pagination allows servers to yield results in smaller chunks rather than all at once. | No | Yes |
| Discovery | `server/discover` reports the supported versions and capabilities. | No | Yes |
| Subscriptions | `subscriptions/listen` replaces resource subscribe/unsubscribe and the HTTP GET stream. | No | Yes |
| Caching | `ttlMs` and `cacheScope` on cacheable results. | No | Yes |
| MRTR | `input_required` results and `inputResponses` retries. | No | Yes |
| Logging | Request-level `_meta.logLevel` controls `notifications/message`. | No | Yes |
| Extensions | MCP Apps (`io.modelcontextprotocol/ui`). | No | Yes |
| Deprecated features | `roots` and `sampling` are expressed through MRTR. | No | Yes |

## 📄 LICENSE
TinyMCP is licensed under the MIT License - see the LICENSE file for details.
