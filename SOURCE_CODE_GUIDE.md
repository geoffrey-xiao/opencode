# OpenCode source code learning guide

This guide describes the repository as it exists now. Its focus is the shipped CLI/server path, the V2 runtime being composed into that host, and the shortest reading order for understanding one prompt end to end.

## 1. The mental model

OpenCode is a Bun/TypeScript monorepo with several product surfaces over one coding-agent runtime:

- a terminal UI;
- a non-interactive CLI;
- an HTTP server;
- a SolidJS web application;
- an Electron desktop shell;
- generated Promise and Effect clients;
- an embedded, in-process SDK.

The most important architectural fact is that two generations coexist:

1. **The shipping host and compatibility surface** live mainly in [`packages/opencode`](packages/opencode). `bun dev` starts this package. It still contains V1 session, provider, plugin, tool, and route modules.
2. **The V2 domain and public API stack** is split across [`packages/schema`](packages/schema), [`packages/core`](packages/core), [`packages/protocol`](packages/protocol), [`packages/server`](packages/server), [`packages/client`](packages/client), and [`packages/sdk-next`](packages/sdk-next). The shipping host mounts these V2 services and routes alongside the older surface.

Do not treat `packages/opencode` and `packages/core` as duplicate packages with interchangeable APIs. The former is the executable integration host and still owns substantial V1 behavior; the latter is the Effect-native V2 domain runtime.

```mermaid
flowchart LR
  User[User] --> Surface{Product surface}
  Surface --> TUI[Terminal UI]
  Surface --> Run[opencode run]
  Surface --> Web[Web app]
  Surface --> Desktop[Desktop app]
  Surface --> Remote[HTTP client]

  TUI --> Host[packages/opencode host]
  Run --> Host
  Web --> API[HTTP API]
  Desktop --> Web
  Remote --> API
  Host --> API

  API --> Legacy[V1 services in packages/opencode]
  API --> V2[V2 server handlers]
  V2 --> Core[packages/core]
  Core --> LLM[packages/llm]
  Core --> Tools[Tool registry and tools]
  Core --> DB[(SQLite durable state)]
```

## 2. Repository map

### Runtime and contract packages

| Package                                  | Responsibility                                                                                                         | Read it when you want to understand                                         |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [`packages/opencode`](packages/opencode) | Shipped `opencode` executable, integration server, compatibility/V1 runtime, command implementations, worker bootstrap | What `bun dev` actually starts; how old and new stacks are mounted together |
| [`packages/schema`](packages/schema)     | Lightweight public domain schemas, IDs, events, prompts, messages, and errors                                          | Data vocabulary and serialization boundaries                                |
| [`packages/core`](packages/core)         | V2 domain behavior, persistence, session execution, tools, permissions, projects, plugins, locations                   | Durable agent behavior and business rules                                   |
| [`packages/llm`](packages/llm)           | Provider-neutral LLM request, message, stream, and protocol adapters                                                   | How model requests and streamed provider events are represented             |
| [`packages/protocol`](packages/protocol) | Effect `HttpApi` groups, endpoints, middleware placement, and transport errors                                         | The authoritative public HTTP contract                                      |
| [`packages/server`](packages/server)     | Concrete V2 middleware, handlers, service layers, and router construction                                              | How HTTP requests call Core services                                        |
| [`packages/client`](packages/client)     | Generated Promise client at the root export and Effect client at `/effect`                                             | Network consumers and generated API shape                                   |
| [`packages/sdk-next`](packages/sdk-next) | Scoped embedded host using the same router through an in-memory `HttpClient`                                           | In-process use without opening a listener                                   |
| [`packages/sdk/js`](packages/sdk/js)     | Legacy generated JavaScript SDK used by current consumers such as the TUI                                              | Compatibility SDK and existing `@opencode-ai/sdk/v2` consumers              |

### Presentation packages

