# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# Full build (skip tests for speed)
mvn clean install -DskipTests -q

# Compile a single module with dependencies
mvn compile -pl agentscope-examples/quickstart -am

# Run Spotless formatting (REQUIRED before commit — CI enforces google-java-format)
mvn spotless:apply -pl agentscope-examples/quickstart -am

# Run tests for a specific module
mvn test -pl agentscope-core

# Run a single test class
mvn test -pl agentscope-core -Dtest=DeepSeekFormatterTest
```

**Formatting is enforced.** If `mvn compile` fails with Spotless errors, run `mvn spotless:apply` first.

## Git Setup (This Fork)

This is a learning fork of `agentscope-ai/agentscope-java`. The remote `learning` points to `github.com:Doubly-Linked-List-Man/AgentScope-Java-Learning.git`, which is the push target.

**After every code change, commit and push using the Alibaba Conventional Commits format:**

```bash
git add <files>
git commit -m "feat(scope): description"   # or fix/refactor/docs/style/chore
git push learning main
```

Commit types: `feat`, `fix`, `refactor`, `docs`, `style`, `test`, `chore`. Include scope in parentheses, e.g., `refactor(example): migrate quickstart to DeepSeek`.

## Module Architecture

```
agentscope-core/          # Core framework: Agent, Model, Tool, Memory, Hook, Pipeline
agentscope-extensions/    # Optional extensions (A2A, RAG, Memory, Session, MCP, Studio, etc.)
agentscope-examples/      # Runnable examples from quickstart to full projects
agentscope-dependencies-bom/  # Bill of Materials POM
agentscope-distribution/  # Shaded/relocated distribution JAR
```

### Core Package Layout (`agentscope-core/src/main/java/io/agentscope/core/`)

| Package | Purpose |
|---------|---------|
| `agent/` | Agent interface hierarchy: `Agent` → `AgentBase` → `ReActAgent` |
| `model/` | LLM model clients (`DashScopeChatModel`, `OpenAIChatModel`, etc.) |
| `formatter/` | Multi-model format adapters (OpenAI, Anthropic, Gemini, DashScope, Ollama, DeepSeek, GLM) |
| `message/` | Message types: `Msg`, `TextBlock`, `ToolUseBlock`, `ToolResultBlock`, `ThinkingBlock` |
| `tool/` | Tool definition (`@Tool`/`@ToolParam`) and `Toolkit` registry |
| `memory/` | `Memory` interface, `InMemoryMemory`, long-term memory |
| `hook/` | Hook system for intercepting agent lifecycle events |
| `pipeline/` | Multi-agent orchestration: `SequentialPipeline`, `FanoutPipeline` |
| `session/` | Session persistence (`InMemorySession`, `JsonSession`) |
| `plan/` | `PlanNotebook` — structured task planning |
| `rag/` | Retrieval-Augmented Generation integration |
| `skill/` | Skill system for reusable agent capabilities |
| `interruption/` | Safe interrupt and cancellation |
| `shutdown/` | Graceful shutdown with state preservation |
| `tracing/` | OpenTelemetry integration |

## Key Architectural Patterns

### Formatter Pattern (Multi-Model Adapter)

Each LLM provider has a set of classes that handle the translation between AgentScope's internal message format and the provider's API format:

- `XxxChatFormatter` — single-agent chat formatting
- `XxxMultiAgentFormatter` — multi-agent conversation formatting
- `XxxMessageConverter` — converts internal `Msg` to provider-specific messages
- `XxxResponseParser` — parses provider responses back to internal format
- `XxxToolsHelper` — converts tool definitions to provider-specific format

Provider directories: `openai/`, `anthropic/`, `gemini/`, `dashscope/`, `ollama/`.
DeepSeek and GLM extend the OpenAI formatter since their APIs are OpenAI-compatible.

### Agent Hierarchy

`Agent` (interface) → `AgentBase` (abstract, hooks/interrupt/session) → `ReActAgent` (full reasoning-acting loop)

`ReActAgent` is the primary agent. It runs a loop: reasoning → acting → reasoning → ... until finished or max iterations. Most features (memory, hooks, plan, RAG, structured output) are configured via the Builder pattern.

### Reactive Stack

Everything is non-blocking, built on Project Reactor (`Mono<T>`, `Flux<T>`). `.block()` is only acceptable in `main()` methods and test code.

## SKILL.md

The file `SKILL.md` contains detailed coding standards for AgentScope Java development, including API correctness rules, prohibited practices, and common pitfalls. Reference it when writing agent code.

## Environment

- Java 17+
- Maven 3.9+
- API keys via environment variables (e.g., `DEEPSEEK_API_KEY`, `DASHSCOPE_API_KEY`)
