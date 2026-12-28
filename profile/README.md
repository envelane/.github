# [Envelane](https://envelane.com)

Two lanes for email in one workspace.

**Teams** use their own domain for mail, calendars and contacts. Connect an existing client over IMAP and SMTP or [build with JMAP](https://envelane.com/encrypted-jmap-email).

**AI agents** get isolated inboxes and a separate outbound IP pool. Set recipient policies and send limits, hold mail for human approval or pause an agent instantly.

## Connect an inbox

Point a [Streamable HTTP MCP client](https://envelane.com/mcp-email-server) at `https://api.envelane.dev/v1/mcp` with an inbox-scoped Bearer token.

## Install the CLI

**Prebuilt binary (macOS & Linux, no Go required)**

```sh
curl -fsSL https://raw.githubusercontent.com/envelane/envelane/main/install.sh | sh
```

The installer verifies the [release](https://github.com/envelane/envelane/releases) against `SHA256SUMS` and installs `~/.local/bin/envelane`. Run the printed `export PATH` command if prompted.

**From source with Go 1.24+**

```sh
GOBIN="$HOME/.local/bin" go install github.com/envelane/envelane/cmd/envelane@latest
export PATH="$HOME/.local/bin:$PATH"
```

Run `envelane --version` to check the installation. To keep the PATH change in new terminals, add the export line to your shell profile. Run `envelane auth login`, compare the code in your browser with the terminal, then authorize your workspace. Use `envelane auth login --with-token` to enter an existing key with input hidden.

[Developer Hub](https://github.com/envelane/envelane) · [API documentation](https://envelane.com/docs)