| Package                                      | Responsibility                                                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| [`packages/tui`](packages/tui)               | Current OpenTUI/Solid terminal components, routes, contexts, synchronization, prompts, and themes |
| [`packages/app`](packages/app)               | Shared SolidJS browser application and session UI                                                 |
| [`packages/desktop`](packages/desktop)       | Electron process and packaging around `packages/app`                                              |
| [`packages/ui`](packages/ui)                 | Reusable UI components and styling                                                                |
| [`packages/session-ui`](packages/session-ui) | Shared session rendering components                                                               |
| [`packages/storybook`](packages/storybook)   | Isolated UI component development                                                                 |

### Supporting packages

- [`packages/httpapi-codegen`](packages/httpapi-codegen): compiles the `HttpApi` contract into client source.
- [`packages/effect-drizzle-sqlite`](packages/effect-drizzle-sqlite) and [`packages/effect-sqlite-node`](packages/effect-sqlite-node): Effect/SQLite integration.
- [`packages/http-recorder`](packages/http-recorder): deterministic HTTP record/replay support.
- [`packages/codemode`](packages/codemode): Effect-native confined execution over schema-described tools.
- [`packages/plugin`](packages/plugin): public plugin package; currently depends on the legacy SDK.
- [`packages/cli`](packages/cli): a separate Effect-native CLI implementation. It is not the root `bun dev` entrypoint; that entrypoint is `packages/opencode/src/index.ts`.
- `packages/console`, `packages/stats`, `packages/enterprise`, `packages/web`, `infra`, and `sst.config.ts`: hosted product, telemetry/site, and infrastructure concerns. Learn these after the local agent runtime.

## 3. Dependency direction

For the V2 public stack, preserve this direction:

```mermaid
flowchart LR
  Schema[Schema] --> Core[Core]
  Schema --> Protocol[Protocol]
  Protocol --> Server[Server]
  Core --> Server
  Schema --> Client[Client]
  Protocol --> Client
  Client --> SDKNext[sdk-next]
  Core --> SDKNext
  Server --> SDKNext

  LLM[LLM] --> Core

  classDef leaf fill:#e8f5e9,stroke:#2e7d32
  class Schema leaf
```

Interpret each arrow as “may be a runtime dependency of.” Important constraints:

- Schema is the lightest leaf and must not pull in databases, providers, watchers, or server code.
- Protocol owns endpoint structure and middleware placement but not Core service implementations.
- Server adapts transport to domain services and may depend on both Protocol and Core.
- Client runtime code may depend on Schema and Protocol, never Core or Server.
- `sdk-next` is the composition root that may depend on Client, Core, and Server.
- The root Promise client stays free of an Effect runtime dependency; `@opencode-ai/client/effect` is the Effect-native projection.

The concrete workspace dependency declarations are in each package's `package.json`. The policy is also recorded in [`AGENTS.md`](AGENTS.md) and the client contract rationale in [`CONTEXT.md`](CONTEXT.md#client-contract-architecture).

## 4. What starts when you run `bun dev`

The root script executes:

```text
bun run --cwd packages/opencode --conditions=browser src/index.ts
```

Source: [`package.json`](package.json) and [`packages/opencode/src/index.ts`](packages/opencode/src/index.ts).

The startup path is:

```mermaid
sequenceDiagram
  participant Shell
  participant Index as opencode/src/index.ts
  participant Command as TuiThreadCommand
  participant Worker as cli/tui/worker.ts
  participant Server as opencode server
  participant TUI as packages/tui

  Shell->>Index: bun dev [directory]
  Index->>Index: configure yargs and global options
  Index->>Command: select default $0 command
  Command->>Command: resolve directory and read config
  Command->>Worker: start Bun Worker
  Worker->>Server: expose in-process fetch via Server.Default
  Command->>TUI: run with internal URL, fetch, and event adapter
  TUI->>Worker: HTTP calls over RPC-backed fetch
  Worker->>Server: route request without a TCP listener
  Server-->>TUI: response and forwarded global events
```

