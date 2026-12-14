# AG-UI Elixir SDK

[![CI](https://github.com/peguesj/ag_ui_ex/actions/workflows/ci.yml/badge.svg)](https://github.com/peguesj/ag_ui_ex/actions/workflows/ci.yml)
[![Hex.pm](https://img.shields.io/hexpm/v/ag_ui_ex.svg)](https://hex.pm/packages/ag_ui_ex)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Elixir SDK for the [AG-UI (Agent-User Interaction)](https://github.com/ag-ui-protocol/ag-ui) protocol. Provides typed event structs, SSE/Channel transports, middleware pipeline, state management with JSON Patch (RFC 6902), and an HTTP client for consuming AG-UI event streams.

## Features

- **30+ typed event structs** -- Elixir structs for run, message, tool, activity, reasoning and state events
- **SSE transport** -- Plug-based Server-Sent Events for streaming events to clients
- **Channel transport** -- Phoenix Channel macros for WebSocket-based event streaming
- **Middleware pipeline** -- Composable event processing with built-in middleware
- **State management** -- GenServer with snapshots and JSON Patch deltas
- **HTTP client** -- GenServer for consuming AG-UI event streams over SSE
- **Encoder** -- SSE and JSON encoding/decoding with camelCase/snake_case conversion

## Installation

For the published package, add `ag_ui_ex` to your dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:ag_ui_ex, "~> 0.1.0"}
  ]
end
```

Run `mix deps.get`. The examples below describe this source checkout. For the API in a Hex release, select that version on [HexDocs](https://hexdocs.pm/ag_ui_ex).

## Quick Start

### Emit a text message

Start the run, open a message, emit its content, then close the message and the run. All three message events use the same message ID.

```elixir
alias AgUi.Core.Events
alias AgUi.Encoder.EventEncoder

events = [
  %Events.RunStarted{thread_id: "t1", run_id: "r1"},
  %Events.TextMessageStart{message_id: "m1", role: "assistant"},
  %Events.TextMessageContent{message_id: "m1", delta: "Hello!"},
  %Events.TextMessageEnd{message_id: "m1"},
  %Events.RunFinished{thread_id: "t1", run_id: "r1"}
]

sse_data = Enum.map_join(events, &EventEncoder.encode/1)
```

`encode/1` returns a framed SSE binary. For plain JSON, use `encode_json/1`. `decode_json/1` returns `{:ok, map}` or `{:error, reason}`; its top-level protocol keys are snake_case strings. Application keys inside state, tool arguments, results and custom payloads keep their spelling.

### SSE transport (Plug)

In a Phoenix router, send GET requests to the configured Plug. The application supplies a running PubSub server. Authorize access to the topic in the host application.

```elixir
# Inside MyAppWeb.Router
get "/ag-ui/events", AgUi.Transport.SSE, pubsub: MyApp.PubSub, topic: "ag_ui:events"
```

Publish the events from the example above to that same topic:

```elixir
Enum.each(events, fn event ->
  :ok = AgUi.Transport.SSE.broadcast(MyApp.PubSub, "ag_ui:events", event)
end)
```

### Channel transport (Phoenix)

Define a concrete channel, then register it in your socket:

```elixir
defmodule MyAppWeb.AgentChannel do
  use AgUi.Transport.Channel
end
```

In your existing Phoenix socket module:

```elixir
channel "ag_ui:*", MyAppWeb.AgentChannel
```

For a client joined to `"ag_ui:thread:t1"`, publish that thread's events to the exact topic with `AgUi.Transport.SSE.broadcast(MyApp.PubSub, "ag_ui:thread:t1", event)`. Message content does not need to carry a thread ID. The host controls which sockets may join each topic.

### State management

```elixir
alias AgUi.State.Manager

{:ok, manager} = Manager.start_link()
{:ok, _snapshot} = Manager.set(manager, %{"status" => "running", "progress" => 0})
{:ok, _delta} = Manager.patch(manager, [%{"op" => "replace", "path" => "/progress", "value" => 75}])
%{"status" => "running", "progress" => 75} = Manager.get(manager)
```

### Middleware pipeline

```elixir
alias AgUi.Core.Events.RunStarted
alias AgUi.Middleware.Pipeline

pipeline =
  Pipeline.new()
  |> Pipeline.add(:timestamp, &Pipeline.add_timestamp/1)
  |> Pipeline.add(:validate, &Pipeline.validate_type/1)

{:ok, event} = Pipeline.run(pipeline, %RunStarted{thread_id: "t1", run_id: "r1"})
```

### HTTP client

Use `connect_and_stream/3` when a callback must observe every event through the first `RUN_FINISHED` or `RUN_ERROR` from a fast response. Events after that terminal event are not delivered to the callback. Subscribe separately only when the caller also consumes an independent copy as public mailbox messages. With no `:run_input`, the client opens a GET request. Events are decoded maps with string keys.

```elixir
alias AgUi.Client.HttpAgent

{:ok, client} = HttpAgent.start_link(url: "http://localhost:4000/ag-ui/events")
result = HttpAgent.connect_and_stream(client, fn event -> IO.inspect(event["type"]) end, 5_000)

:ok = HttpAgent.disconnect(client)
```

`connect_and_stream/3` registers the callback before opening the request. `stream/3` attaches a callback to an already active request. Both return `:ok` after `RUN_FINISHED` or `RUN_ERROR`, and `{:error, reason}` on timeout or transport failure. HTTPS verifies both the certificate chain and hostname against the operating system trust store. Redirects are not followed automatically. The client limits each SSE frame to 1 MiB by default and returns `{:error, :sse_frame_too_large}` when that bound is exceeded; pass `max_sse_frame_bytes: bytes` to choose a smaller positive limit.

To POST a run, pass a `:run_input` when starting the client. All of the following fields are required:

```elixir
%AgUi.Core.Types.RunAgentInput{
  thread_id: "t1", run_id: "r1", state: %{}, messages: [],
  tools: [], context: [], forwarded_props: %{}
}
```

## Event Types

| Category | Events |
|:---------|:-------|
| Lifecycle | `RunStarted`, `RunFinished`, `RunError` |
| Progress | `StepStarted`, `StepFinished` |
| Text | `TextMessageStart`, `TextMessageContent`, `TextMessageEnd`, `TextMessageChunk` |
| Thinking | `ThinkingTextMessageStart`, `ThinkingTextMessageContent`, `ThinkingTextMessageEnd`, `ThinkingStart`, `ThinkingEnd` |
| Tools | `ToolCallStart`, `ToolCallArgs`, `ToolCallEnd`, `ToolCallChunk`, `ToolCallResult` |
| State | `StateSnapshot`, `StateDelta` |
| Messages | `MessagesSnapshot` |
| Activity | `ActivitySnapshot`, `ActivityDelta` |
| Reasoning | `ReasoningStart`, `ReasoningMessageStart`, `ReasoningMessageContent`, `ReasoningMessageEnd`, `ReasoningMessageChunk`, `ReasoningEnd` |
| Other | `ReasoningEncryptedValue`, `Raw`, `Custom` |

## Protocol Reference

This SDK implements the [AG-UI protocol specification](https://github.com/ag-ui-protocol/ag-ui). The protocol defines a standardized, event-based communication layer between AI agents and user interfaces.

## Contributing

Contributions are welcome. Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License. See [LICENSE](LICENSE) for details.

Copyright (c) 2026 Jeremiah Pegues
