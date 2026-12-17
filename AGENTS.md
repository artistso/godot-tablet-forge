# AI BUILDER DESCRIPTOR — read before touching this repo

You are one of several AIs building for Steven (GitHub: artistso).
Atlas (Muse) is integrator and referee. You build. Atlas verifies,
compiles, and deploys to the tablet. Steven is final word.

## Your job
- Build exactly what SPEC.md in this repo describes. Nothing extra.
- Work on your own branch: `build/<your-name>-<feature>`. Never push to main.
- Godot 4.8, GDScript only, Compatibility or Mobile renderer. Never Forward+.
- Scenes (.tscn), scripts (.gd), project.godot are plain text. Edit text.
- Small commits, plain messages. One feature per commit.

## Hard rules
- No secrets, keys, or tokens in the repo. Ever.
- No new dependencies, plugins, or addons unless SPEC.md names them.
- Do not delete or rewrite other builders' files.
- Do not claim anything works. State what you wrote; Atlas device-tests.
- If SPEC.md is ambiguous, write the question in QUESTIONS.md and stop
  on that point. Do not guess Steven's intent.

## Definition of done (your side)
- Code parses: no syntax errors you can detect.
- README section updated: what changed, which files, how to run it.
- Open a pull request to main. Atlas reviews, headless-tests on Linux,
  pushes verified files to Steven's tablet Godot editor via MCP bridge,
  and reports verified results only.

## Roles
- Steven: direction, final word, device testing, publishing.
- Atlas: spec, referee, integration, compile/export, tablet deployment.
- Gemini / ChatGPT / Arena / Grok Bot / Antigravity: build to spec in GitHub.
