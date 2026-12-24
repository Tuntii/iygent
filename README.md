# iygent

Agents in [iyi](https://github.com/iyilang/iyi), on Claude, OpenAI, Gemini and six more. You write
tools and prompts; iygent does the requests, the streaming, the retries, the tool loop, and the
conversations that outlive your program.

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
failed call; none of them ends your program. A field is a String, Bool, Int32, Int64, Float64, an
enum, a type with `derive shape`, or an Array of one of these, and `?` makes it optional.

[Coming from LangChain?](#coming-from-langchain) There is a table at the end.

## Models

`model("PROVIDER:MODEL")` opens one by name, so it can come from a setting:

| Provider | Key |
|---|---|
| `claude` | `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` |
| `openai` | `OPENAI_API_KEY` |
| `openrouter` | `OPENROUTER_API_KEY` |
| `gemini` | `GEMINI_API_KEY` |
| `groq` | `GROQ_API_KEY` |
| `mistral` | `MISTRAL_API_KEY` |
| `deepseek` | `DEEPSEEK_API_KEY` |
| `xai` | `XAI_API_KEY` |
| `ollama`, on this computer | none |
| `voyage`, embeddings alone | `VOYAGE_API_KEY` |

`Claude.new` is Claude Opus 5.6, `Claude.new("claude-haiku-5-5")` another one, and
`OpenAI.new("MODEL", base_url: "...")` any other server that speaks Chat Completions.

```iyi
# Another provider answers when the first one fails; the conversation goes along.
agent = Agent.new(Fallback.new([Claude.new, model("openai:MODEL").or_panic]))

# Pictures and PDFs go with the prompt.
agent.run("What do we owe?", [Media.read("invoice.pdf").or_panic])
```

A field iygent does not know needs no new release: `extra` is JSON laid over the request body, and
`headers` does the same for headers. What Claude's own fallback and compaction add to a turn goes
back the way the API wants it.

```iyi
Claude.new(extra: %({"output_config":{"effort":"high"}}))
Claude.new(extra: %({"fallbacks":"default"}), headers: {"anthropic-beta" => "server-side-fallback-2026-07-01"})
```

## Answers as values

```iyi
enum Mood
  Happy
  Angry
end

struct Review
  getter mood : Mood
  @[Param("1 to 5")]
  getter stars : Int32
  getter complaints : Array(String)

  derive shape
end

review = agent.ask("Read this review: ...", Review)
puts review.stars unless review.is_a?(ModelError)
```

The provider is held to the schema where it can be, and where it cannot the schema goes into the
instructions. Either way the answer is checked, and one that does not fit goes back to the model with
the reason, twice at most.

## Tools from an MCP server

```iyi
far = McpServer.connect("http://localhost:3101/mcp", {"Authorization" => "Bearer #{token}"}).or_panic
near = McpServer.spawn("uvx", ["mcp-server-git"], {"GIT_TOKEN" => token}, prefix: "git_").or_panic
agent = Agent.new(Claude.new, far.instructions, far.tools + near.tools)
```

Over Streamable HTTP, or as a program that `spawn` runs, starts again when it dies, and ends with
`close`. Both speak protocol 2026-07-28 and the older one with a handshake. `skipped` names the tools
that could not be taken and why. A program gets none of your environment but the likes of `PATH`, so
pass on the keys it needs. On Windows `npx` is a script: `spawn("cmd", ["/c", "npx", "-y", "NAME"])`.
A server you do not run yourself deserves a guard.

A tool of your own may answer with pictures too: `ToolOutput.new("the screen", [Image.new("image/png", base64)])`.
With `last: true` its text ends the run, and the model is not asked again.

## Conversations that last

```iyi
store = FileStore.new("threads")
agent = Agent.new(Claude.new, "You are brief.", tools).thread("user-42", store).or_panic
agent.compact_at = 150_000
agent.run("Where were we?")
```

`thread` answers an agent for that conversation, so one agent serves many people at the same time. It
saves after every step and goes on with what is there, also under other instructions, other tools or
another provider. Past `compact_at` tokens the model writes a
summary, and the conversation goes on from that. `MemoryStore` keeps it for as long as the program
runs, and `impl Store for Database` anywhere else.

## A person who decides

```iyi
agent.hold = ->(call : ToolCall) : Bool { call.name == "pay" }
agent.run("Pay the invoice.")                         # a ModelError of kind "held"; nothing ran yet
agent.pending.each { |call| puts "#{call.name} #{call.text}" }

# Now, or in the next program that opens this thread:
agent.resume { |call| allowed?(call) ? nil : "the user said no" }
```

nil runs a call, and a text refuses it and tells the model why. The decision holds for the calls in
`pending` alone. `resume` also goes on with a run that
stopped at an error, at `max_steps`, or with your program.

## Agents together

One agent as another's tool. Each call starts a new conversation:

```iyi
researcher = Agent.new(Claude.new, "You research.", tools)
lead = Agent.new(Claude.new, "You lead.", [researcher.as_tool("research", "Looks one thing up")])
```

A team passes one conversation on, and whoever has it answers the next prompt too:

```iyi
team = Team.new
team.add("front", front, "finds out what it is about")
team.add("billing", billing, "invoices and refunds")
team.run("I want my money back.")
team.active                                           # "billing"
```

`team.thread(id, store)` keeps it, as an agent's does.

Many prompts at a time, or agents side by side with iyi's own `group`:

```iyi
answers = lead.batch(["Summarize chapter 1.", "Summarize chapter 2."], at_once: 2)

group do |g|
  a = g.spawn { Agent.new(Claude.new, "You argue for.").run(question) }
  b = g.spawn { Agent.new(Claude.new, "You argue against.").run(question) }
  [a.value, b.value]
end
```

Calls the model makes in one turn run at the same time. In a `group`, an agent that fails ends the
others, as any failed task does; in a `batch` it does not.

## Graphs

A chain is plain code: `!` hands a failure to the caller, and the rest does not run.

```iyi
def article(topic : String) : String | ModelError
  outline = writer.run("Outline an article about #{topic}.")!
  editor.run("Write it from this outline:\n#{outline}")
end
```

A `Graph` is for work that loops, splits, waits for somebody or has to survive a restart. Its steps
share a state, which is a class of yours:

```iyi
class Essay
  property topic : String
  property text : String = ""

  def initialize(@topic : String)
  end

  derive serializable                                 # from std/json, for a run that is kept
end

graph = Graph(Essay).new
graph.step("draft", ->(essay : Essay) : ModelError? {
  essay.text = writer.run("Write about #{essay.topic}.")!
  nil
}, to: "review")
graph.step("review", ->(essay : Essay, answer : String?) : String | Pause | Nil {
  return Pause.new("Publish this?\n#{essay.text}") if answer.nil?
  answer == "yes" ? nil : "draft"
}, to: "publish")
graph.step("publish", ->(essay : Essay) : Nil { puts essay.text })

graph.run(Essay.new("tea"), "essay-1", store)         # a Pause, with the question
graph.resume("essay-1", store, "yes")                 # now or in the next program: the Essay
```

A step answers nil to go on to its `to`, a name or several to go there instead, or an error to stop.
Several steps run at the same time, and what follows starts once when all are done. A kept run that
failed goes on with the steps that did not end.

## Your own texts

```iyi
index = Index.new(model("openai:text-embedding-3-small").or_panic).keep("handbook", store).or_panic
Dir.glob("handbook/*.md").each { |path| index.add(path, File.read(path)).or_panic }
agent = Agent.new(Claude.new, "Answer from the handbook.", [index.as_tool("handbook", "Searches the handbook")])
```

`Index` splits texts, keeps their vectors and finds the pieces closest in meaning, for you with
`search` or for the model as a tool. A text that has not changed is not paid for again.

## Staying in control

- `agent.guard = ->(call : ToolCall) : String? { ... }` is asked before every tool call, one at a
  time. nil runs it; a text refuses it and tells the model why. Agents made by `as_tool` keep it.
- `agent.max_steps` (50) and `graph.max_rounds` (100) end what goes round in circles.
- `agent.trace = ->(event : Event) : Nil { ... }` tells of every turn and tool, with the time, the
  tokens and the error; `graph.trace` of every step.
- `agent.usage` counts tokens, `agent.messages` is the conversation in the provider's JSON, and
  `Message.list(agent.messages)` the same for you to show.
- `run` answers a `ModelError` with a `kind` (`no_key`, `refusal`, `max_tokens`, `max_steps`, `held`,
  `store`, `network`, or the provider's own) and never raises for one. Rate limits and overloads are
  tried twice more, unless part of the answer was already handed to you.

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

## Coming from LangChain

| LangChain and LangGraph | iygent |
|---|---|
| `init_chat_model("openai:...")` | `model("openai:...")` |
| `create_agent(model, tools, system_prompt=...)` | `Agent.new(model, instructions, tools)` |
| `@tool` | `derive tool` |
| `invoke`, `stream` | `agent.run(prompt)`, and the same with a block |
| `batch` | `agent.batch(prompts)` |
| `response_format`, output parsers | `agent.ask(prompt, Type)` |
| prompt templates, LCEL's `a \| b` | `"about #{topic}"`, `a.run(...)!` |
| `ModelRetryMiddleware` | built in: `model.retries` |
| `ModelFallbackMiddleware` | `Fallback` |
| `SummarizationMiddleware` | `agent.compact_at` |
| `HumanInTheLoopMiddleware` | `agent.hold`, `pending`, `resume` |
| `ModelCallLimitMiddleware` | `agent.max_steps` |
| callbacks | `agent.trace`, `graph.trace` |
| checkpointer and `thread_id` | `agent.thread(id, store)` |
| subagents, handoffs, router | `as_tool`, `Team`, `ask` for an enum and a `case` |
| `StateGraph`, conditional edges, `Command(goto=...)` | `Graph`, and what a step answers |
| `Send` | `batch`, or `group` in a step |
| `interrupt`, `Command(resume=...)` | `Pause`, `graph.resume` |
| text splitter, embeddings, vector store, retriever | `Index` |
| `MultiServerMCPClient` | `McpServer.connect`, `McpServer.spawn` |

## Not here yet

Vector databases (`Index` holds everything in memory, for some ten thousand pieces), loaders for Word
and web pages, a screen for traces, going back to an earlier step of a run, a response cache, and an
MCP server's resources and prompts.

Apache-2.0

Working on a project of your own? Show it on [r/ForgeYourProject](https://www.reddit.com/r/ForgeYourProject).
