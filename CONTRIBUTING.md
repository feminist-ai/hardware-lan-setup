# Contributing

This guide stays useful if more people build things with it and then share their experiences. Every contribution is welcome.

## Ways to contribute

- **Fix something stale.** Part numbers, commands, and version numbers age fast. If a command fails, fix it and note the date.
- **Document your build** using the template below, even a partial one can help others get started.
- **Add a use case** you actually ran at a party.
- **Open an issue** for anything you're unsure about, including "does this still work?"

## Style notes

- Write for someone who has never built a PC. Define jargon on first use (or add it to the glossary in the README).
- **Separate instructions from stories.** Prescriptive steps first; personal experience in a `> 📝 **What happened to us:**` callout.
- Test your commands before committing them, and note which platform you tested on.
- Photos: top-down case shots and labeled connector close-ups are the most useful. Write alt text.

## Build report template

Copy this into `docs/builds/<your-computer-or-party-name>.md`:

```markdown
# Build: <short name, e.g. "party machine 2026">

- **Date:**
- **Purpose:** (models you want to run, party or personal)
- **Budget:**

| Component | What you chose | Price |
| --- | --- | --- |
| GPU | | |
| CPU | | |
| Motherboard | | |
| RAM | | |
| Storage | | |
| Cooler | | |
| Case | | |
| PSU | | |
| Other | | |

## Compatibility checks

(Ticked the checklist from [01 · Buying](../01-buying.md)? What went well? What didn't?)

## Build notes

(What was easy, what was hard, what you'd do differently.)

## Software

(OS, driver, CUDA/ROCm/GPU software names and versions, Python env (if used), what you serve.)

## Results

(Models it runs, rough speed, surprises.)

## What I'd tell someone getting started
```

## Questions?

Open an issue, or reach out via [email](mailto:organizers@feministai.party).
