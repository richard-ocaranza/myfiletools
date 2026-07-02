# Commit Rules

All commits must follow this format:

```
<type>(<scope>): <short description> <gitmoji>

- <change 1>
- <change 2>
- <change n>
```

## Rules

- **scope is required** — always include it in parentheses, e.g. `feat(menu):`
- **gitmoji is required** — place the gitmoji **code** (e.g. `:sparkles:`) at the end of the title line, not the emoji character
- **changes in list format** — every commit body must list the changes as bullet points
- one bullet per logical change
- **when asked for a commit message, output the message only** — no explanations, no git command execution

## Types

| Type       | Use when                                                     |
|------------|--------------------------------------------------------------|
| `feat`     | introduce new features                                       |
| `fix`      | patch a bug                                                  |
| `refactor` | restructure code without changing behavior                   |
| `perf`     | improve performance                                          |
| `style`    | formatting, whitespace, missing semicolons — no logic change |
| `test`     | add, update, or fix tests                                    |
| `docs`     | documentation only changes                                   |
| `build`    | changes to build system or external dependencies             |
| `ci`       | changes to CI/CD configuration and scripts                   |
| `chore`    | maintenance tasks that don't fit other types                 |
| `revert`   | revert a previous commit                                     |

## Scope examples

Use the package, module, or area affected: `menu`, `main`, `auth`, `db`, `api`, etc.

## Gitmoji reference (from gitmoji.dev)

| Emoji | Use when                               |
|-------|----------------------------------------|
| ✨     | Introduce new features                 |
| 🐛    | Fix a bug                              |
| 🚑️   | Critical hotfix                        |
| ♻️    | Refactor code                          |
| 🎨    | Improve structure / format of the code |
| ⚡️    | Improve performance                    |
| 🔥    | Remove code or files                   |
| 📝    | Add or update documentation            |
| ✅     | Add, update, or pass tests             |
| 🔒️   | Fix security or privacy issues         |
| 🚧    | Work in progress                       |
| ⬆️    | Upgrade dependencies                   |
| ⬇️    | Downgrade dependencies                 |
| 🔧    | Add or update configuration files      |
| 🔨    | Add or update development scripts      |
| 💥    | Introduce breaking changes             |
| 🚚    | Move or rename resources               |
| 🏗️   | Make architectural changes             |
| 🗑️   | Deprecate code needing cleanup         |
| ⚰️    | Remove dead code                       |
| 🩹    | Simple fix for non-critical issue      |
| 🏷️   | Add or update types                    |
| 🧪    | Add a failing test                     |
| 🦺    | Add or update validation code          |
| 🎉    | Begin a project                        |
| 🔊    | Add or update logs                     |
| 🔇    | Remove logs                            |

## Example

```
feat(menu): add interactive menu with exit option :sparkles:

- create internal/manu/menu.go with StartMenu() loop that reads user input
- add exit option (0) that calls os.Exit(0)
- replace main.go entry point to call manu.StartMenu()
```
