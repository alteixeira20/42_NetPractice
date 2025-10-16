<p align="center">
  <img src="https://img.shields.io/badge/Networking-0052CC?style=for-the-badge&logo=cisco&logoColor=white" alt="Networking badge">
  <img src="https://img.shields.io/badge/IPv4-1D3557?style=for-the-badge&logo=internet-explorer&logoColor=white" alt="IPv4 badge">
  <img src="https://img.shields.io/badge/Subnetting-264653?style=for-the-badge&logo=hubspot&logoColor=white" alt="Subnetting badge">
  <img src="https://img.shields.io/badge/Static%20Routing-2A9D8F?style=for-the-badge&logo=databricks&logoColor=white" alt="Static Routing badge">
</p>
<h1 align="center">42 NetPractice Playbook</h1>
<p align="center">Ten browser exercises that teach IPv4 basics, static routing, and how to read network error logs.</p>

1. [At a Glance](#at-a-glance)
2. [Project Context](#project-context)
3. [Subject Compliance](#subject-compliance)
4. [Simulator Walkthrough](#simulator-walkthrough)
5. [Repository Layout](#repository-layout)
6. [Usage Workflow](#usage-workflow)
7. [Level Playbook](#level-playbook)
8. [Troubleshooting & Logs](#troubleshooting--logs)
9. [IP Planning Toolbox](#ip-planning-toolbox)
10. [Evaluation Prep](#evaluation-prep)
11. [Solution Strategy](#solution-strategy)
12. [Config Export & Submission](#config-export--submission)
13. [Results Tracking](#results-tracking)

## At a Glance
- Open `index.html` in any modern browser, type your 42 login, and start with level 1.
- Ten levels move from simple LANs to multi-router networks with Internet access.
- The simulator checks each goal in both directions and explains every failure in the log window.
- When a level shows `OK` for every goal, download `levelX.json`; these files are required in your repo.

## Project Context
- `docs/subject_NetPractice.pdf` is the original 42 subject (version 4.0). Keep it for future reviews.
- Everything runs locally: HTML, CSS, JS, and images live in this repository. No build system is needed.
- Your login is stored in browser localStorage so that the random brackets (`[a]`, `[b]`, …) always expand the same way.
- The license allows educational use inside 42 only.

## Subject Compliance
- Submit ten configuration files (`level1.json` … `level10.json`) at the root of your repo. The evaluator loads those files directly.
- Blank login = defense mode. The site randomly picks three levels between 6 and 10 and gives you 15 minutes, just like the real exam.
- External tools are banned during the official defense. Only quick calculators like `bc` are tolerated.
- The simulator blocks private addresses from crossing the Internet node and refuses invalid IPv4 masks, matching the subject rules.

## Simulator Walkthrough
- **Goals panel** (top): shows who must talk to whom and whether the check passed.
- **Network canvas** (middle): hosts, routers, switches, and Internet icons. Editable inputs sit next to the devices that own them.
- **Log window** (bottom right): detailed explanation of every forwarding step. If something fails, the log tells you why.
- Buttons: `Check again` reruns the test, `Get my config` downloads your answers, and the “Next” button appears after everything passes.

## Repository Layout
- `index.html` — start page with login prompt and project introduction.
- `level*.html` — one page per exercise, each loading the scripts that draw and check the scenario.
- `js/` — level definitions, rendering helpers (`show.js`), simulator (`sim.js`), and login logic (`intro.js`).
- `css/` and `img/` — look and feel of the interface.
- `solutions/levelX.json` — my solved configs for quick reference.

## Usage Workflow
1. Open `index.html` and enter your intranet login. Leave it empty only if you want random defense practice.
2. Read the goals at the top of the level page before touching anything.
3. Clear every editable IP, mask, or route you plan to change. Starting from blank avoids hidden typos.
4. Rebuild each network so that every linked device sits in the same subnet and has a correct mask and gateway.
5. Press **Check again**. If the log reports an error, fix only the fields mentioned and test again.
6. Once all goals show `OK`, press **Get my config** and move the downloaded JSON to your repository root.

## Level Playbook
Simple explanations of how each level works and what I changed.

<details>
<summary>Level 1 — Two small LANs</summary>

- A and B must share a `/24`; C and D must share a different `/16`-based network.
- I rewrote the editable IPs so each pair lives in the same subnet without duplicating host numbers.
</details>

<details>
<summary>Level 2 — Masks matter</summary>

- B’s mask shows `/27`, so A also needs a `/27` address inside `192.168.x.192/27`.
- C and D were using loopback (`127.x`). I replaced them with a proper `/30` WAN link and fixed B’s editable mask field to match `/27`.
</details>

<details>
<summary>Level 3 — Everyone on a switch</summary>

- All hosts connect to `Switch-1`, so they must share one `/25` network.
- I moved A and B into the same `/25` block as C, making sure each host has a unique address.
</details>

<details>
<summary>Level 4 — Router on the LAN</summary>

- Router `R1` sits with hosts A and B; the other router interfaces are fixed.
- I tightened both host masks to `/25` and picked addresses that match `R1`. That lets the router talk to both hosts while keeping its other links intact.
</details>

<details>
<summary>Level 5 — Two router legs</summary>

- Host A shares `/25` with router interface `R1`; host B shares `/18` with `R2`.
- I fixed the malformed route on host A and set each default gateway to the matching router interface (`92.201.36.126` and `136.247.93.254`).
</details>

<details>
<summary>Level 6 — Local server and Internet</summary>

- Router `R` already has a WAN leg toward `163.172.250.12`. The server must reach 8.8.8.8 through it.
- I kept the LAN on `/25`, pointed the server’s default route to `R`, and set `R`’s default to the ISP. The Internet node advertises the LAN back, so return traffic works.
</details>

<details>
<summary>Level 7 — Two routers in series</summary>

- Three links exist: A↔R1 (`/26`), R1↔R2 (`/30`), and R2↔C (`/26`).
- I chose matching IPs for each pair and set the default routes to climb the chain: A → R1, R1 → R2, R2 → C and back.
</details>

<details>
<summary>Level 8 — Office ↔ Home via ISP</summary>

- Internet side (R12 ↔ I1) stays fixed at `163.14.250.12/28`.
- I created a `/30` transit between R1 and R2 (`137.248.39.60/30`) and two `/28` LANs: office at `137.248.39.16/28`, home at `137.248.39.0/28`.
- Hosts point to their local router. R1 advertises the combined `/24` through R2, and the Internet node returns that range via `163.14.250.12`.
</details>

<details>
<summary>Level 9 — Campus network</summary>

- User LAN: `1.1.1.0/25`. Transit: `2.2.2.0/30`. Finance: `3.3.3.0/30`. Warehouse: `102.248.0.0/18`.
- Each host uses the router it touches as default. R1 forwards anything outside the user LAN to R2; R2 points upstream to R1.
- The Internet routes mirror those prefixes so return traffic comes back the same way.
</details>

<details>
<summary>Level 10 — Final mix</summary>

- Front LAN: `166.90.100.0/25` for H1, H2, and R11.
- R1↔R2 transit: `166.90.100.252/30`. Lab spur: `166.90.100.248/30` for H3 and R22. Logistics stays `166.90.100.128/26`.
- H3’s gateway is `166.90.100.250`; the others keep their fixed defaults. R1 and the Internet node both advertise the whole `166.90.100.0/24`.
</details>

## Troubleshooting & Logs
- Always hit **Check again** after a change. The newest log line points to the device and the problem.
- If the log says “invalid IP” or “invalid mask,” double-check the value and make sure it is not the network or broadcast address.
- “Route match but no interface” means the gateway you typed is not on any interface of that router.
- If the log mentions a loop, one route is pointing back to another. Use more specific routes or fix the gateway.

## IP Planning Toolbox
- Quick CIDR cheat sheet: `/30` (2 hosts), `/29` (6), `/28` (14), `/27` (30), `/26` (62), `/25` (126), `/24` (254).
- Block size = `256 - lastOctet`. Example: `/26` → `256 - 192 = 64`, so subnets start at `.0`, `.64`, `.128`, `.192`.
- Network address = floor(lastOctet ÷ blockSize) × blockSize. Broadcast = network + blockSize − 1. Usable hosts live between them.
- The Internet node blocks private ranges (10/8, 172.16/12, 192.168/16). Keep those on private links only.

## Evaluation Prep
- Practice defense mode by leaving the login empty. You will get three random levels (6–10) and 15 minutes.
- Time yourself even when you use your own login so you build speed.
- After downloading every config, reload the level to confirm the solution still works with your seed.

## Solution Strategy
- Wipe editable fields first, then rebuild them with clean values.
- Fill the fields you can based on the constrains of the Level (non-editable IPs, masks) before planning anything else.
- Start with direct links, then work outward for routes and Internet access.
- Keep notes on what each change does. The Level Playbook above is the summary of those notes.

## Config Export & Submission
- Click **Get my config** once the level is solved. A `levelX.json` file downloads.
- Move that file to the root of your repo (outside the `solutions/` folder) before you commit.
- The JSON only contains the fields you could edit. Everything else stays implied by the level scripts.

## Results Tracking
- I keep my own answers under `solutions/` so I can revisit them without touching the files meant for submission.
- Re-run difficult levels from time to time to ensure you still understand the logic.
- Compare any new JSON with your stored version to make sure only intentional fields changed.
