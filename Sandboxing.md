Sandboxing is only required for the nREPL evaluation environment. The `bash` and `clojure_eval` tools execute within the attached nREPL environment, which means sandboxing your project's nREPL process is sufficient—there's no need to sandbox the MCP server separately.

* [**Running nrepl in a container**](https://github.com/bhauman/clojure-mcp/wiki/Running-the-MCP-and-nREPL-servers-in-a-container)
