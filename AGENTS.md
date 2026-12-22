# README Polisher for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

Rewrite a project README so a stranger can understand, install, and try the project in five minutes.

Use it when: Your README is a wall of text, or missing install and usage steps.

It produces: A polished README: one-line purpose, quickstart, usage examples, configuration, and contributing notes.

## Agent instructions

When a request matches this skill, follow the README Polisher for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Current README or project description
- How to install and run it
- Who the project is for
- License and support channel

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Lead with purpose

First two lines: what it does and who it is for; no history lesson first.

### 2. Write the quickstart

Copy-paste install and first-run commands, tested against the project's own docs.

### 3. Show, do not just tell

One small real example with expected output.

### 4. Document the knobs

Configuration options in a table: name, default, effect.

### 5. Close helpfully

Troubleshooting for the top failures, contributing steps, license.

## Output format

A polished README: one-line purpose, quickstart, usage examples, configuration, and contributing notes.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A polished README: one-line purpose, quickstart, usage examples, configuration, and contributing notes.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never invent commands, flags, or features the project does not have; mark gaps as TODO for the maintainer.
- Keep claims honest; no fake badges, download counts, or endorsements.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Basic (Biasa) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
