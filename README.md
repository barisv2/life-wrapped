![Life Wrapped — illustrated Rick Rubin cover](https://repository-images.githubusercontent.com/1519506709/24d30f5a-15e9-4b6a-83fd-8da37d1775ce)

# Life Wrapped

**Your year in review. The highs, the lows, and everything in between.**

Life Wrapped is a reusable AI skill that turns your conversation history, memories, journals, and other records into an honest, deeply personal annual reflection.

Think Spotify Wrapped meets the reflective philosophy of Rick Rubin's *The Creative Act: A Way of Being*, but for an entire life rather than a listening history.

Not a highlight reel. Not a productivity report. Not another list of New Year's resolutions.

## What you get

- **The year in one sentence:** a title and the central tension of your year.
- **Month by month:** turning points, highlights, challenges, decisions, and unresolved problems.
- **The things that changed you:** how you evolved from the beginning of the year to the end.
- **On repeat:** recurring fears, mistakes, joys, and patterns you might have overlooked.
- **The person behind the work:** relationships, creativity, identity, curiosity, and everyday life.
- **The honest scorecard:** what you did well, what you could have done better, and what you did poorly.
- **The unfinished:** what you resolved, what you still carry, and what you can let go of.
- **What to carry forward:** what to continue, stop, and begin.
- **A letter to your future self:** a closing reflection and one meaningful question.

The result is a Wrapped-inspired experience with memorable chapters, meaningful statistics when supported by real data, timelines, and both highlights and lowlights.

## Getting started

### As an agent skill

The skill is self-contained in [SKILL.md](SKILL.md), using standard skill frontmatter and no external dependencies.

For a local Codex installation, clone this repository into your skills directory:

```bash
git clone https://github.com/barisv2/life-wrapped.git "${CODEX_HOME:-$HOME/.codex}/skills/life-wrapped"
```

Then ask:

> Use $life-wrapped to create my 2026 Life Wrapped. Review all available conversations and memories, especially my personal life. Be honest about both the good and the bad.

For other assistants that support skills, follow their skill-import instructions using SKILL.md.

### As a prompt

If your assistant doesn't support skills, copy the instructions in [SKILL.md](SKILL.md) into a chat, attach any relevant records, and ask for your year in review.

You can use it with any year, or a shorter period:

> Create my Life Wrapped for January through June 2027. Focus on relationships, personal growth, creativity, and recurring challenges.

> Review my 2025 using these conversation exports and journals. Tell me what changed, what I kept repeating, and what I still haven't resolved.

## Data and privacy

Life Wrapped does not provide direct access to your accounts or automatically retrieve your complete chat history. It works with the evidence your assistant can access, including exports you choose to provide.

For a richer review, you can optionally supply chat exports, personal notes, journals, or project conversations. The skill instructs the assistant to disclose gaps in coverage, avoid inventing facts or statistics, and distinguish observed events from interpretations.

**Do not upload your personal archives to this public repository.** Provide them privately to your chosen assistant and review its data-handling settings. The repository contains instructions only, not personal data, and the skill has no scripts or telemetry.

## Philosophy

A year is more than the things that went well. A meaningful review creates room for what hurt, what stayed unresolved, what quietly improved, and what mattered even when nobody was watching.

The aim is not to score a life. It is to notice it.

---

Independent project inspired by the format of Spotify Wrapped and the reflective themes of *The Creative Act*. Not affiliated with Spotify or Rick Rubin.
