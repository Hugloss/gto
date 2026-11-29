# AGENTS.md — QuickGTO

> Repository-wide instructions for coding agents. This is a **public, local Monte Carlo poker-equity and strategy-learning application**, with a command-line tool and Streamlit UI. It is **not** a production poker-bot, gambling/autoclicking system, verified game-theoretic optimal solver, or source of private gameplay data. Read [README.md](README.md) before changing behavior.

## Mission and real module owners

| File | Owns | Keep distinct |
| --- | --- | --- |
| `gto_helper.py` | Card parsing, poker evaluation/equity estimates, opponent ranges, strict-mode thresholds, EV comparisons, histogram, solver demonstrations, local defaults and CSV history | Streamlit presentation and production game-client integration |
| `app.py` | Streamlit interface, card pickers, visualization, training modes and Plotly graphs | Independent second implementation of game rules or equity calculations |
| `defaults.json` | Example user-editable preferences | Local secrets, user account data, source of test correctness or calibrated decision thresholds |
| `strategy_packs.json` | Example scenario/strategy pack inputs | Proved GTO equilibrium strategy for all game states |
| `.streamlit/config.toml` | Display settings for the public demo | API credentials or privileged runner configuration |
| `gto_history.csv` | Existing example/history file | Real private hands or appended user telemetry in Git |

No separate general-purpose ML model trainer or data-index implementation belongs here. If a future domain engine consumes results, use a versioned export/adapter rather than copying all strategy math.

## Card, decision and probabilistic correctness

1. **Input identity.** Parse two-card hero hand and 0/3/4/5 board cards with valid rank/suit tokens; reject duplicates, missing cards, invalid street sizes and impossible combinations before evaluation.
2. **Game variations.** Hold'em and Short Deck have different deck/ranking/outcome rules where applicable. Keep the mode explicit and test examples independently rather than reusing full-deck assumptions silently.
3. **Monte Carlo equity is an estimate**, not an exact proof of winning percentage, true opponent range, positive bankroll outcome or a game-theoretic optimal action. Report iterations, seed/reproducibility assumptions, sampling uncertainty and eligible opponent count.
4. **Pot/stack arithmetic.** Calling price, pot odds, rake assumptions (if any), minimum raises, all-in/stack caps and fold/check legality must be validated before any EV-based recommendation. A mathematically high EV action is not legal unless game-state rules allow it.
5. **Strict mode thresholds** such as 0.65/0.40 are user-configurable *heuristics*, not evidence-backed universal recommendations. Keep them independent of the EV mode and document any intentional change.
6. **Equilibrium** is a demo solver mode with known limits; don't claim exploitability bounds, a full Nash solution or validated GTO precision without independent convergence and game-tree proof.
7. **Ranges and packs** need clear support/weighting, allowed cards, scenario, game type and origin. Reject invalid pack values rather than silently normalizing them to a plausible-looking policy.
8. **Uncertainty and safety.** A failed card parse, uninitialized solver, incomplete result or invalid model assumption must lead to an error/abstention, not a forced `RAISE/CHECK/FOLD` recommendation.
9. **Benchmark fairness.** Compare equity/EV candidates on identical fictional hands, range definitions, seeds, iterations and CPU constraints. A single favorable pot is not a calibrated performance claim.
10. **Never automate real wagers.** This application is for offline/manual education. No automatic live poker site interaction, hidden opponent cards, screen scraping, betting, account access or unrestricted action triggers.

## Application state, privacy and persistence

- `app.py` is responsible for Streamlit state, widget validation, navigation, visualizations and user feedback. Do not add a second copy of game logic to UI callbacks.
- `gto_helper.py` is the calculation source. Keep display-only changes from modifying range probabilities, legal-action rules or expected-value output.
- Preferences in `~/.gto_defaults.json` are **local**; tests must use a temporary home/config file so they never overwrite a developer's actual settings.
- Session CSV logging and chart exports may contain gameplay patterns or real hand notes. Do not commit real game history or silently enable shared telemetry. Existing tracked `gto_history.csv` must be treated as repository content, not live data storage.
- Keep all provider tokens, private user captures, account IDs, bankroll details, screenshots, and raw poker client files outside this public repository.
- Prefer small deterministic fictional fixtures and complete source/game-mode attribution in reports.

## Dependencies and testing

The README lists Python 3 and `cython`, `streamlit`, `eval7`, `numpy`, **`pandas`**, `plotly`. The UI imports `pandas` directly and requires it for a clean Streamlit installation; check actual optional CLI dependencies separately. Do not introduce a new mandatory CUDA/YOLO/LLM runtime merely for a Monte Carlo calculator.

Documented manual entrypoints:

```sh
python gto_helper.py
streamlit run app.py
```

There is no checked-in complete test suite or `pyproject.toml` today. When changing behavior, first create small, isolated tests for rank evaluation, duplicate-card refusal, legal action/price calculation, range weights, degenerate inputs and reproducible simulation where feasible. Do not run a long, expensive solver search just to change docs.

For strictly documentation-only PRs, verify links and project structure locally; `[skip ci]` is acceptable only if no executable code, thresholds, data, settings or workflow behavior changed. A skipped check is not a test pass.

## Public repository and cross-project routing

Do not add confidential projects or private gameplay investigations to public issues, commits, docs or fixtures. Other repositories may own their own screenshot detection, live state and domain simulation, but **this** project's public contract is an educational local calculator, not a bridge into any private product or runtime. There is no reason to create a new dataset index, machine-learning training engine or agent orchestrator here.

## Before a PR

- Is the change in the correct calculator/UI/config owner with no parallel decision implementation?
- Are all cards/legal actions validated, and do Hold'em/Short Deck differences remain correct?
- Have you separated estimates, heuristics and verified optimality claims?
- Are tests for exact behavior and error paths real and repeatable, with current and changed versions compared fairly?
- Are player data, local defaults and history protected from accidental Git commits?
- Are dependency lists, manual instructions and actual checked-in code kept consistent?
