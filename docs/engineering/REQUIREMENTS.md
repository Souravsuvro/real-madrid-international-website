# Requirements completion register — real-madrid-international-website

| Field | Value |
|---|---|
| Repository | [Souravsuvro/real-madrid-international-website](https://github.com/Souravsuvro/real-madrid-international-website) |
| Default branch | `main` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-10-26 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Alternate tree for the same RL-2113 recruiting agency site. Smaller (README, app, package.json).

- **Live:** No homepage.
- **Host:** Undetermined. Do not add a new host.
- **Stack evidence:** TypeScript app stub or pages under `app/`.
- **GitHub description:** Professional website for Real Madrid International - Bangladesh Govt Approved Recruiting and Travel Agency RL-2113

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `main` **(default)**

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-d691f0625c`

## Open pull requests (do not merge from a docs pass)

- #1 Bump next from 16.2.9 to 16.4.1 in the npm_and_yarn group across 1 directory (`dependabot/npm_and_yarn/npm_and_yarn-d691f0625c` → `main`)

## Register

### REQ-RMIW-001 — Same legal boundary as the sister repo

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** Copy shall stay a Bangladesh recruiting agency, licence RL-2113. No football-club branding.
- **Rationale:** Description.
- **Acceptance:**
  - [x] Description matches
- **Evidence:** Repository description.
- **Stop rule:** Do not grow this into a second full product if `real-madrid-international` already has the feature. Add a requirement first.

### REQ-RMIW-002 — Do not invent pages

- **Status:** `PARTIAL`
- **Priority:** P1
- **Statement:** Only pages already under `app/` shall be edited. New funnels (visa guarantees, job guarantees, fees) need written claims from the client.
- **Rationale:** Recruiting claims are regulated.
- **Acceptance:**
  - [x] `app/` exists
  - [ ] Page list not enumerated in this audit
- **Evidence:** Root tree.
- **Stop rule:** Do not promise visas, jobs, or salaries.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | Not evidenced at the repo root. Do not add Vercel as a drive-by. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
