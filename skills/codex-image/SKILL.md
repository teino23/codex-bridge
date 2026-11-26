---
name: codex-image
description: Bridge to the Codex CLI (ChatGPT subscription) to generate or edit images, no API key needed. Use it whenever the user asks for an image of any kind (illustration, icon, photo, key visual, mockup, background, image for a deck, document or social post).
---

# codex-image (the bridge)

Generates images with the Codex CLI image generation tool, using the user's ChatGPT login. No OpenAI API key.

## 0. Is the bridge available?

Check silently, once per session:

```bash
CODEX=$(command -v codex || echo /Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex)
"$CODEX" login status    # must say: Logged in using ChatGPT
```

Codex can be installed on its own (`codex` on the PATH) or, on macOS, come bundled with the ChatGPT desktop app at `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`. Always use `"$CODEX"` in the commands below. The warning "could not create PATH aliases" can be ignored. The generation command needs to reach OpenAI: if your own sandbox blocks it, ask the user before running it outside the sandbox.

If there is no shell, Codex is missing or not logged in: **skip the question in step 1**. Write the suggested prompt (step 2) so the user can generate the image themselves, and add one line: "The Codex bridge needs the Codex CLI installed and logged in with ChatGPT (`codex login`)."

## 1. Ask first

As soon as the user asks for an image, before writing any prompt, ask **one** question (with AskUserQuestion if available, otherwise in plain text):

**"Do you want me to generate it with the Codex bridge?"**
- Yes, generate it with Codex
- Yes, and don't ask again this session
- No, just give me the prompt

If the request involves several images, the answer covers all of them. If the user chose "don't ask again", don't ask again in this session.

If the answer is **No**: give the suggested prompt (step 2) and stop there.

## 2. The suggested prompt

Always write it in English, in a code block. Include:

- subject and action, concretely;
- style (if the user or the project defines a visual style or a reference image, follow it);
- composition and framing;
- format: square, 16:9, 9:16, 4:5;
- palette;
- "no text" unless text is requested;
- background (transparent, solid color, scene).

**Approval is always required.** Show the prompt in a code block and ask in one line: "Good to go, or should I change anything (subject, style, colors, format)?". **Do not generate until the user explicitly approves** ("go", "ok", "yes"). If they ask for changes, update the prompt, show it again and wait for a new ok. The prompt passed to Codex must be identical, word for word, to the approved one. With several images, show all the prompts together and get the whole list approved once.

## 3. Generate

One call per image. `OUT_DIR` is the destination folder (usually an `img/` folder next to the file the image is for, otherwise the working directory). `NAME` is a short lowercase hyphenated name.

**Safety: Codex never works in `OUT_DIR`.** Each image gets a new, empty temporary folder (`WORK`): Codex can only write inside it (no `/tmp`, no `$TMPDIR`, no network for commands). It cannot delete or overwrite project files, because it cannot write to them. Claude copies the final file, without overwriting anything.

```bash
WORK=$(mktemp -d "${TMPDIR:-/tmp}/codex-img.XXXXXX")
"$CODEX" exec -C "$WORK" -s workspace-write --skip-git-repo-check \
  -c sandbox_workspace_write.exclude_slash_tmp=true \
  -c sandbox_workspace_write.exclude_tmpdir_env_var=true \
  -c sandbox_workspace_write.network_access=false \
  "Use the \$imagegen image generation tool to generate this image: <PROMPT>. Save the result as ./NAME.png. Do not do anything else." < /dev/null
```

The output must show `sandbox: workspace-write [workdir]`. If it also lists `/tmp` or `$TMPDIR`, the options were not applied: stop and tell the user.

To start from a reference (a character, a photo, a logo) or to edit an existing image: add `-i <path> --` right before the prompt and write "use the attached image as reference" or "edit the attached image" in the prompt. The `--` is required: `-i` accepts several files, and without `--` the prompt is taken as an image too (error "No prompt provided"). The reference image is only read: don't copy it into `WORK`, and never pass a project folder to Codex with `-C`.

## 4. After

1. Check that `$WORK/NAME.png` exists. If it doesn't, take the most recent file in `~/.codex/generated_images/`. Then copy it to the destination yourself **without overwriting**: `mkdir -p "OUT_DIR" && cp -n "$WORK/NAME.png" "OUT_DIR/NAME.png"`. If a file with that name already exists in `OUT_DIR`, use a new name (`NAME-2.png`) and leave the existing one alone.
2. Open the image and look at it. If it doesn't match the prompt or the format, tell the user and propose a corrected prompt: regenerate only after their ok.
3. Show it to the user with its absolute path and ask: "Good, or should I tweak it?". For tweaks, use `-i` on the image you just made ("edit the attached image: …"), so you don't start from scratch. The tweak prompt must also be shown and approved before running it.
4. If the image was requested for a specific file (a document, a page, a slide), put it there.

## Rules

- Codex must never have write access to project folders: always `-C "$WORK"` with a fresh temporary folder.
- **The sandbox protects writes, not reads.** Codex cannot modify or delete files outside `WORK`, but it can read files on the machine, and everything it reads (prompts, attached images, files it opens) goes to OpenAI. Attach with `-i` only the file you need, never a folder, and never use documents or images containing confidential data as references.
- Every image uses the user's ChatGPT plan quota: generate only the images requested, no unrequested variants.
- If one image doesn't work, regenerate only that one.
- Never put confidential data in a prompt (figures, people's names, internal documents).
