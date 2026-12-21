# Pangolin App Core

The application management layer for **Pangolin Agent** and **Pangolin Desktop**. It sits between the UI and the `pangolin_agent` library, holding component registries and wiring everything together into a runnable agent runtime. Pangolin App Core supports adding custom Pangolin Agent components and API Providers with runtime factory functions, using the various registries.

Think of it as the adult supervision for the desktop app — it doesn't do the chatting itself, but it knows which APIs, models, memory managers, skill managers, toolboxes, and guardrails are available, and the respective init/constructor params; and it assembles them into a working `AgentRuntime` when you hit "start."

**Currently requires the repo version of Pangolin Agent**

## What it provides

- **`PangolinManager`** — implements the `AppManager` protocol. Holds registries for runtime providers, memory managers, skill managers, toolboxes, guardrails, and API keys.
- **`Config`** — a serializable dataclass that captures a full session configuration (API, URL, model, keys, system prompt, component names and args, token/round limits).
- **Registries** — pluggable lookup tables so the desktop UI can enumerate options and instantiate components by name without knowing their concrete classes. Custom component implementations can be registered and made available to the application.
- **`make_runtime(config)`** — the factory that takes a `Config`, builds the appropriate memory, skills, tools, guardrails, and RAG router, and hands you a ready-to-run `pangolin_agent.core.interfaces.AgentRuntime`.

## Quick start

The App Core is meant to be consumed by a host application (i.e. Pangolin Desktop), not used standalone. But if you want to wire it up yourself:

```python
from pangolin_app_core import PangolinManager, Config
from pangolin_app_core.app_managers import PangolinManager  # concrete implementation
from pangolin_app_core.registries import (
    PangolinRuntimeRegistry,
    MemoryManagerRegistry,
    SkillManagerRegistry,
    ToolboxRegistry,
    GuardrailRegistry,
    PangolinKeyRegistry,
)

manager = PangolinManager(
    runtime_registry=PangolinRuntimeRegistry(),
    memory_registry=MemoryManagerRegistry(),
    skills_registry=SkillManagerRegistry(),
    toolbox_registry=ToolboxRegistry(),
    guardrail_registry=GuardrailRegistry(),
    key_registry=PangolinKeyRegistry(),
)

# See what's on the menu
print(manager.available_apis())
print(manager.available_memory_managers())
print(manager.available_skills_managers())
print(manager.available_toolboxes())
print(manager.available_guardrails())

# Build a config (fill in the blanks)
config = Config(
    name="My Session",
    api="openai",
    url="https://api.openai.com/v1",
    key="your-key-name",
    model="gpt-4o-mini",
    system_prompt="You are helpful.",
    api_kwargs="{}",
    max_tokens=32000,
    max_rounds=10,
    memory_manager_name="SimpleMemoryManager",
    memory_manager_args={},
    skill_manager_name="None",
    skill_manager_args={},
    toolbox_name="None",
    toolbox_args={},
    guardrail_name="None",
    guardrail_args={},
)

runtime = manager.make_runtime(config)
# Now use `runtime` with your UI or CLI loop
```

## Relationship to the rest of Pangolin

| Layer | What it does |
|-------|--------------|
| `pangolin_agent` | The core agent library — runtimes, providers, protocols, interfaces |
| `pangolin_app_core` (this repo) | App-level management: registries, config, factory wiring |
| `pangolin_desktop` | The NiceGUI frontend and desktop/web shell |

App Core is the glue. It doesn't implement protocols; it orchestrates components that do.

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](../Pangolin-Desktop/LICENSE) for details. Commercial use requires explicit written approval from the copyright holder.