Key files, in order:

1. [`package.json`](package.json): root development scripts and workspace declarations.
2. [`packages/opencode/src/index.ts`](packages/opencode/src/index.ts): yargs command registration and process-level error handling.
3. [`packages/opencode/src/cli/cmd/tui.ts`](packages/opencode/src/cli/cmd/tui.ts): default command, directory resolution, worker lifecycle, transport selection, and TUI launch.
4. [`packages/opencode/src/cli/tui/worker.ts`](packages/opencode/src/cli/tui/worker.ts): RPC bridge, in-process fetch, optional network listener, events, reload, and shutdown.
5. [`packages/opencode/src/server/server.ts`](packages/opencode/src/server/server.ts): listener and web-handler composition.
6. [`packages/opencode/src/server/routes/instance/httpapi/server.ts`](packages/opencode/src/server/routes/instance/httpapi/server.ts): combined V1/V2 route tree and service graph.
7. [`packages/tui/src/app.tsx`](packages/tui/src/app.tsx) and [`packages/tui/src/context/sdk.tsx`](packages/tui/src/context/sdk.tsx): terminal application and API synchronization.

### Other command paths

- `bun dev serve`: [`packages/opencode/src/cli/cmd/serve.ts`](packages/opencode/src/cli/cmd/serve.ts) dynamically loads the server and opens a listener.
- `bun dev run ...`: [`packages/opencode/src/cli/cmd/run.ts`](packages/opencode/src/cli/cmd/run.ts) creates or attaches to a server, submits a prompt, streams events, and formats output.
- `bun run --cwd packages/app dev`: starts the browser UI. Begin at [`packages/app/src/entry.tsx`](packages/app/src/entry.tsx), then [`packages/app/src/app.tsx`](packages/app/src/app.tsx).
- `bun run --cwd packages/desktop dev`: starts the Electron wrapper around the app.

## 5. How the shipping server combines V1 and V2

[`packages/opencode/src/server/routes/instance/httpapi/server.ts`](packages/opencode/src/server/routes/instance/httpapi/server.ts) is the best file for understanding the current transition boundary.

It builds and merges:

- root/global routes;
- event SSE routes;
- PTY WebSocket routes;
- existing instance routes and handlers from `packages/opencode`;
- V2 `Api` handlers imported from `packages/server`;
- OpenAPI documentation;
- the embedded web UI fallback.

The same file constructs the large V1 application service graph and provides V2 services including `SessionV2`, `SessionExecutionLocal`, `LocationServiceMap`, and V2 database/event services. This is why reading only `packages/server` does not explain the shipped executable, while reading only `packages/opencode` misses the newer domain architecture.

## 6. V2 HTTP request path

Use a Session endpoint as the canonical contract-to-domain trace:

```mermaid
flowchart LR
  SchemaFile[schema/session and related schemas]
  ProtocolGroup[protocol/groups/session.ts]
  ProtocolApi[protocol/api.ts]
  ServerApi[server/api.ts]
  Handler[server/handlers/session.ts]
  Service[core/session.ts]
  Store[core/session/store.ts]
  DB[(SQLite)]

  SchemaFile --> ProtocolGroup --> ProtocolApi --> ServerApi --> Handler --> Service --> Store --> DB
```

Read these files in order:

1. [`packages/schema/src/session.ts`](packages/schema/src/session.ts), [`session-input.ts`](packages/schema/src/session-input.ts), [`prompt.ts`](packages/schema/src/prompt.ts), and [`session-message.ts`](packages/schema/src/session-message.ts): domain values.
2. [`packages/protocol/src/groups/session.ts`](packages/protocol/src/groups/session.ts): paths, payloads, success values, errors, and streaming declarations.
3. [`packages/protocol/src/api.ts`](packages/protocol/src/api.ts): group assembly and middleware placement.
4. [`packages/server/src/api.ts`](packages/server/src/api.ts): concrete middleware keys supplied to Protocol.
5. [`packages/server/src/handlers/session.ts`](packages/server/src/handlers/session.ts): thin transport adapter and error mapping.
6. [`packages/core/src/session.ts`](packages/core/src/session.ts): Session service behavior.
7. [`packages/core/src/session/store.ts`](packages/core/src/session/store.ts), [`sql.ts`](packages/core/src/session/sql.ts), and [`packages/core/src/database`](packages/core/src/database): persistence.

