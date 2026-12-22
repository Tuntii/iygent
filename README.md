# iygent

Agents in [iyi](https://github.com/iyilang/iyi), on Claude, OpenAI or OpenRouter. You write tools
and prompts; iygent does the requests, the streaming, the retries and the tool loop.

The name is iyi + agent.

```
iyi get github.com/tuntii/iygent
```

```iyi
module weather

import github.com/tuntii/iygent::{Agent, Claude, ModelError, Param, ToolError, tool}

struct Weather
  @[Param("City name, for example Ankara")]
  getter city : String
  getter days : Int32?

  def call : String | ToolError
    return ToolError.new("one week at most") if (days || 1) > 7
    "sunny in #{city}"
  end

  derive tool
end

agent = Agent.new(Claude.new, "You are brief.", [Weather.tool("weather", "Forecast for a city")])
answer = agent.run("Will it rain in Ankara?") { |text| print text }
puts answer.message if answer.is_a?(ModelError)
```

`derive tool` writes the JSON Schema from the fields and checks what the model sends against it. A
missing or mistyped argument, a `ToolError` and a tool that crashes all go back to the model as a
failed call; none of them ends your program. Fields are String, Bool, Int32, Int64, Float64 or
Array(String), and `?` makes one optional.

## Models

| | Key |
|---|---|
| `Claude.new` (Claude Opus 5.6), `Claude.new("claude-haiku-5-5")` | `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` |
| `OpenAI.new("model")` | `OPENAI_API_KEY` |
| `OpenAI.openrouter("vendor/model")` | `OPENROUTER_API_KEY` |

`key:` and `base_url:` override the environment, so any server that speaks Chat Completions works
through `OpenAI.new`.

A field iygent does not know needs no new release: `extra` is JSON laid over the request body, and
`headers` does the same for headers.

```iyi
Claude.new(extra: %({"output_config":{"effort":"high"}}))
```

## Tools from an MCP server

```iyi
server = McpServer.connect("http://localhost:3101/mcp", {"Authorization" => "Bearer #{token}"})
agent = Agent.new(Claude.new, server.instructions, server.tools) if server.is_a?(McpServer)
```

Over Streamable HTTP, with protocol 2026-07-28 or the older one with a handshake. `server.skipped`
names the tools it could not take and why. A server you do not run yourself deserves a guard.

A tool of your own may answer with pictures too: `ToolOutput.new("the screen", [Image.new("image/png", base64)])`.

## Agents together

One agent as another's tool. Each call starts a new conversation:

```iyi
researcher = Agent.new(Claude.new, "You research.", tools)
lead = Agent.new(Claude.new, "You lead.", [researcher.as_tool("research", "Looks one thing up")])
```

Side by side, with iyi's own `group`:

```iyi
group do |g|
  a = g.spawn { Agent.new(model, "You argue for.").run(question) }
  b = g.spawn { Agent.new(model, "You argue against.").run(question) }
  [a.value, b.value]
end
```

Calls the model makes in one turn run at the same time, and leaving a group ends what is still
running in it.

## Staying in control

- `agent.guard = ->(call : ToolCall) : String? { ... }` is asked before every tool call, one at a
  time. nil runs it; a text refuses it and tells the model why. Agents made by `as_tool` keep it.
- `agent.max_steps` (50) ends a run that goes round in circles.
- `agent.usage` counts tokens, `agent.messages` is the conversation.
- `run` answers a `ModelError` with a `kind` (`no_key`, `refusal`, `max_tokens`, `max_steps`,
  `network`, or the provider's own) and never raises for one. Rate limits and overloads are tried
  twice more, unless part of the answer was already handed to you.

## Testing without a key

`iygent/testing` is a provider that answers from a script:

```iyi
import github.com/tuntii/iygent/iygent/testing::{asks, said, with_fake}

with_fake([asks("weather", [%({"city":"Ankara"})]), said("Sunny.")]) do |fake|
  agent = Agent.new(OpenAI.new("any", key: "any", base_url: fake.url), "", tools)
  assert_eq agent.run("Weather?"), "Sunny.", "the answer"
end
```

iygent's own tests run on it: `iyi test test`.

## Not here yet

Images and files in a prompt, structured output, embeddings, MCP over stdio, and saving a
conversation to disk. OpenRouter
reasoning details are not sent back between turns.

Apache-2.0

Working on a project of your own? Show it on [r/ForgeYourProject](https://www.reddit.com/r/ForgeYourProject).
