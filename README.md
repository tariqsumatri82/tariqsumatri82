# Tariq Sumatri

**Cybersecurity consultant — cloud security, network security, OS hardening, OSINT and threat intelligence.**

**I also publish open-source security tooling in plain Python: an OSINT username checker, a GitHub Actions workflow security auditor, and an LLM/agent security review scanner. Standard library only — clone it and run it.**

IT Specialist and Cybersecurity Consultant with 15+ years of hands-on experience across cloud, operating system and network security. Cisco and Google certified. I harden infrastructure, reduce risk, and keep systems up.

![15+ years in IT and security](https://img.shields.io/badge/Experience-15%2B%20years-0B7285?style=flat-square)
![Cisco certified](https://img.shields.io/badge/Cisco-Certified-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Google certified](https://img.shields.io/badge/Google-Certified-4285F4?style=flat-square&logo=google&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-tariqsumatri82-181717?style=flat-square&logo=github&logoColor=white)

---

## What I do

- **Security consulting** — assess environments, find the real weaknesses, and turn findings into fixes that actually ship.
- **Cloud security** — cloud architecture review, identity and access control, secure configuration, logging and monitoring.
- **Network security** — firewalls, VPNs, segmentation and traffic analysis.
- **OS and endpoint hardening** — Windows and Linux hardening, patching and configuration discipline.
- **Risk mitigation and uptime** — cutting exposure on one side while keeping services available on the other.
- **OSINT and threat intelligence** — open-source intelligence collection and enrichment for recon and investigations.

I work end to end: scope the environment, map the attack surface, prioritise by real risk, implement the fix, then document what changed and why.

---

## Security focus areas

### Cloud security
Identity and access control, secure baseline configuration, network boundaries inside the cloud, and the logging needed to know when something changed. Most cloud incidents start with a permissive identity or a public endpoint, so that is where the review starts.

### Network security
Firewall and VPN configuration, segmentation, and reading the traffic to understand what each rule is really permitting. Security rules age badly — the job is removing the ones that no longer earn their place.

### Operating system hardening
Windows and Linux hardening: patching, service exposure, privilege management and configuration baseline drift. Uptime is part of the same job, because an unavailable system is a security problem too.

### OSINT and threat intelligence
Open-source intelligence collection for recon and investigations, and turning raw findings into something that supports a decision. A tool that produces 10,000 rows is not intelligence; the value is in the enrichment and the triage.

---

## How I work

1. **Scope** — agree what is in and out, and what "done" means.
2. **Map** — inventory the assets, exposures and dependencies before touching anything.
3. **Prioritise** — rank by real risk and business impact, not by scanner severity score.
4. **Fix** — implement the change, then verify it in place.
5. **Document** — leave behind the reasoning, so the next person can maintain it.

---

## Featured projects

| Project | What it is | Status |
| --- | --- | --- |
| **[cybersecurity-roadmap-2026](https://github.com/tariqsumatri82/cybersecurity-roadmap-2026)** | A complete step-by-step roadmap to become a cybersecurity professional, from zero to job ready. Free resources included. | Live and maintained |
| **[ghostrecon-ai](https://github.com/tariqsumatri82/ghostrecon-ai)** | A local OSINT username checker: one command, no install step, reporting whether a username exists on a set of public platforms. Python standard library only. | **Live — clone it and run it today: 122 platform checks, verified against the live web** |
| **[gha-security-auditor](https://github.com/tariqsumatri82/gha-security-auditor)** | `ghaudit` — a GitHub Actions workflow security auditor. Reads `.github/workflows/*.yml` and flags the seven patterns behind real supply-chain and script-injection incidents, from unpinned actions to `${{ }}` interpolated into a shell step. Python standard library only, and it never executes a workflow or touches the network. | **Live — `ghaudit` 0.1.0: 7 checks (GHA01–GHA07), 65 tests passing, CI green on `main`** |
| **[llm-agent-security-review](https://github.com/tariqsumatri82/llm-agent-security-review)** | `llmrev` — an LLM and agent security review scanner plus a versioned checklist. Walks an application's source, finds the places where a model's reply becomes an action, and flags them for a human to confirm: unbounded tool permissions, model output reaching a shell or a query, prompt injection from fetched content, irreversible actions with no approval. Python standard library only, no network, no model API call. It prints **FLAG for review** and never claims a vulnerability on its own. | **Live — `llmrev` 0.1.0: 12 checks (R01–R12), 61 tests passing, CI green on `main`** |

`cybersecurity-roadmap-2026` is the project people have actually picked up: **18 stars and 7 forks**, with 13 topic tags covering cybersecurity, ethical hacking, Linux, networking and penetration testing. Those are the current real numbers at the time of writing, not a projection.

`ghostrecon-ai` is live and runnable today. It checks a username against **122 platforms whose checks were each verified against the live internet** — a check only ships if it says "not found" for random probe usernames and "found" for known-good ones. Clone the repository and run `python3 ghostrecon.py -u <username>`: no install step, Python standard library only, and the README shows real captured output from an actual run. Where a platform answers inconclusively it reports `unknown` rather than guessing.

---

## Currently working on

- **Shipping `ghostrecon-ai`** — live on GitHub and runnable right now: a Python command-line username checker with no install step, 122 platform checks verified against the live web, and 23 unit tests passing. Next steps are wider verified coverage and a first tagged release; neither is needed to use it today.
- **Shipping `ghaudit`** — the GitHub Actions workflow security auditor, live in [`gha-security-auditor`](https://github.com/tariqsumatri82/gha-security-auditor): Python standard library only, no install step, 7 checks (GHA01–GHA07) covering unpinned actions, `pull_request_target` with a pull-request-head checkout, `${{ }}` interpolated into `run:`, over-scoped token permissions, self-hosted runners on public repositories, secrets in reach of untrusted code and outsider-drivable triggers. `0.1.0` is merged (PR #1) with 65 tests passing and CI green on `main`; the next step is widening pattern coverage as it meets real workflows, not a promise that it catches everything.
- **Shipping `llmrev`** — the LLM and agent security review scanner, live in [`llm-agent-security-review`](https://github.com/tariqsumatri82/llm-agent-security-review): 12 checks (R01–R12) and a versioned checklist, Python standard library only, 61 tests passing and CI green on `main` at the first release. It flags a line for a human to confirm and never calls it a vulnerability on its own, and `docs/scope.md` says plainly that the ruleset has so far only been run against its own fixture apps — widening that coverage is the next step, not a claim that it catches everything.
- **Expanding `cybersecurity-roadmap-2026`** — keeping the roadmap current as tooling and certification paths change, and adding the free resources that go with each stage.
- **Writing down what I already do** — practical notes on cloud hardening, network security and OSINT technique, published as they are finished.

---

## Where to start

- **New to cybersecurity and want a path?** Start with [`cybersecurity-roadmap-2026`](https://github.com/tariqsumatri82/cybersecurity-roadmap-2026) — it is ordered from the fundamentals up, and the resources are free.
- **Working in OSINT or recon?** [`ghostrecon-ai`](https://github.com/tariqsumatri82/ghostrecon-ai) is ready to clone and run now — one command, no install, Python standard library only, honest `found` / `not found` / `unknown` results.
- **Need help hardening something you already run?** Open an issue on either repository and describe the environment.

---

## Experience and certifications

- 15+ years in IT and security, working across cloud, operating system and network security.
- Cisco certified.
- Google certified.

---

## Contact

The best place to start is GitHub — issues and pull requests on any repository here. For work enquiries, LinkedIn is the quicker route:

- GitHub: [github.com/tariqsumatri82](https://github.com/tariqsumatri82)
- LinkedIn: [linkedin.com/in/tariqsumatri](https://www.linkedin.com/in/tariqsumatri/)
- Company page: [Cybersecurity @ Virtual Traders](https://www.linkedin.com/company/cybersecurity-virtualtraders)
- Start with: [cybersecurity-roadmap-2026](https://github.com/tariqsumatri82/cybersecurity-roadmap-2026) — issues and suggestions are welcome there.

---

## A note on what you will find here

Everything published on this profile is free to use, and anything I claim about a project is something you can check in the repository itself. Projects that are still in progress say so. If a number appears next to a project, it is the real one at the time of writing.

Nothing here is presented as finished when it is not.