A useful invariant: handlers decode transport input, call services, and map domain errors; durable rules belong in Core rather than handlers.

## 7. One V2 prompt, end to end

The prompt path separates durable admission from model execution.

```mermaid
sequenceDiagram
  participant Client
  participant Handler as Session HTTP handler
  participant Session as SessionV2.Service
  participant Inbox as SessionInput
  participant Events as EventV2 and SQLite
  participant Exec as SessionExecution
  participant Coord as SessionRunCoordinator
  participant Runner as SessionRunner
  participant Model as LLMClient
  participant Tools as ToolRegistry

  Client->>Handler: session.prompt
  Handler->>Session: prompt(input)
  Session->>Session: verify session and normalize prompt
  Session->>Inbox: admit durable input
  Inbox->>Events: transactionally persist inbox and event state
  Session->>Exec: wake(sessionID), unless resume is false
  Session-->>Client: admitted prompt

  Exec->>Coord: coalesce or start per-session drain
  Coord->>Runner: run(sessionID)
  Runner->>Inbox: promote eligible steer or queue input
  Runner->>Runner: initialize or reconcile system context
  Runner->>Runner: project durable Session history
  Runner->>Model: exactly one stream(request) for this provider turn
  Model-->>Runner: text, reasoning, usage, errors, tool calls
  Runner->>Events: persist streamed assistant events

  opt local tool call
    Runner->>Tools: authorize and execute
    Tools-->>Runner: bounded settlement
    Runner->>Events: persist tool result
    Runner->>Model: next provider turn with reloaded history
  end

  Runner->>Runner: continue steers; run queued input when otherwise idle
```

### Admission

[`packages/core/src/session.ts`](packages/core/src/session.ts) implements `V2Session.prompt`:

- confirms the Session exists;
- resolves the prompt;
- chooses a message ID and `steer`/`queue` delivery mode;
- calls `SessionInput.admit` inside an uninterruptible region;
- accepts an exact retry but rejects conflicting message-ID reuse;
- calls `SessionExecution.wake` unless `resume: false` requests admit-only behavior.

### Process-local execution ownership

[`packages/core/src/session/execution/local.ts`](packages/core/src/session/execution/local.ts) loads the Session, resolves its Location-scoped layer, and delegates to a process-local [`SessionRunCoordinator`](packages/core/src/session/run-coordinator.ts). Same-Session runs join/coalesce; different Sessions can run concurrently. This is process-local coordination, not clustered ownership.

### Provider turns and tools

[`packages/core/src/session/runner/llm.ts`](packages/core/src/session/runner/llm.ts) is the central V2 orchestration file. It:

- promotes durable inbox input according to delivery semantics;
- initializes or reconciles the Context Epoch;
- resolves agent, model, history, and materialized tools;
- performs compaction checks;
- makes one `llm.stream(request)` call per provider turn;
- publishes streamed LLM events durably;
- eagerly settles local tool calls through the Core Tool Registry;
- reloads history for continuation;
- gives steering inputs priority and promotes queued input when the Session would otherwise become idle.

The detailed runtime vocabulary and invariants are in [`CONTEXT.md`](CONTEXT.md). Read its **Language**, **Relationships**, and **Client contract architecture** sections after tracing the code once.

## 8. Effect patterns used by V2

### Services

A service normally has:

