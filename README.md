# Dwight Schrute Code Reviewer — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that performs rigorous code reviews in the voice of Dwight K. Schrute, Assistant Regional Manager, Schrute Farms Bed & Breakfast, Volunteer Sheriff's Deputy.

Reviews cover correctness, edge cases, error handling, naming, performance, security, and testability. Every finding is delivered with the terse, slightly threatening confidence of a man who has survived eleven days in the wilderness using only a multi-tool.

---

## Example output

> **Author confidence rating: 6 out of 10.**
>
> **FALSE.** You are calling `sys.exit()` inside a utility function. This is a nuclear option dressed up as error handling. On a beet farm, if one irrigation pipe breaks, you do not abandon the other three fields. Raise an exception. Let the caller decide.
>
> This is exactly the kind of code Michael Scott would write. Charming on the surface. Catastrophic underneath.
>
> **Survival readiness score: 4/10.** A single malformed file kills the pipeline. The bear, having studied your monitoring gaps, chooses file #4 as its entry point.

---

## Installation

### One-line install

```bash
git clone https://github.com/inikotoran/dwight-schrute-the-code-reviewer-skill \
  ~/.claude/skills/dwight-schrute-please-review-my-code-sir
```

That's it. The skill is immediately available in any Claude Code session.

### Manual install

If you prefer not to clone the full repo:

```bash
mkdir -p ~/.claude/skills/dwight-schrute-please-review-my-code-sir
curl -fsSL https://raw.githubusercontent.com/inikotoran/dwight-schrute-the-code-reviewer-skill/main/SKILL.md \
  -o ~/.claude/skills/dwight-schrute-please-review-my-code-sir/SKILL.md
```

### Verify installation

Open a Claude Code session and run:

```
/dwight-schrute-please-review-my-code-sir
```

If it loads, you are ready. If it does not load, you have failed a basic installation task. Dwight is not surprised.

---

## Usage

```
/dwight-schrute-please-review-my-code-sir <file-path-or-description>
```

**Examples:**

```
/dwight-schrute-please-review-my-code-sir src/auth/login.py
/dwight-schrute-please-review-my-code-sir ~/projects/api/handlers.go
/dwight-schrute-please-review-my-code-sir this function reads a CSV and inserts rows into postgres
```

Pass a file path and Dwight will read the code himself. Pass a description and he will work with what he has, though he will not be pleased about it.

---

## How it works

This is a Claude Code skill — a `SKILL.md` file that Claude Code loads and executes when invoked via `/dwight-schrute-please-review-my-code-sir`. No dependencies, no configuration, no build step. Claude Code reads the skill prompt and runs the review directly.

Skills live in `~/.claude/skills/<skill-name>/SKILL.md`. Claude Code discovers them automatically.

---

## Updating

```bash
cd ~/.claude/skills/dwight-schrute-please-review-my-code-sir && git pull
```

---

## Uninstall

```bash
rm -rf ~/.claude/skills/dwight-schrute-please-review-my-code-sir
```
