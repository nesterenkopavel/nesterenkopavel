# Pavel Nesterenko

I work at the intersection of **creative operations, brand systems, and AI
tooling for agencies**. My focus is the unglamorous layer that makes creative
work repeatable: scoping, estimation, review states, feedback loops, and the
small tools that remove manual coordination.

Most of my work starts with a business constraint, not a framework: a proposal
that takes too long, a review that loses its decision history, a naming
workshop that collapses into one aesthetic. I build small, auditable systems
around those constraints, usually in Python, with an LLM where it genuinely
helps and plain deterministic code everywhere else.

## Selected projects

| Project | What it does | Stack |
| --- | --- | --- |
| [brand-namer](https://github.com/nesterenkopavel/brand-namer) | Brief-driven naming studio with four territories, linguistic scoring, DNS signals, and Markdown/JSON export. | Python, FastAPI, xAI |
| [scope-pilot](https://github.com/nesterenkopavel/scope-pilot) | Detailed AI brief decomposition into phases, roles, and hours, plus SQLite time tracking, burn rate, and margin forecast. | Python, FastAPI, SQLite, xAI |
| [editorial-pipeline](https://github.com/nesterenkopavel/editorial-pipeline) | Human-in-the-loop editorial workflow with a review state machine and an OpenAI-compatible gateway. | Python, SQLite, LiteLLM |
| [presale-estimator](https://github.com/nesterenkopavel/presale-estimator) | Fast, deterministic presale and tender estimates from a service catalog and rate card, with validation gates and proposal export. | Python |
| [client-pulse](https://github.com/nesterenkopavel/client-pulse) | Privacy-first customer feedback analytics: wave metrics, theme screening, PII guard, static dashboard. | Python, static HTML |

## How I work

* **Start with the decision, then the tool.** A dashboard is only useful if it
  changes what someone does on Monday.
* **Keep the model on a leash.** LLMs generate options and surface risks;
  deterministic code owns pricing, state, and the audit trail.
* **Make the output inspectable.** Every estimate, score, and review decision
  should be reproducible from explicit inputs.
* **Ship the smallest useful system.** A CLI and a single-page dashboard often
  beat a platform.

## Current focus

* Creative operations tooling for branding and design teams.
* AI-assisted scoping with human review and explicit assumptions.
* Brand systems that connect strategy, identity, and production.
* Small open-source utilities with tests, examples, and honest limitations.

Based in Buenos Aires. Working in English, Spanish, and Russian.