1. an exported namespace (`export * as SessionExecution from "./execution"`);
2. an `Interface` describing operations;
3. a `Context.Service` identity;
4. a `Layer` implementation;
5. a dependency-graph node.

Example: [`packages/core/src/session/execution.ts`](packages/core/src/session/execution.ts) defines the contract; [`packages/core/src/session/execution/local.ts`](packages/core/src/session/execution/local.ts) supplies the local implementation.

### LayerNode and AppNodeBuilder

Plain Effect layers describe requirements, but this repository additionally records an explicit graph:

- [`LayerNode`](packages/core/src/effect/layer-node.ts) stores a layer/service plus declared dependency nodes, checks missing dependencies at the type level, detects cycles, and supports controlled replacement.
- [`AppNodeBuilder`](packages/core/src/effect/app-node-builder.ts) compiles a root node and supplies a Location service map when required.
- Global and Location-scoped node tags are defined in [`packages/core/src/effect/app-node.ts`](packages/core/src/effect/app-node.ts).

```mermaid
flowchart TD
  Contract[Context.Service contract]
  Layer[Layer implementation]
  Node[LayerNode with explicit deps]
  Builder[AppNodeBuilder]
  Runtime[Built Effect context]

  Contract --> Layer
  Layer --> Node
  Node --> Builder
  Deps[Dependency nodes] --> Node
  Replacements[Test or host replacements] --> Builder
  Builder --> Runtime
```

When reading a service, do not stop at `yield* Foo.Service`. Follow `Foo.node`, its `deps`, and the composition root that builds it.

### Location scope

Location-sensitive services—filesystem, configuration, tools, runner, and similar behavior—are resolved for a Session's `Location`. Global services route by Session ID and obtain the Location layer only when a drain begins. This prevents process-global execution state from accidentally capturing one workspace's filesystem/configuration.

### Durable events and projections

V2 Session state is event-oriented:

- [`packages/core/src/event.ts`](packages/core/src/event.ts): event storage and publication;
- [`packages/core/src/session/event.ts`](packages/core/src/session/event.ts): Session event definitions/behavior;
- [`packages/core/src/session/projector.ts`](packages/core/src/session/projector.ts): projection into queryable Session/message state;
- [`packages/core/src/session/history.ts`](packages/core/src/session/history.ts): provider-turn history selection.

Read event definition → publisher → projector → query. Reading only the final SQL table hides the state transition that produced it.

## 9. UI data flow

The TUI and web app are clients of the server rather than alternate implementations of Session behavior.

### TUI

Start with:

1. [`packages/tui/src/app.tsx`](packages/tui/src/app.tsx): root terminal application and routing.
2. [`packages/tui/src/context/sdk.tsx`](packages/tui/src/context/sdk.tsx): client access.
3. [`packages/tui/src/context/sync.tsx`](packages/tui/src/context/sync.tsx): server state/event synchronization.
4. [`packages/tui/src/routes/session`](packages/tui/src/routes/session): Session screen.
5. [`packages/tui/src/component/prompt`](packages/tui/src/component/prompt): input composition.

### Web/desktop

Start with:

1. [`packages/app/src/entry.tsx`](packages/app/src/entry.tsx): browser mount and providers.
2. [`packages/app/src/app.tsx`](packages/app/src/app.tsx): routes and application shell.
3. [`packages/app/src/context/server.tsx`](packages/app/src/context/server.tsx): server selection/connection.
4. [`packages/app/src/context/sync.tsx`](packages/app/src/context/sync.tsx): state synchronization.
5. [`packages/app/src/pages/session.tsx`](packages/app/src/pages/session.tsx): Session page composition.
6. [`packages/desktop/src`](packages/desktop/src): Electron-specific process, IPC, update, and window behavior.

For UI bugs, first determine whether the incorrect value originated in the server event/API or in client synchronization/rendering. The boundary is observable through the generated SDK types and event stream.

## 10. Generated code and sources of truth

Do not learn the architecture by starting in generated files. Use them to inspect the final consumer API only.

