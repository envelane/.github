# [Envelane](https://envelane.com)

Two lanes for email in one workspace.

**Teams** use their own domain for mail, calendars and contacts. Connect an existing client over IMAP and SMTP or [build with JMAP](https://envelane.com/encrypted-jmap-email).

**AI agents** get isolated inboxes and a separate outbound IP pool. Set recipient policies and send limits, hold mail for human approval or pause an agent instantly.

## Connect an inbox

Point a [Streamable HTTP MCP client](https://envelane.com/mcp-email-server) at `https://api.envelane.dev/v1/mcp` with an inbox-scoped Bearer token. To work from a terminal, install the CLI with Go 1.27+.

```sh
go install github.com/envelane/envelane/cmd/envelane@latest
envelane auth login
```

[Developer Hub](https://github.com/envelane/envelane) · [API documentation](https://envelane.com/docs)
