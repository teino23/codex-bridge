# codex-bridge

A Claude Code skill that generates images through the [Codex CLI](https://github.com/openai/codex), using your ChatGPT login. No OpenAI API key, no extra billing.

You ask Claude Code for an image, Claude writes the prompt, you approve it, Codex generates the PNG and Claude puts it where it belongs.

## Requirements

- [Claude Code](https://code.claude.com)
- The Codex CLI, logged in with ChatGPT:
  ```bash
  npm i -g @openai/codex
  codex login          # choose "Sign in with ChatGPT"
  codex login status   # should say: Logged in using ChatGPT
  ```
  On macOS, the Codex CLI that ships with the ChatGPT desktop app works too.

## Install

<img src="assets/install.svg" alt="Installing codex-bridge in Claude Code" width="100%">

In Claude Code:

```
/plugin marketplace add teino23/codex-bridge
/plugin install codex-image@codex-bridge
```

Then just ask for an image ("make me an illustration of…").

Update: `/plugin marketplace update codex-bridge`
Uninstall: `/plugin uninstall codex-image@codex-bridge`

Prefer not to use plugins? Copy `skills/codex-image/` into `~/.claude/skills/`.

## How it works

<img src="assets/usage.svg" alt="Generating an image with codex-bridge" width="100%">

1. Claude asks whether you want to use the bridge or just get the prompt.
2. Claude writes the prompt and waits for your ok. Nothing is generated before you approve.
3. Codex runs in a fresh, empty temporary folder, with no network for commands and no write access to your projects.
4. Claude copies the image to your project without overwriting existing files, checks it and asks if you want a tweak.

## Good to know

- Each image counts toward your ChatGPT plan's usage limits.
- Codex cannot write outside its temporary folder, but it can read files, and whatever it reads (prompts, reference images) is sent to OpenAI. Don't use confidential files as references.
- Using your ChatGPT subscription this way is subject to OpenAI's terms. Use it at your own risk.
- This is a personal project, not affiliated with OpenAI or Anthropic.

## License

MIT
