# AI Newsroom Agent Configs

### Sanitized templates for giving agents a clear editorial workflow

> **Text status:** public template pack. These files are not the private project instructions. They are cleaned, reusable shapes for new AI-assisted editorial systems. Companion to the [AI-native Newsroom](https://github.com/SoulAtelier/ai-native-newsroom) framework.

Agents do not need mystical prompts. They need a clear operating contract.

This repository contains the minimal set of files to give an agent before asking it to help build or run a topic-specific AI news scout. Fork it (**Use this template**), fill in your domain, and point your agent at it.

## Why configs matter

A generic agent sees a stream of pages and guesses. A configured editorial agent sees:

- the domain promise;
- the audience;
- trusted and untrusted sources;
- taxonomy;
- triage rules;
- quality gates;
- publication rules;
- knowledge promotion rules;
- examples of good and bad decisions.

That is the difference between “summarize this” and “operate inside this editorial system.”

## Repository structure

```text
ai-newsroom-agent-configs/
├── README.md
├── README.ru.md                       ← Russian version (planned)
├── AGENTS.template.md                  ← the agent operating contract
├── templates/
│   ├── DOMAIN_BRIEF.template.yml       ← promise · audience · scope · tone
│   ├── SOURCE_REGISTRY.template.csv    ← sources by trust level
│   ├── TRIAGE_RULES.template.yml       ← domain fit · categories · actions
│   ├── PUBLISHING_GUARDS.template.yml  ← block · hold · recapture
│   ├── KNOWLEDGE_LOOP.template.md      ← rating · promotion · synthesis
│   └── .env.example                    ← variable names, no secrets
└── examples/
    ├── home-cooking-scout.domain.yml
    ├── strength-training-scout.domain.yml
    └── cybersecurity-scout.domain.yml
```

## Agent workflow

```mermaid
flowchart TD
    TASK["Human task"]
    AG["AGENTS.md<br/>operating contract"]
    DB["DOMAIN_BRIEF.yml<br/>promise · audience · scope"]
    SR["SOURCE_REGISTRY.csv<br/>trusted · discovery · reject"]
    TR["TRIAGE_RULES.yml<br/>domain fit · categories · actions"]
    PG["PUBLISHING_GUARDS.yml<br/>block · hold · recapture"]
    KL["KNOWLEDGE_LOOP.md<br/>rating · promotion · synthesis"]
    OUT["Agent output<br/>publish · file-only · hold · drop"]

    TASK --> AG
    AG --> DB
    AG --> SR
    AG --> TR
    AG --> PG
    AG --> KL
    DB --> OUT
    SR --> OUT
    TR --> OUT
    PG --> OUT
    KL --> OUT

    classDef source fill:#ece9e1,stroke:#c2b89e,color:#2b2b2b
    classDef agent fill:#dbe2e9,stroke:#9fb3c0,color:#2b2b2b
    classDef rule fill:#e3ebd5,stroke:#a3bd86,color:#2b2b2b
    classDef out fill:#e2ddee,stroke:#a99ec4,color:#2b2b2b
    class TASK source
    class AG agent
    class DB,SR,TR,PG,KL rule
    class OUT out
```

## What each file does

| File | Purpose |
|---|---|
| `AGENTS.template.md` | tells the agent how to work in this repository |
| `DOMAIN_BRIEF.template.yml` | defines the promise, audience, boundaries, and tone |
| `SOURCE_REGISTRY.template.csv` | lists sources and their trust level |
| `TRIAGE_RULES.template.yml` | maps candidates to publish / file-only / hold / drop |
| `PUBLISHING_GUARDS.template.yml` | defines output safety and quality checks |
| `KNOWLEDGE_LOOP.template.md` | explains how published material becomes durable knowledge |
| `.env.example` | documents environment variable names without secrets |

## Design rule

Keep global agent instructions short. Put domain expertise in files. Put dangerous actions behind review. Put stable rules in templates. Put examples next to the rules they illustrate.

## How to start

1. Click **Use this template** to create a new repository.
2. Fill `templates/DOMAIN_BRIEF.template.yml` first.
3. Add 10–30 sources to `templates/SOURCE_REGISTRY.template.csv`.
4. Define `templates/TRIAGE_RULES.template.yml` with concrete examples.
5. Add guard rules before connecting a public channel.
6. Ask an agent to run a dry review on 20 saved candidates.
7. Only then move toward automated publishing.

For the full method behind these configs, see the [AI-native Newsroom](https://github.com/SoulAtelier/ai-native-newsroom) framework and its [build guide](https://github.com/SoulAtelier/ai-native-newsroom/blob/main/GUIDE.md).

## License

See the [`LICENSE`](LICENSE) file in this repository.