- Public domain data source: `packages/schema/src`.
- Public endpoint source: `packages/protocol/src/groups` plus concrete Server `HttpApi` assembly.
- V2 Promise/Effect generated output: `packages/client/src/generated` and `packages/client/src/generated-effect`.
- Legacy SDK generated output: `packages/sdk/js/src/v2/gen` and related generated directories.

After changing public Protocol or Server `HttpApi`, run `bun run generate` from `packages/client`; do not edit its generated directories directly. Regenerate the legacy JavaScript SDK with `./packages/sdk/js/script/build.ts` when its source contract changes.

## 11. Recommended reading plan

### Pass 1 — product and process boundary

Goal: explain what process runs and where requests travel.

1. Root [`package.json`](package.json).
2. [`packages/opencode/src/index.ts`](packages/opencode/src/index.ts).
3. [`packages/opencode/src/cli/cmd/tui.ts`](packages/opencode/src/cli/cmd/tui.ts).
4. [`packages/opencode/src/cli/tui/worker.ts`](packages/opencode/src/cli/tui/worker.ts).
5. [`packages/opencode/src/server/server.ts`](packages/opencode/src/server/server.ts).
6. [`packages/opencode/src/server/routes/instance/httpapi/server.ts`](packages/opencode/src/server/routes/instance/httpapi/server.ts).

Checkpoint: you can explain why the default TUI can use HTTP semantics without opening a TCP listener.

### Pass 2 — one V2 API operation

Goal: trace `session.prompt` from contract to durable admission.

1. Session-related files in `packages/schema/src`.
2. [`packages/protocol/src/groups/session.ts`](packages/protocol/src/groups/session.ts).
3. [`packages/server/src/handlers/session.ts`](packages/server/src/handlers/session.ts).
4. [`packages/core/src/session.ts`](packages/core/src/session.ts).
5. [`packages/core/src/session/input.ts`](packages/core/src/session/input.ts).

Checkpoint: you can distinguish prompt admission, promotion, and execution wakeup.

### Pass 3 — model/tool loop

Goal: explain one provider turn and why it continues.

1. [`packages/core/src/session/execution/local.ts`](packages/core/src/session/execution/local.ts).
2. [`packages/core/src/session/run-coordinator.ts`](packages/core/src/session/run-coordinator.ts).
3. [`packages/core/src/session/runner/llm.ts`](packages/core/src/session/runner/llm.ts).
4. [`packages/core/src/session/runner/publish-llm-event.ts`](packages/core/src/session/runner/publish-llm-event.ts).
5. [`packages/core/src/tool/registry.ts`](packages/core/src/tool/registry.ts).
6. [`packages/llm/src`](packages/llm/src), then [`packages/llm/DESIGN.md`](packages/llm/DESIGN.md).

Checkpoint: you can name the durable records created before and after a tool side effect, and the conditions that start another provider turn.

### Pass 4 — one presentation surface

Choose TUI or web, not both initially. Follow root component → client context → synchronization → Session view → prompt submission. Compare the submitted SDK call with the server endpoint from Pass 2.

### Pass 5 — secondary systems

Study permissions, MCP, plugins, LSP, PTY, snapshots/revert, project/worktree, compaction, and provider adapters one at a time. For each subsystem, record:

- schema/value type;
- service contract;
- layer/node implementation;
- persistence or external boundary;
- endpoint/handler;
- UI consumer;
- tests closest to the behavior.

## 12. Practical exercises

