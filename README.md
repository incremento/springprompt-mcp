<img src="assets/logo.png" alt="" width="64" height="64">

# Spring Prompt for your agent

[Spring Prompt](https://springprompt.com) scores answers against your checks, recommends a model when the scores support a pick and suggests how to improve the prompt.

Start with one prompt. For a support bot, a useful check might be “Does the reply ask for the missing order number before promising a refund?” Your report shows which answers missed the check and how much each model costs.

This repository holds Spring Prompt's listing and plugin files. Spring Prompt itself is a hosted service at `https://springprompt.com/mcp`, so there is nothing here to install or run.

## Connect

The address is the same everywhere:

```
https://springprompt.com/mcp
```

It is a remote MCP server (Streamable HTTP) with OAuth sign-in. The first time, your agent opens a Spring Prompt page in the browser to sign in. Eligible new accounts receive trial credit for a first test. No card needed.

**Claude:** find Spring Prompt in Claude's connector directory and choose Connect, or add a custom connector with the address above.

**ChatGPT:** find Spring Prompt in ChatGPT's apps and choose Connect.

**Cursor**

Add the `springprompt` entry to `mcpServers` in `.cursor/mcp.json`. Keep any other servers you already use.

```json
{
  "mcpServers": {
    "springprompt": { "url": "https://springprompt.com/mcp" }
  }
}
```

**VS Code:**

```sh
code --add-mcp '{"name":"springprompt","type":"http","url":"https://springprompt.com/mcp"}'
```

**Claude Code** (in your repo):

```sh
claude mcp add --transport http springprompt https://springprompt.com/mcp
```

Then type `/mcp`, choose springprompt, and sign in.

**Codex:**

```sh
codex mcp add springprompt --url https://springprompt.com/mcp
```

The browser opens to sign in; if it doesn't, run `codex mcp login springprompt`.

**CI and servers:** make a personal key on the [keys page](https://springprompt.com/app/connect) and send it as `Authorization: Bearer <key>`. Keep it out of your repo. A key acts for your whole account, so tests it starts spend your credit.

## Your first optimisation

In your repo, ask your coding agent:

> Use Spring Prompt to optimise one important prompt in this repo. Make 25 synthetic cases and 2 to 4 checks from the app’s rules. Tell me which prompt and checks you’ll send. Run one test on up to 8 eligible models within $1 of my credit. Show me the scores, model pick, a failure if any, and one proposed rewrite. Ask before retesting or editing files.

Or try this in chat with no repository:

> Optimise “Reply to {{ticket}}” on 25 fictional support tickets. Check that each answer is under 40 words and never promises a refund. Spend at most $1 of my credit. Show me the model pick and a proposed rewrite. Ask before a retest.

Only send material you can share. Keep customer data, API keys and secrets out of prompts, cases and checks. Your agent sends the prompt, synthetic inputs and checks to Spring Prompt. The number of models can shrink to fit the limit. The suggested rewrite is untested until you approve another run.

## Check the connection without spending credit

Ask “How much Spring Prompt credit do I have? Don’t run a test.” Sign in and approve the connection if prompted. Your agent should show the balance. If it cannot see Spring Prompt, check that the server is enabled and the URL ends in `/mcp`.

## What else to ask for

- "Is a cheaper model good enough for this prompt?"
- "Which models can Spring Prompt test with, and what do they cost?"
- "Run a deeper optimisation on my last Spring Prompt test in the background."
- "Improve the prompt from my last Spring Prompt test and test the new version on the same cases."
- "Check this prompt change against the saved test before I merge it."

Loading prompts, reading results and listing tests or models are free. A test spends credit, never more than the limit set on it.

## The tools

| Tool | What it does | Spends credit or changes things |
|---|---|---|
| `get_started` | Where the account stands: credit, loaded prompts, tests so far | No |
| `load_prompts` | Loads prompts, with cases and checks, for you to review | Saves prompts |
| `run_loaded_prompt` | Tests a loaded prompt | Spends credit |
| `map_architecture` | Saves a map of one feature from neutral labels and dependencies | Saves a map |
| `get_architecture` | Reads the map and its latest comparison | No |
| `compare_architectures` | Saves paired measurements from local runs | Saves a comparison |
| `test_prompt` | Scores answers against your checks and optionally proposes a rewrite | Spends credit |
| `compare_models` | Compares about four current models on a pasted prompt, in one step | Spends credit |
| `check_cheaper_model` | Tests the model you use beside cheaper ones and names the cheapest that holds up | Spends credit |
| `get_test` | Progress, then scores, any recommendation and any proposed rewrite | No |
| `improve_prompt` | Improves a tested prompt and tests the new version | Spends credit |
| `evolve_prompt` | Improves a tested prompt over several rounds in the background | Spends credit |
| `list_tests` | Recent tests | No |
| `list_models` | The models and their prices | No |
| `get_recommendation` | A test's recommended model | No |
| `set_minimum_pass_rate` | Sets the pass rate a test's model must reach | Changes a setting |
| `list_recommendations` | Recommended models across tests | No |
| `rating_link` | A link for people to rate answers on their phone | Makes a link |
| `train_judge` | Trains a judge on people's ratings | Spends credit |
| `list_judges` | Trained judges | No |
| `get_taste` | How well a prompt matches the owner's own passes and fails, with a link to rate more | No |
| `score_answers` | Scores answers with a judge | Spends credit |
| `check_change` | Checks a prompt or model change against a saved test before it is merged | Spends credit |
| `get_check` | A check's verdict | No |
| `list_projects` | Live projects | No |
| `create_project` | Creates a Live project | Adds a project |
| `setup_status` | Whether a Live project is set up | No |
| `list_prompts` | The prompts a Live project has seen | No |
| `get_prompt` | One live prompt | No |
| `list_changes` | Recommended changes for a project | No |
| `mark_change` | Marks a change applied or dismissed | Changes a setting |
| `set_rules` | Sets a project's rules | Changes a setting |
| `draft_conversation` | Drafts a test for a multi-turn conversation | Spends credit |

## In this repository

- `server.json`: the entry in the [official MCP Registry](https://registry.modelcontextprotocol.io) (`com.springprompt/prompt-test`)
- `.cursor-plugin/plugin.json` and `mcp.json`: the Cursor plugin
- `assets/logo.png`: the icon

## Links

- For agents: https://springprompt.com/agents
- Privacy: https://springprompt.com/privacy
- Terms: https://springprompt.com/terms
- Help: hello@springprompt.com

The files in this repository are under the MIT licence. Spring Prompt is made by Incremento Ltd.
