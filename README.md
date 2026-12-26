![Tariq Sumatri — cybersecurity, cloud security and OSINT: an animated terminal boot sequence where ghaudit, llmrev and ghostrecon audit this profile](assets/banner-terminal.svg)

# Cybersecurity, Cloud Security & OSINT — Tariq Sumatri

I'm a cybersecurity consultant working across **cloud security, network security, OS hardening, OSINT and threat intelligence**, and I publish small, readable open-source tools for **GitHub Actions security** and **LLM/agent security**. Fifteen years in IT and security, Cisco and Google certified, and everything here is plain Python you can clone and run in one command — no install step, no dependencies.

![15+ years in IT and security](https://img.shields.io/badge/Experience-15%2B%20years-0B7285?style=flat-square)
![Cisco certified](https://img.shields.io/badge/Cisco-Certified-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Google certified](https://img.shields.io/badge/Google-Certified-4285F4?style=flat-square&logo=google&logoColor=white)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Security](https://img.shields.io/badge/Security-0B7285?style=flat-square)
![Profile views](https://komarev.com/ghpvc/?username=tariqsumatri82&style=flat-square&color=0B7285&label=Profile%20views)

---

## Open-source tools

| Tool | What it does | Run it |
| --- | --- | --- |
| **[ghostrecon-ai](https://github.com/tariqsumatri82/ghostrecon-ai)** — OSINT username checker | Checks whether a username exists across 122 platforms whose checks were each verified against the live web. Reports `found`, `not found` or `unknown` instead of guessing. Python standard library only. | `python3 ghostrecon.py -u <username>` |
| **[gha-security-auditor](https://github.com/tariqsumatri82/gha-security-auditor)** — `ghaudit` 0.1.0 | Audits your GitHub Actions workflows for security problems: 7 checks (GHA01–GHA07), each finding pointing at the exact line in the YAML. | `python3 ghaudit.py --repo .` |
| **[llm-agent-security-review](https://github.com/tariqsumatri82/llm-agent-security-review)** — `llmrev` 0.1.0 | Reviews LLM and agent code against a versioned checklist: 12 checks (R01–R12), from secrets in prompts and unbounded tool permissions to model output reaching a shell. | `python3 llmrev.py scan ./your-app` |

Each repository's README has the full flag list, sample output from a real run, and the rule catalogue. `cybersecurity-roadmap-2026` is a reading path rather than a tool, so it is in the next section.

---

## My tools audit me first

Before anything on this profile ships, the tools run on themselves: `ghaudit` audits this account's own GitHub Actions workflows, `llmrev` reviews its own code, and `ghostrecon` checks my own handle — all three on every push.

[![ghaudit self-audit: passing](https://github.com/tariqsumatri82/gha-security-auditor/actions/workflows/self-audit.yml/badge.svg)](https://github.com/tariqsumatri82/gha-security-auditor/actions/workflows/self-audit.yml) [![llmrev self-audit: passing](https://github.com/tariqsumatri82/llm-agent-security-review/actions/workflows/self-audit.yml/badge.svg)](https://github.com/tariqsumatri82/llm-agent-security-review/actions/workflows/self-audit.yml)

`ghostrecon` on `tariqsumatri82`, read live from [osint/self-check.json](https://github.com/tariqsumatri82/ghostrecon-ai/blob/main/osint/self-check.json):

[![ghostrecon: 122 platforms checked for tariqsumatri82](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ftariqsumatri82%2Fghostrecon-ai%2Fmain%2Fosint%2Fself-check.json&query=%24.handles%5B0%5D.checked&label=ghostrecon%20platforms&color=0B7285&style=flat-square)](https://github.com/tariqsumatri82/ghostrecon-ai/blob/main/osint/self-check.json) [![ghostrecon: 6 platforms found for tariqsumatri82](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ftariqsumatri82%2Fghostrecon-ai%2Fmain%2Fosint%2Fself-check.json&query=%24.handles%5B0%5D.found&label=ghostrecon%20found&color=39D353&style=flat-square)](https://github.com/tariqsumatri82/ghostrecon-ai/blob/main/osint/self-check.json) [![ghostrecon: 15 platforms unknown for tariqsumatri82](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ftariqsumatri82%2Fghostrecon-ai%2Fmain%2Fosint%2Fself-check.json&query=%24.handles%5B0%5D.unknown&label=ghostrecon%20unknown&color=D29922&style=flat-square)](https://github.com/tariqsumatri82/ghostrecon-ai/blob/main/osint/self-check.json)

These are the tools' real results on my own accounts, not a demo: 6 of the 122 platforms matched `tariqsumatri82`, and the 15 that answered inconclusively are counted as `unknown` rather than guessed.

---

## Proof, not promises

Live numbers, checked on 2026-12-12 — every one of them is visible on the repository page:

- **`cybersecurity-roadmap-2026`** — 18 stars, 7 forks, 13 topic tags, every link checked by a script in the repo.
- **`ghostrecon-ai`** — 122 web-verified platform checks, 23 unit tests passing.
- **`gha-security-auditor` (`ghaudit` 0.1.0)** — 7 checks (GHA01–GHA07), 65 unit tests passing, CI green.
- **`llm-agent-security-review` (`llmrev` 0.1.0)** — 12 checks (R01–R12), 61 unit tests passing, CI green.
- **7 followers** on this profile.

Nothing above is a projection. Where a number is missing, it is because the thing does not exist yet.

---

## GitHub activity

![Tariq's GitHub stats](https://github-readme-stats.vercel.app/api?username=tariqsumatri82&show_icons=true&hide_rank=true&bg_color=0D1117&border_color=30363D&title_color=58A6FF&text_color=C9D1D9&icon_color=39D353)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=tariqsumatri82&layout=compact&langs_count=6&bg_color=0D1117&border_color=30363D&title_color=58A6FF&text_color=C9D1D9)

![Contribution snake animation generated from this profile's contribution graph](assets/github-snake-dark.svg)

Both cards count public repositories only. The snake is generated from this profile's contribution graph by [Platane/snk](https://github.com/Platane/snk).

---

## Start here

**1. You're new to cybersecurity and want a job-ready path.**
Start with **[cybersecurity-roadmap-2026](https://github.com/tariqsumatri82/cybersecurity-roadmap-2026)** — eight phases from the fundamentals to an entry-level interview, with a checkpoint at the end of each phase, hands-on exercises with the real commands, and free resources only. Fork it and tick off the checklist as you go.

**2. You ship code on GitHub or build with LLMs and want to know what's insecure.**
Run **[`ghaudit`](https://github.com/tariqsumatri82/gha-security-auditor)** over your workflows and **[`llmrev`](https://github.com/tariqsumatri82/llm-agent-security-review)** over your agent code. Both print file-and-line findings you can act on in the same minute, and both ship a JSON output for CI.

**3. You do OSINT, recon or investigations.**
Run **[`ghostrecon-ai`](https://github.com/tariqsumatri82/ghostrecon-ai)** — one command, no install, and an honest `unknown` when a platform answers inconclusively rather than a guess you would have to verify by hand.

**You need help hardening something you already run?** Open an issue on any repository and describe the environment. Cloud architecture review, identity and access control, network segmentation, Windows and Linux hardening, OSINT enrichment — that is the day job.

---

## Contact

- GitHub — [github.com/tariqsumatri82](https://github.com/tariqsumatri82): issues and pull requests are the fastest route.
- LinkedIn — [linkedin.com/in/tariqsumatri](https://www.linkedin.com/in/tariqsumatri/): quicker for work enquiries.
- Company page — [Cybersecurity @ Virtual Traders](https://www.linkedin.com/company/cybersecurity-virtualtraders).
- Company on GitHub — [github.com/virtualtradrs](https://github.com/virtualtradrs).

Everything published here is free to use under the licence in each repository, and any claim about a project is something you can check in the repository itself.
