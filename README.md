## Phil Ruff · @paruff

I build open-source platform engineering tools for small teams that work with
AI coding agents, and I build them in public. Each stack is small enough to
run on a laptop, does one job, and states what it doesn't do yet.

### The uFawkes suite

The suite lives in the [uFawkes](https://github.com/uFawkes) organization.
Every repo below is generated from **uFawkesAI** and develops inside its
devcontainer, `ghcr.io/paruff/fawkes-space`.

| Repo | What it is | Where it is |
|---|---|---|
| [🤖 uFawkesAI](https://github.com/uFawkes/uFawkesAI) | Template for AI-native development that implements the six stages of Anthropic's AI-Native SDLC Playbook: one config for Claude Code, OpenCode, Codex and Gemini CLI; an `intent → spec → plan` chain checked in CI; agent evals that gate merges; and the shared devcontainer image | `v3.2.0` |
| [📊 uFawkesObs](https://github.com/uFawkes/uFawkesObs) | Docker Compose observability stack: OpenTelemetry, Prometheus, Loki, Tempo, Alertmanager, Alloy and Grafana, started with `make up`. It is the telemetry base that delivery (DORA) measurement is built on | `v1.1.0` |
| [🔧 uFawkesPipe](https://github.com/uFawkes/uFawkesPipe) | Woodpecker CI pipeline contract for any language: Cloud Native Buildpacks builds, SonarQube, Trivy and Gitleaks scans, DefectDojo, and the security plane merged in from uFawkesSec | `v3.1.1` |
| [🛠️ uFawkesDevX](https://github.com/uFawkes/uFawkesDevX) | Developer experience plane: Coder workspaces, a Backstage catalog, the Score workload service and Cookiecutter golden-path templates | `v1.4.0` |
| [🥋 uFawkesDojo](https://github.com/uFawkes/uFawkesDojo) | Belt-level platform engineering curriculum, White to Black belt; each lab is built on a released stack. Live at [dojo.ufawkes.dev](https://dojo.ufawkes.dev) | `0.2.0` |
| [🦅 fawkes](https://github.com/uFawkes/fawkes) | Kubernetes internal delivery platform (Tekton, Argo CD, Grafana) for teams that outgrow Compose | Alpha since 2026-12-08, heading to Beta |

The organization also holds the golden-path example services
([Python](https://github.com/uFawkes/python-fawkes-path),
[Java](https://github.com/uFawkes/java-fawkes-path) and
[Node.js](https://github.com/uFawkes/nodejs-fawkes-path)) with their GitOps
repos, and [prei](https://github.com/uFawkes/prei), analytics for screening,
underwriting and tracking buy-and-hold rental properties with public data.

[ufawkes.dev](https://ufawkes.dev) has a page for each stack, the
[compatibility matrix](https://ufawkes.dev/compatibility/) of which versions
were tested together, and a live [release status](https://ufawkes.dev/status/).

### Other projects

- [learn-languages](https://github.com/paruff/learn-languages): a CEFR-aligned,
  offline-capable platform for learning European Portuguese, with SM-2 spaced
  repetition.
- [integral-education](https://github.com/paruff/integral-education): a
  mastery-based AQAL learning platform, 68 modules across all quadrants,
  levels, lines, states and types.
- [risk-parity-compass](https://github.com/paruff/risk-parity-compass): a risk
  parity rebalancing and retirement drawdown planner that runs in your
  browser. Educational, not financial advice.
- [Media-Refinery](https://github.com/paruff/Media-Refinery): a self-hosted
  media normalizer that converts music, audiobooks, movies, TV and ebooks to
  one verified format per type and publishes to Plex, Jellyfin,
  Audiobookshelf and Calibre.

### How I work

Releases are gate-driven, not date-driven: a stack ships when its acceptance
criteria pass, and a claim that can't be verified gets removed instead of
rushed. AI agents implement; I decide and review.

**Based in Óbidos, Portugal 🇵🇹**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-phil--ruff-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/phil-ruff)
[![ufawkes.dev](https://img.shields.io/badge/ufawkes.dev-platform%20engineering-1e2327?style=flat-square)](https://ufawkes.dev)
