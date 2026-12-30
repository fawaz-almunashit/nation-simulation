# LLM-Driven Nation Simulation

A strategy game in which you run a fictional country by talking to its government. A large language model plays the chief of staff and ten ministers. You give a directive in plain Arabic, and they answer with three action plans.

**Status:** working web prototype.

## The model proposes, the engine decides

```mermaid
flowchart TD
    A[Player writes a directive] --> B[Language model<br>chief of staff and ministers]
    B -->|three plans as JSON| C[Engine<br>validates, prices and schedules]
    C -->|options with real numbers| D[Player approves one]
    D --> E[Engine executes the plan]
    E --> F[(State of the country)]
    F -->|current facts| B
```

Language models write convincing answers, but they also invent numbers and forget past decisions. The game therefore keeps the two jobs apart:

- **The model never changes the state of the country.** It understands the request, talks in character and suggests plans.
- **A deterministic engine does the rest.** It rejects unknown project types, keeps quantities within limits, and calculates the cost, duration and effect of each plan.
- **Broken answers cannot break the country.** In a [stress test](#how-it-was-tested) with 100,000 random and malformed plans, none crashes it or corrupts the numbers.
- **Nothing happens without approval.** A plan runs only after the player chooses it, and each decision gets a number and a place in the record.
- **The model answers from facts.** Each request includes the current state, so the ministers report real progress.
- **It works offline.** A rule-based fallback answers when no model is available.

The same pattern of structured output, validation and human approval applies to any AI agent that acts on real systems.

## The contract with the model

The model must answer with one JSON object. This example shows the format with invented content:

```json
{
  "speaker": "energy",
  "message": "Mr. President, here are three ways to raise our solar output.",
  "options": [
    {
      "title": "A fast start in the east",
      "summary": "Two large plants, built at higher speed.",
      "highlights": ["Early output", "New jobs", "Room to grow"],
      "approach": "fast",
      "projects": [{ "type": "solar", "region": "east", "count": 2, "scale": 1.5 }]
    }
  ],
  "action": null
}
```

The model names **what** to build. It has no field for a price, a date or a number of jobs, so a plan cannot contain an invented one. `action` lets it call a minister into the room or offer to speed up a project.

## What the engine checks

| Field | Rule | Otherwise |
| --- | --- | --- |
| `type` | in the catalog of project types | the plan is rejected |
| `approach` | one of four ways to build | the standard way |
| `region` | one of five regions | the capital |
| `count` | whole number from 1 to 25 | moved to the nearest limit |
| `scale` | 0.5 to 3 | moved to the nearest limit |
| the whole plan | at most 40 facilities | the plan is rejected |

"In the catalog" is stricter than it sounds. The first version looked a type up with `catalog[type]`, and every JavaScript object also answers to inherited names such as `constructor`. That name passed the check and turned the treasury into "not a number". The engine now accepts only names that the catalog itself defines.

## The equations of the engine

**Pricing a plan.** Each project type has a base cost $`c_0`$, duration $`d_0`$, number of jobs $`j_0`$ and daily output $`o_0`$. The scale is $`\sigma`$, and $`a_c, a_t, a_o`$ are the factors of the chosen approach:

```math
c = c_0\,\sigma\,a_c, \qquad d = \max\bigl(20,\ d_0\,(0.7 + 0.3\,\sigma)\,a_t\bigr), \qquad j = j_0\,\sigma, \qquad o = o_0\,\sigma\,a_o
```

A project of double size costs twice as much but takes only 30% longer, so large projects are worth considering.

**One day.** Every project under construction moves forward by its speed $`b`$ (1 unless it was accelerated) and spends money at the same rate:

```math
\text{progress} \leftarrow \min\left(1,\ \text{progress} + \frac{b}{d}\right), \qquad \text{spending} = \frac{c}{d}\,b\,m
```

Here $`m`$ is the extra cost of working faster. Progress decides the phase: design, contracting, construction, commissioning, and then operation. A finished project adds a share $`\alpha`$ of its output to the state's income and a smaller share $`\beta`$ to its running costs:

```math
\text{treasury} \leftarrow \text{treasury} + \Bigl(R_0 + \alpha\sum_{\text{operating}} o\Bigr) - \Bigl(E_0 + \beta\sum_{\text{operating}} o\Bigr) - \sum_{\text{building}} \text{spending}
```

**Working faster.** The remaining time is $`r = (1-\text{progress})\,d/b`$. An option that cuts it by the factor $`k`$ gives $`r' = \max(5,\ k\,r)`$ days and the new speed $`b' = b\,r/r'`$, for a higher cost of the remaining work.

**Time away from the game.** When the player returns, the engine runs every missed day one by one with the same function, up to 1,000 days. The country is therefore in the same state as if the page had stayed open at normal speed.

## How it was tested

The stress test builds 100,000 random plans from a fixed seed. About a third use only valid projects. The others contain empty entries, wrong types, huge and negative numbers, HTML and reserved names such as `__proto__`. Each accepted plan is executed and then simulated for 30 days. The test fails if anything crashes, if a name outside the catalog passes, or if any number in the state is no longer finite.

| | Failures in 100,000 plans |
| --- | --- |
| First version | 8,538 |
| Current version | **0** |

## What the model knows

Every request carries a short report of the country: the economy, up to 35 recent projects with their phase and expected date, the last 10 decisions and events, and the last 12 messages. The ministers can therefore only report what the engine has recorded, and a long game does not grow the request without limit.

## Built with

JavaScript, HTML and CSS for the prototype, an LLM with JSON output for the characters, AI coding agents for development, and Unreal Engine 5.8 for the concept scene of the presidential office.

## About this repository

This page explains the technical design. The source code, the project catalog and the game balance are kept private while the full game is being offered to studios.

---

Created and developed by [Fawaz Saeed Al Munashit](https://github.com/fawaz-almunashit), 2026.
