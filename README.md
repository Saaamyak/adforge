<p align="center">
  <img src="docs/img/hero.jpg" alt="ADForge: Active Directory Users and Computers, a PowerShell window and a guided lab panel on a simulated Windows Server desktop" width="900">
</p>

<h1 align="center">ADForge</h1>

<p align="center"><strong>Learn Active Directory hands-on, in your browser.</strong></p>

<p align="center">
  ADForge is a practice Windows Server domain you run yourself: Active Directory Users and Computers,
  DNS, Group Policy, DHCP, certificates, sites and replication, file shares, PowerShell and the Command
  Prompt, with guided labs that only tick green when the directory really changed. No servers, licences,
  virtual machines or account needed.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Labs-319-0067B8" alt="319 guided labs">
  <img src="https://img.shields.io/badge/Modules-22-0067B8" alt="22 modules">
  <img src="https://img.shields.io/badge/Self--test-952%2F952-2FB95D" alt="Self-test 952 of 952 steps">
  <img src="https://img.shields.io/badge/Works-offline-5B6675" alt="Works offline">
  <img src="https://img.shields.io/badge/Dependencies-0-8C2D2D" alt="Zero dependencies">
  <img src="https://img.shields.io/badge/License-MIT-2FB95D" alt="License: MIT">
</p>

<p align="center"><strong>▶ Try it now: <a href="https://adforge-psi-eight.vercel.app">adforge-psi-eight.vercel.app</a></strong><br>
<sub>Free, nothing to install, and your lab stays private in your own browser.</sub></p>

## Who it's for

Anyone who wants to learn Active Directory by doing it, not only by reading about it:
- helpdesk and junior system administrators who want practice before touching a production domain
- students preparing for a Windows Server or identity role
- security engineers who want to understand how AD is built before they defend or audit it

You don't need a lab at home. Module 01 starts with the forest, domains and OUs, and every lab gives one step at a time.

## What you'll learn

| Track | Modules |
|---|---|
| Foundation & support | AD fundamentals · DC installation and health · users, computers, groups and OUs · DNS for AD · PowerShell automation |
| Infrastructure | Group Policy · FSMO roles · sites and replication · file services, DFS and printing · trusts · backup and recovery · DHCP and IPAM |
| Identity & security | Security and auditing · PKI (AD CS) · service accounts and Kerberos delegation · schema, LDAP and permissions · privileged access and Tier 0 |
| Enterprise & cloud | Forest recovery · migration and lifecycle · federation and hybrid identity |
| Capstone | Build the Pune office end to end, graded |

**319 guided labs** with **952 checked steps**, plus **56 service desk tickets**, practical exams, a review quiz (629 questions) and an interview drill.

## How it works

1. **Pick a module** on the dashboard and open a guided lab. The lab panel on the right gives one instruction at a time, with the expected result.
2. **Do it the way you would at work**: in the console (ADUC, ADAC, DNS Manager, GPMC, Sites and Services, ADSI Edit, DHCP, Certification Authority, Event Viewer…) or in PowerShell and the Command Prompt. The GUI and the shell change the same simulated domain.
3. **Check the step.** The checker reads the directory state, not what you typed, and tells you what it found and what it expected. Stuck? A three-step hint ladder, then the exact command.
4. **Prove it under pressure**: service desk tickets inject a real fault you diagnose, fix, verify and close; shift mode runs five at once against an SLA; "mystery fault" gives you no ticket at all.

## Screenshots