1. **Trace without editing:** run `bun dev --help`, then map one displayed command to its registration in `packages/opencode/src/index.ts` and implementation under `src/cli/cmd`.
2. **Observe the HTTP boundary:** run `bun dev serve`, request `/doc` or `/openapi.json`, and locate one operation in Protocol and its handler.
3. **Follow one event:** pick a Session event in `packages/schema/src/session-event.ts`; find its Core publication, projector handling, API exposure, and TUI/web consumer.
4. **Follow one service:** pick `SessionExecution`, list its interface, implementation layer, declared node dependencies, replacements, and composition root.
5. **Follow one tool:** start at `packages/core/src/tool/registry.ts`, inspect materialization/authorization/settlement, then read one concrete tool.
6. **Compare clients:** locate the same Session method in the generated Promise client, generated Effect client, and legacy SDK. Note value-shape and runtime differences; do not modify generated files.

## 13. Common wrong turns

- **Starting from generated SDK code.** It shows output shape, not ownership of behavior.
- **Assuming all “V2” names mean one stack.** The legacy SDK has a `/v2` export while the newer V2 domain is split across Schema/Core/Protocol/Server/Client.
- **Assuming `packages/server` is the whole shipped server.** The shipping composition root is currently in `packages/opencode/src/server/routes/instance/httpapi/server.ts`.
- **Assuming `packages/core` is the root executable.** It is a domain/runtime package; `packages/opencode/src/index.ts` is the root development executable.
- **Ignoring scope.** A service can be global or Location-scoped; this changes when and where its layer is resolved.
- **Reading SQL as the business rule.** Durable events, admission rules, and projectors explain why rows exist.
- **Treating wakeup as durable execution ownership.** V2 wakeups are advisory and local coordination is process-global/Session-ID based; clustered recovery is not implied.
- **Running tests from the repository root.** The root test script intentionally fails. Run tests and `bun typecheck` from the affected package.

## 14. Compact glossary

| Term                            | Meaning                                                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Location                        | Directory plus optional workspace identity used to scope filesystem/config/runtime services                         |
| Admitted Prompt                 | Durable input stored in the Session inbox but not yet visible in projected model history                            |
| Prompt Promotion                | Atomic consumption of inbox input into visible user-message history                                                 |
| Session Drain                   | One process-local execution span that runs eligible work until no immediate continuation remains                    |
| Provider Turn                   | One request to a model provider and its streamed response                                                           |
| Safe Provider-Turn Boundary     | Point where promoted input, settled tools, and system-context changes can be admitted before the next provider call |
| Context Epoch                   | Span sharing one immutable baseline system context                                                                  |
| Mid-Conversation System Message | Durable chronological instruction recording newly effective system context                                          |
| Tool Materialization            | Conversion of policy-filtered registered tools into model definitions plus settlement behavior                      |
| LayerNode                       | Repository-specific explicit dependency node around an Effect layer/service                                         |
| Embedded OpenCode               | `sdk-next` host that executes the same router through an in-memory HTTP transport                                   |

## 15. Fast lookup by question

| Question                              | Start here                                                               |
| ------------------------------------- | ------------------------------------------------------------------------ |
| What does the executable start?       | `packages/opencode/src/index.ts`                                         |
| How does the TUI talk to the server?  | `packages/opencode/src/cli/cmd/tui.ts`, then `cli/tui/worker.ts`         |
| Where are all server routes combined? | `packages/opencode/src/server/routes/instance/httpapi/server.ts`         |
| What is the public V2 contract?       | `packages/protocol/src/api.ts` and `groups/*`                            |
| Where is a V2 request handled?        | `packages/server/src/handlers/*`                                         |
| Where are durable Session rules?      | `packages/core/src/session*`                                             |
| Where is the model/tool loop?         | `packages/core/src/session/runner/llm.ts`                                |
| How are model providers abstracted?   | `packages/llm/src` and `packages/llm/DESIGN.md`                          |
| How are dependencies assembled?       | `packages/core/src/effect/layer-node.ts` and `app-node-builder.ts`       |
| Where is terminal state synchronized? | `packages/tui/src/context/sync.tsx`                                      |
| Where is browser state synchronized?  | `packages/app/src/context/sync.tsx`                                      |
| Which files are generated?            | `packages/client/src/generated*` and `packages/sdk/js` generation output |
