# Skillfiles

**Bring your own agent. Your skills and workflows, all in one place.**

Keep a pull request checklist in your remote Skillfiles library. Use it from Claude Code or Codex on another machine. Global skills travel between projects, and named projects let you keep specific procedures separate. Skills are private by default. Agent writes take effect immediately, even with review on. Inspect the diff, review security findings and restore an earlier version. Checks can miss problems.

Ask your connected agent to run that checklist as a [workflow](https://skillfiles.io/product#workflows). Follow its progress on the board and answer a question about a missing retry test. Your agent picks up replies and requests to retry or stop when it checks in. Skillfiles cannot wake the agent or schedule a job.

You can also [browse public skills](https://skillfiles.io/public). Ask your agent to show you the publisher, licence, version and checks before using one for a single task. Keep a copy to adapt it or run it as a workflow. Optional suggestions after a library miss are off by default. Enabling them allows an extra search that counts towards your allowances. The agent should still ask before loading instructions.

Plugin versions identify these connector files. The [MCP interface](https://skillfiles.io/capabilities.json) is versioned independently.

This repository holds only the files that directories and clients need to list Skillfiles: install links, plugin manifests and connection instructions. The Skillfiles service itself is not open source and its code is not in this repository.

The MCP address is:

```
https://skillfiles.io/mcp
```

It uses Streamable HTTP and OAuth, so there are no keys to copy. You need a Skillfiles account first ([create one here](https://skillfiles.io/create-account)). When you add the address to a client, the client opens your browser, you check which client is asking, and you choose **Approve**.

If you connected before the move to skillfiles.io, update the server address in your client and sign in again. Your existing account and library stay the same.

## Connect a client

Claude Code and Codex are the two clients we have tested ourselves, and their commands below are the ones the Skillfiles documentation publishes. The others support remote MCP servers with OAuth, so they should connect the same way, and the steps below follow each client's own documentation, but we have not run them ourselves.

### Claude Code

```sh
claude mcp add --transport http --scope user skillfiles https://skillfiles.io/mcp
claude mcp login skillfiles
```

The first command adds the library for every project on this machine. The second opens your browser to approve Claude Code. Inside a session you can instead type `/mcp`, choose `skillfiles` and pick **Authenticate**. With no browser on the machine (over SSH, for example) run `claude mcp login skillfiles --no-browser`, open the address it prints on any machine, and paste back the address your browser lands on. To check, run `claude mcp list`: the `skillfiles` line should end `✔ Connected`.

This repository is also a Claude Code plugin that adds the same server. To install it instead of running the command above, run this in a Claude Code session (version 2.1.275 or later):

```
/plugin install skillfiles --marketplace skillfiles-dev/skillfiles-mcp
```

Use either the command or the plugin, not both, or the library will appear twice.

### Codex

```sh
codex mcp add skillfiles --url https://skillfiles.io/mcp --oauth-client-registration dcr
codex mcp login skillfiles --oauth-client-registration dcr
```

The first command can open the browser. If you already added the server, or see Skills without an approval request, use the second command. It asks for a fresh registration. Approve Codex, wait for the terminal to report success and check that `codex mcp list` shows `OAuth` beside `https://skillfiles.io/mcp`. Restart Codex to load the tools. With no browser, add `--no-browser` to the login command and follow the same steps as above.

### Cursor

[Add Skillfiles to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=skillfiles&config=eyJ1cmwiOiJodHRwczovL3NraWxsZmlsZXMuaW8vbWNwIn0%3D)

GitHub may not make a `cursor://` link clickable. If this one doesn't respond, copy it from the source of this file, or add the server by hand under **Settings → MCP** (or in `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "skillfiles": {
      "url": "https://skillfiles.io/mcp"
    }
  }
}
```

Cursor then asks you to sign in. The link's `config` value is the base64 encoding of `{"url":"https://skillfiles.io/mcp"}`.

### VS Code

Run this in a terminal, or use **Chat: Open Customizations → MCP Servers → Add Server**, choose **HTTP**, and enter the address above with the name `skillfiles`:

```sh
code --add-mcp '{"name":"skillfiles","type":"http","url":"https://skillfiles.io/mcp"}'
```

VS Code starts the OAuth sign-in the first time it connects to the server.

### Kiro

[Add Skillfiles to Kiro](https://kiro.dev/launch/mcp/add?name=skillfiles&config=%7B%22url%22%3A%22https%3A%2F%2Fskillfiles.io%2Fmcp%22%7D)

Or add it by hand to `~/.kiro/settings/mcp.json` (or `.kiro/settings/mcp.json` in a workspace):

```json
{
  "mcpServers": {
    "skillfiles": {
      "url": "https://skillfiles.io/mcp"
    }
  }
}
```

Kiro runs the browser sign-in for remote servers that need OAuth.

### Gemini CLI

This repository is a Gemini CLI extension (`gemini-extension.json`):

```sh
gemini extensions install https://github.com/skillfiles-dev/skillfiles-mcp
```

Or add the server directly with `gemini mcp add --transport http skillfiles https://skillfiles.io/mcp`. Start the sign-in from inside Gemini CLI with `/mcp auth skillfiles`.

### claude.ai

1. Open **Customize → Connectors**, choose **+ Add**, then **Add custom connector**. On a Team or Enterprise plan, an owner does this under **Organization settings → Connectors** (**Add**, then **Custom**, then **Web**).
2. Enter `https://skillfiles.io/mcp` as the server URL, choose OAuth as the sign-in method, and click **Add**.
3. Approve the connection in the browser window that opens.

### ChatGPT

1. On the web, go to [ChatGPT Plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**.
2. Enter a name, enter `https://skillfiles.io/mcp` as the server URL, and choose OAuth for authentication.
3. Accept the risk warning, select **Create as a plugin**, then install it. Type `@` in a prompt to use it.

Which ChatGPT plans can add a custom MCP server depends on OpenAI's current rules and your workspace's settings, so check your plan if the option is missing.

### Any other client

Add a remote MCP server of type Streamable HTTP at `https://skillfiles.io/mcp` and start the client's OAuth sign-in.

## Files in this repository

| File | Used by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.mcp.json`, `.claude-plugin/marketplace.json` | Claude Code plugin, and the one-plugin marketplace that installs it |
| `.cursor-plugin/plugin.json` | Cursor plugin (the MCP address is inside the manifest) |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) format, used by GitHub Copilot |
| `gemini-extension.json` | Gemini CLI extension |

Each one holds the MCP address and some descriptive text, and nothing else.

## More

- [Documentation](https://skillfiles.io/docs)
- [Security](https://skillfiles.io/security)
- [Listing text for directories (`/listing.md`)](https://skillfiles.io/listing.md)
- [Pricing](https://skillfiles.io/pricing)
- [Privacy policy](https://skillfiles.io/legal/privacy)
- [Terms](https://skillfiles.io/legal/terms)
- Support: [support@skillfiles.io](mailto:support@skillfiles.io)

## Licence

The files in this repository are released under the [MIT licence](LICENSE). The licence covers these files only. It does not cover the Skillfiles service, its source code, its name or its logo.
