# Model-mix: Paris weekend plan (multi-model consensus)

This repo is a small demo of generating a travel plan and then **iterating with multiple LLMs until they reach consensus**.

## What happened
1. A first-draft Paris weekend itinerary was generated.
2. Two subagents reviewed it in parallel:
   - **Gemini-3 Pro (Preview)**
   - **Claude Sonnet 4.5**
3. Their feedback was applied to produce a revised version.
4. Steps 2–3 were repeated (no more than 5 iterations) until both reviewers returned **AGREE**.

### What the models changed (examples)
- Reduced backtracking and improved geographic flow.
- Added realistic buffers (security lines, transit time).
- Clarified what needs timed entry / advance booking.
- Added season-aware sunset timing and made optional items explicitly optional.
- Added practical safety notes (common scams + pickpocket hotspots).

## Artifacts
- **Final itinerary:** [plan.md](./plan.md)
- **Review/iteration summary:** [discussion-summary.md](./discussion-summary.md)
- **Session log:** [session-log.md](./session-log.md)
- **Premium request count screenshot:** [📷 Screenshot 2026-02-04 at 20.11.07.png](./Screenshot%202026-02-04%20at%2020.11.07.png)

## Usage
Open [plan.md](./plan.md) and follow the schedule; swap in the listed options (Orsay vs Orangerie, Arc vs Montmartre dinner) based on energy, weather, and sunset time.
