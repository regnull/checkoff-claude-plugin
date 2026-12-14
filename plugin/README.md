# CheckOff plugin for Claude Code

Checklists you and your agents share.

- **`/checkoff:handoff`**: when Claude needs you to do something only you can do (click through a console, paste a secret, approve a change), it makes a CheckOff checklist for you, sends you the link, and picks up as you check items off.
- **`/checkoff:run-template`**: give Claude one of your CheckOff templates and it works through it item by item, marking each one done with a note. You watch it live at checkoff.ai.

## Install

```
/plugin marketplace add regnull/checkoff-claude-plugin
/plugin install checkoff@checkoff
```

The plugin is published from the public mirror [regnull/checkoff-claude-plugin](https://github.com/regnull/checkoff-claude-plugin), synced from the main CheckOff repository.

## Sign in

Run `/mcp`, pick the checkoff server, and choose **Authenticate**. A browser window opens. Sign in to CheckOff and choose **Approve**. You only do this once.

## Use

- "Run my CheckOff template Release checklist."
- "I'll need to do the DNS part myself. Hand it to me on CheckOff."
- `/checkoff:run-template oSlWiykQKz50t8YYia0f`

Full setup for other clients: https://checkoff.ai/connect

## Data handling

This plugin talks only to CheckOff's own API at `https://mcp.checkoff.ai/mcp`, over HTTPS. You sign in with OAuth, so no key or password is stored in any file. The data exchanged is your CheckOff content: checklist and template names, items, statuses, and notes. The plugin runs no local commands, makes no other network calls, and collects no analytics of its own. See the [privacy policy](https://checkoff.ai/privacy-policy) and [terms of service](https://checkoff.ai/terms-of-service).

## License

MIT, see [LICENSE](./LICENSE). The license covers this plugin bundle. The CheckOff service itself is governed by its terms of service.
