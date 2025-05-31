## Warning

> While you _can_ use these tools alongside Claude Code and other code assistants with their own tooling, we recommend **trying the Clojure MCP tools independently first** to experience their full capabilities.

See [the README](https://github.com/bhauman/clojure-mcp?tab=readme-ov-file#using-with-claude-code-and-other-code-assistants) for more details.

## Setup

### 1. Clone `clojure-mcp` to a Local Directory

⚠️ There is currently [a bug](https://github.com/bhauman/clojure-mcp/issues/4#issuecomment-2916141413) where Claude Code will report tool errors from Clojure MCP as `undefined`. To work around this, you can cherry-pick a workaround which converts tool errors to MCP exceptions and allows Claude Code to see the error messages.

```
# Clone the official repo
git clone https://github.com/bhauman/clojure-mcp.git

# Cherry-pick the error message workaround
cd clojure-mcp
git remote add rads https://github.com/rads/clojure-mcp.git
git fetch rads
git cherry-pick fbdcc73
```

### 2. Add the MCP Server to Claude Code

The following command registers the Clojure MCP server with `claude` so it will connect to the nREPL in the current project. Change `/path/to/clojure-mcp` to the directory where you cloned `clojure-mcp` in the previous step. 

```shell
claude mcp add clojure-mcp -- /bin/sh -c 'PORT=$(cat .nrepl-port); cd /path/to/clojure-mcp && clojure -X:mcp :port $PORT'
```

### 3. Start the nREPL for Your Project

To use the Clojure MCP server, you need to start an nREPL for your project. If you don't already have a way to start an nREPL, there is [an example `:nrepl` alias in the README](https://github.com/bhauman/clojure-mcp?tab=readme-ov-file#step-2-configure-your-target-project). Make sure the nREPL server is running before moving to the next step.

### 4. Start Claude Code

Run the `claude` command in your project directory to start Claude Code and run the Clojure MCP server as a subprocess. Since it may take some time to start the MCP server and connect to the project's nREPL, you can check the status with the `/mcp` command:

```
> /mcp
  ⎿  MCP Server Status

     • clojure-mcp: connected
```

### 5. Configure Claude Code

It's recommended to disable Claude Code's built-in tools when using the Clojure MCP server. This is possible using a project config: (https://github.com/anthropics/claude-code/issues/1380):

**`/your/project/dir/.claude/settings.json` (project configuration)**
```json
{
  "permissions": {
    "allow": [],
    "deny": [
      "Agent",
      "Bash",
      "Edit",
      "Glob",
      "Grep",
      "LS",
      "MultiEdit",
      "NotebookEdit",
      "NotebookRead",
      "Read",
      "TodoRead",
      "TodoWrite",
      "WebFetch",
      "WebSearch",
      "Write"
    ]
  }
}
```