[![The ADForge dashboard: modules grouped in tracks, the Contoso training environment and a start checklist](docs/img/dashboard.jpg)](https://adforge-psi-eight.vercel.app)

| | |
|---|---|
| ![Active Directory Users and Computers with a PowerShell query of the Finance users](docs/img/aduc-powershell.jpg) | ![Group Policy Management with Get-GPInheritance output in PowerShell](docs/img/gpmc.jpg) |
| **ADUC and PowerShell** on the same simulated domain | **Group Policy**: GPMC, links, inheritance and RSoP |
| ![The service desk: timed shift mode and the mystery-fault exercise](docs/img/service-desk.jpg) | ![A guided lab: one step at a time with the expected result and hints](docs/img/hero.jpg) |
| **Service desk**: tickets, timed shifts, break-fix | **Guided labs**: one step, an expected result, a check |

## The lab environment

| Site | Servers | Network |
|---|---|---|
| Delhi HQ (contoso.local) | DC01, DC02, FS01, DHCP01, CA01, APP01 | 192.168.10.0/24 |
| Mumbai (india.contoso.local, child domain) | DC03 | 192.168.20.0/24 |
| Bangalore branch | site, subnet and clients | 192.168.30.0/24 |
| Offline root CA | ROOTCA01 | — |

About 50 users in departmental OUs, 34 groups (including the built-in groups), 8 GPOs, DNS zones with Netlogon records, DHCP scopes, file shares with share and NTFS permissions, a two-tier PKI to build, and a forest to recover. Every name, address and password is fictional.

## What you can do

- **Directory**: create, move, disable, unlock and delete users, computers, groups and OUs; AGDLP group nesting; delegation of control; the AD Recycle Bin; fine-grained password policies; gMSA; Kerberos delegation; RODC password replication.
- **PowerShell (5.1-style)**: about 500 simulated cmdlets and tools with real parameter checks and 5.1 error records; pipelines, `Where-Object`, `Select-Object`, `Format-Table`, `ForEach-Object`, variables, loops, `switch`, `try/catch`, `[PSCustomObject]`, CSV import/export, `-WhatIf`, `-PassThru`. Anything not simulated says so instead of pretending to work.
- **Command Prompt**: `dsquery`/`dsget`/`dsmod`, `net user`/`net group`/`net localgroup`/`net accounts`, `repadmin`, `dcdiag`, `nltest`, `nslookup`, `gpresult`, `icacls`, `setspn`, `certutil`, `ntdsutil`, `w32tm`, `klist`.
- **Infrastructure**: DNS zones, records, forwarders and scavenging; Group Policy links, filtering, loopback and modeling; sites, subnets and site links; DFS namespaces and replication; DHCP scopes, options, reservations and failover; AD CS from an offline root to auto-enrollment and LDAPS.
- **Recovery**: system state backup, authoritative restore, SYSVOL restore, snapshots with `dsamain`, metadata cleanup, forest recovery.

## Run it on your own computer

ADForge is **one self-contained HTML file**: there is nothing to install or build.

1. Download [`index.html`](index.html) (or clone this repo).
2. Open it in a current browser: Chrome, Edge, Firefox 113+ or Safari 16.4+.

It works offline. To host your own copy, put `index.html` on any static host (Vercel, Netlify, GitHub Pages, Cloudflare Pages); `vercel.json` here shows the security headers the live site uses.

**Built-in self-test:** add `#selftest` to the address. It opens all 22 modules in a sandbox, solves every lab step, works every ticket and reports the result (it does not touch your saved progress). The current build passes all 952 steps and 56 tickets.

## How it's built

A single HTML page holds a small hub and a compressed bundle (the engine, styles and 22 modules) that unpacks in the browser with `DecompressionStream`. Each module runs in its own frame against one shared, persistent simulated domain. No framework, no dependencies, no network requests. See the [architecture overview](architecture.html).

## Your data and privacy

- **There is no server, account or database.** Your lab state and progress are saved only in your own browser (`localStorage`) and never sent anywhere. Export and Import move them between browsers as JSON.
- **Every visitor gets their own private domain.** Nobody can see or change yours.
- **Nothing is real.** The domain, servers, users and passwords are fictional training data, and no command leaves your computer. The site's security policy blocks all outside connections.

## Not affiliated

ADForge is an independent learning project. It is not affiliated with, endorsed by or sponsored by Microsoft. Windows Server, Active Directory and PowerShell are trademarks of their owners; ADForge uses its own icons and artwork.

## License

[MIT](LICENSE) © Samyak Goel
