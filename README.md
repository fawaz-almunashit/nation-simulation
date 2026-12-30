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
- **Broken answers cannot break the country.** A stress test feeds the engine 100,000 random and malformed plans. The first version failed on 8,538 of them; after the validation fix, none crashes it or corrupts the numbers.
- **Nothing happens without approval.** A plan runs only after the player chooses it, and each decision gets a number and a place in the record.
- **The model answers from facts.** Each request includes the current state, so the ministers report real progress.
- **It works offline.** A rule-based fallback answers when no model is available.

The same pattern of structured output, validation and human approval applies to any AI agent that acts on real systems.

## Built with

JavaScript, HTML and CSS for the prototype, an LLM with JSON output for the characters, AI coding agents for development, and Unreal Engine 5.8 for the concept scene of the presidential office.

## About this repository

This is an overview. The source code is kept private while the full game is being offered to studios.

---

Created and developed by [Fawaz Saeed Al Munashit](https://github.com/fawaz-almunashit), 2026.
