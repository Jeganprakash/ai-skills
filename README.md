# Codebase Companion 1.0

Ask ordinary questions in a fresh Codex chat with your application open. For explicit selection, start with `$codebase-companion`.

| Try asking | What you get before Sources and Confidence |
|---|---|
| What's this repo? | Purpose, flow and entry points |
| I'm back after two months | Current state, history and where to resume |
| What happens when I sign in? | Execution path and failures |
| How much can I spend today? | Formula, worked example and exceptions |
| Why did we choose this database? | Recorded reasons and trade-offs |
| Explain this helper | Inputs, outputs and side effects |
| Explain lines 12–25 one by one | Numbered English walkthrough |

## Install once per machine

From this checkout on macOS or Linux, run the following with your normal user account. This links the master copy. Keep the checkout in place. If the destination already exists, inspect it before changing anything.

```sh
mkdir -p "$HOME/.agents/skills"
target="$HOME/.agents/skills/codebase-companion"
if [ ! -e "$target" ] && [ ! -L "$target" ]; then
  ln -s "$PWD/skills/codebase-companion" "$target"
fi
```

Alternatively copy the entire codebase-companion folder into your personal .agents/skills directory. Restart Codex if discovery needs refreshing. In new cloud environments include the ai-skills checkout and run the same setup from its root during installation. A personal link on one machine does not sync elsewhere. A repository-specific alternative is to copy the folder under .agents/skills in that repository.

## ChatGPT web and mobile

In a ChatGPT Project, paste [these instructions](integrations/chatgpt/project-instructions.md) in Project settings. Open that same Project on mobile. If your account offers Skills, upload codebase-companion.zip via Plugins → Skills → Add instead. Grant access separately through the GitHub app where available or upload the relevant sanitized files. Name the repo in your question. Refresh copied instructions and uploaded snapshots after changes.

## Maintenance

Edit [SKILL.md](skills/codebase-companion/SKILL.md) first. Regenerate the Project copy from the repository root with the command below.

```sh
sed '1,/^---$/d' skills/codebase-companion/SKILL.md > integrations/chatgpt/project-instructions.md
```

See [manual acceptance cases](examples.md). This skill is instruction-only. Read-only behavior is a model instruction, not a permission boundary. Use a read-only workspace when enforcement matters.
