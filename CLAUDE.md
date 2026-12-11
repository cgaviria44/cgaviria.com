# cgaviria.com — Claude Instructions

## Project
Bilingual CV site (EN/ES) for Christian Camilo Gaviria Castro, deployed on Cloudflare Pages at https://cv.cgaviria.com.

## Structure
- `index.html` — single file with all CV content inside the `I18N` JS object (two keys: `en` and `es`)
- `cv_en.pdf` / `cv_es.pdf` — downloadable PDFs, must always match the HTML
- `gen_pdf.mjs` — Node.js script to regenerate PDFs from the HTML. **Has its own hardcoded header template** (not read from `index.html`) — any change to the header in `index.html` must also be applied manually in `gen_pdf.mjs` (`buildStaticHTML` function, lines ~94–110). The `cv-title` div IS dynamic (`${t.title}`), so header keyword changes only need updating in the I18N `title` fields.
- `cover-letter.html` — cover letter (separate file, bilingual EN/ES via its own `I18N` object). **Generic / not company-specific** — no recipient company named, subject is a generic "Cover Letter — Sr. Site Reliability / Cloud & Security Engineer", and the body presents Cuemby as the **most recent (past)** role, not a current one.
- `cover-letter_en.pdf` / `cover-letter_es.pdf` — downloadable cover letter PDFs, must match `cover-letter.html`
- `gen_cover_pdf.mjs` — Node.js script (mirrors `gen_pdf.mjs`) to regenerate the cover letter PDFs from `cover-letter.html`

## Workflow: making changes
**Every change must be applied to BOTH `en` and `es` blocks in `index.html`, then PDFs must be regenerated.**

1. Edit `index.html` — update both language blocks
2. Run: `node /tmp/gen_pdf.mjs` (copy from `gen_pdf.mjs` in project root if /tmp version is gone)
3. Commit and push: `index.html`, `cv_en.pdf`, `cv_es.pdf`
4. Use `git -c commit.gpgsign=false` — GPG signing is disabled

## PDF generation — critical notes
- Chrome CLI does NOT execute JavaScript when printing — content rendered by JS will be blank
- The fix: `gen_pdf.mjs` pre-renders HTML server-side in Node.js (extracts I18N data + render functions via `new Function()`), produces static HTML, then passes it to Chrome CLI
- **Do NOT use `page-break-inside: avoid` on `.job` in `@media print`** — long job entries (Cuemby has many bullets) cause a blank page. Use `page-break-after: avoid` on `.job-header` instead
- Chrome flags: `--print-to-pdf-no-header --no-pdf-header-footer` to suppress URL footer
- `gen_pdf.mjs` reads `index.html`, extracts I18N, renders both languages to `/tmp/cv_en_static.html` and `/tmp/cv_es_static.html`, then generates PDFs

### On the Pi 5 (no Node, no Chrome on the host)
Use the Playwright Docker image (`mcr.microsoft.com/playwright:v1.58.2-noble`, arm64, has Node + Chromium): copy `gen_pdf.mjs`, set `PROJECT = '/work'`, replace the Chrome path with `/ms-playwright/chromium_headless_shell-1208/chrome-linux/headless_shell` and the flags with `--no-sandbox --disable-gpu --disable-dev-shm-usage` (the full `chrome` binary with `--headless=new` **hangs forever**), then `docker run --rm --user $(id -u):$(id -g) -e HOME=/tmp -v "$PWD":/work -v <copy>:/gen.mjs:ro <image> node /gen.mjs`. No `pdfinfo` on the host: check page count with `pypdf` in `python:3.12-slim`.

### If Node.js is NOT installed (no `node` on PATH)
The `.mjs` scripts can't run. Regenerate PDFs with Chrome + Python instead (Chrome and `python3` are available):
- **CV** (`cv_en.pdf` / `cv_es.pdf`): let Chrome execute the page JS and dump the rendered DOM, then print that. For each `lang` in `en`/`es`:
  1. `chrome --headless=new --no-sandbox --virtual-time-budget=8000 --dump-dom "file://$PWD/index.html?lang=$lang" > /tmp/cv_${lang}_dump.html`
  2. With Python, strip `<script>…</script>` (so print won't re-render) and replace `src="photo.jpg"` with an absolute `file://` path → `/tmp/cv_${lang}_render.html`
  3. `chrome --headless=new --no-sandbox --print-to-pdf="cv_${lang}.pdf" --print-to-pdf-no-header --no-pdf-header-footer "file:///tmp/cv_${lang}_render.html"`
  4. Sanity-check: page count is currently **9** (compare `git show HEAD:cv_en.pdf`). The `.lang-switch`/`.cv-actions` UI is hidden by `@media print`, so it won't appear.
- **Cover letter** (`cover-letter_en.pdf` / `cover-letter_es.pdf`): a Python script extracts the CSS + I18N fields straight from `cover-letter.html`, builds `/tmp/cover-letter_${lang}_static.html`, then Chrome prints with the same flags.

## Git
- Branch: `main`
- Remote: https://github.com/cgaviria44/cgaviria.com.git
- Always use: `git -c commit.gpgsign=false` (GPG disabled globally)
- Auto-deploy via Cloudflare Pages on push to `main`

## CV content guidelines
- Keep EN and ES in sync — every change in one language must be mirrored in the other
- Avoid literal translations in ES — adapt naturally
- **Current role: GFT Technologies — Cloud Engineer & Cloud Architect** (since Jul 2026, Hybrid · Medellín): AWS architecture of a new digital financial entity for a Colombian banking group (Landing Zone, Thought Machine Vault on EKS/Aurora/MSK, lakehouse, FinOps up to 70%, DR ~1 h RTO). **Never name the "Garantías y Cartera" initiative.** The `profileText` (EN/ES) must lead with GFT as the **current** role and present **Cuemby** as the **previous** role.
- **Source of truth is LinkedIn** (synced 11/dec/2026): CV, LinkedIn (EN + ES profile) and the GitHub profile README (`cgaviria44/cgaviria44`) must say the same thing. Change one → change the others.
- **Years of experience: 10+ years** — used in the CV profile (`profileText`, EN/ES) and the cover letter body ("over 10 years" / "más de 10 años"); keep all four in sync
- Salary expectation: $15,000,000 COP/month with all legal benefits
- English level: B2 Upper Intermediate — EF SET certificate 59/100, awarded 2026-05-27 (https://cert.efset.org/es/XndquY)
- **References section removed** — not standard for US market; available on request
- **Header title:** EN `Cloud Engineer & Cloud Architect · AWS · Cloud-Native Core Banking · Data Platforms · Kubernetes · IaC & GitOps · FinOps · SRE · Networking`; ES uses the same with *Core bancario cloud-native · Plataformas de datos · IaC y GitOps · Redes*. Never put an "@" before GFT anywhere.
- AWS Cloud Practitioner is **expired** — not listed.

## Public profiles (keep in sync with the CV)
- **LinkedIn** `linkedin.com/in/cgaviria44`: primary profile in English plus a secondary Spanish profile. Updated 11/dec/2026 from Claude web; LinkedIn has no edit API, so changes need the browser (Claude in Chrome) or the user pasting the text.
- **GitHub** `github.com/cgaviria44`: profile README in the public repo `cgaviria44/cgaviria44`. Bio, company (`GFT Technologies`, no "@"), website `https://cv.cgaviria.com`, LinkedIn link and pinned repos (`cgaviria.com`, `assessment-cc-agentic-devops-terraform-sr-01`, `VPC2T-tf`). The other public repos are archived (read-only, descriptions can't be edited).
- **Gists:** the 5 public LatinNet gists were deleted 11/dec/2026 (backup in `~/docs/gists-backup-2026-12-11/` on the Pi). One secret copy of `reporte-lentitud-perdida.md` remains. Never publish client reports as public gists.
- **Open — waiting on the user:** "Negocios NEX" (CV) vs "Evendi Digital" (LinkedIn); TikAcademy end date (CV Dec 2023 vs LinkedIn Dec 2025); "Cisco CCNA Industrial" (CV) vs "CCNA" (LinkedIn/README). `cover-letter.html` still presents Cuemby as the most recent role.

## Technical skills reference (for accurate CV updates)

| Area | Tools / Technologies |
|------|---------------------|
| Cloud | AWS (SAA-C03) — multi-account Landing Zone, EKS, Aurora, MSK, WAF; GCP, Azure, CIVO, Equinix Metal, DigitalOcean |
| Kubernetes | KCNA, Talos Linux, Cilium (eBPF), Rook Ceph, Velero, KubeVirt, Helm, Argo CD (hub-spoke GitOps), Istio, ingress, load balancers, Telepresence, etcd |
| Virtualization | KVM, Proxmox, VMware vCenter, OpenStack, KubeVirt, Apache CloudStack |
| Baremetal provisioning | MAAS (Canonical), Tinkerbell, Seeder Harvester, PXE, cloud-init |
| IaC / Automation | Terraform, OpenTofu, Terragrunt, Ansible, CloudFormation, ArgoCD, GitOps, Walrus, Sveltos |
| CI/CD | GitHub Actions and Azure DevOps with OIDC, Jenkins, GitLab CI, AWS CodePipeline/CodeBuild/CodeDeploy |
| Observability | Prometheus, Grafana, Loki, Jaeger, Tempo, OpenTelemetry, AlertManager (→ Slack, Teams, PagerDuty) |
| Windows / Microsoft | Windows Server, Active Directory, DNS, GPOs, disk quotas, remote access (RDP/VPN), AD migrations, Entra ID (Azure AD), Microsoft Security, firewall, hardening |
| Security | Firewalls, UTM, WAF (Cloudflare), VPNs (IPsec, WireGuard, OpenVPN, Tailscale, mesh), Wazuh (SIEM/audits), Trivy, Kube-bench, GitGuardian, SSL/TLS, IAM hardening, Cisco Cybersecurity Essentials |
| Data platform | Lakehouse with CDC, AWS Glue, Apache Iceberg, Lake Formation, QuickSight; medallion architecture, customer master |
| FinOps & reliability | SLIs/SLOs, DR testing (~1 h RTO), up to 70% lower non-production cost |
| Compliance | Vanta (SOC 2, continuous compliance, evidence automation) |
| Storage & DR | Rook Ceph, TrueNAS, OpenEBS, Mayastor, MinIO (object & block), RAID, Velero, DR/DRP multi-region |
| Self-hosted | Nextcloud (installation, configuration, administration) |
| Networking | BGP, OSPF, IPv4/IPv6, DNS/DNSSEC/DoH/DoT, Netris (network fabric), Wireshark, tcpdump, MikroTik (MTCNA/MTCTCE/MTCSE/MTCIPv6E), Cisco CCNA, Ubiquiti UniFi |
| Telco | 5G core on K8s, Unikraft unikernels, GPON (Huawei, ZTE, TP-Link, CData), IPTV, Asterisk/Elastix/Issabel |
| Databases | PostgreSQL, MySQL, SQL Server, Amazon Aurora |
| Scripting | Python, Bash |
| AI | Claude Code, ChatGPT, GitHub Copilot, prompt engineering |

## Experience entries (current order in `index.html`)
Listed most-recent first; ongoing freelance/project-based entries follow the main job:

| # | EN title | Company | Period | Key bullets added / notes |
|---|----------|---------|--------|--------------------------|
| 1 | Cloud Engineer & Cloud Architect | GFT Technologies | Jul 2026 — Present (**current role**) | 7 bullets mirroring LinkedIn: Landing Zone, core banking (Vault on EKS/Aurora/MSK, Argo CD hub-spoke), lakehouse, IaC + CI/CD with OIDC, security, SLO/DR/FinOps, ADRs |
| 2 | Senior Site Reliability Engineer — Cloud & Security | Cuemby | Apr 2023 — May 2026 (**finished**) | Talos Linux, OpenStack, MAAS/Tinkerbell/Harvester, TrueNAS/OpenEBS/Mayastor/MinIO, Wazuh/Trivy/Kube-bench, AlertManager→Slack/Teams/PagerDuty, Vanta, Netris, Telepresence, Nextcloud, GitHub Issues/Projects + DOFA matrices, marketplace video tutorials (n8n, OpenClaw, WordPress, MySQL, etc.) |
| 3 | Cloud Engineer | Negocios NEX | Oct 2019 — Dec 2025 (**finished**) | project-based; backup & DR strategy bullet |
| 4 | Infrastructure Engineer | Smart Town SAS | 2019 — Dec 2025 (**finished**) | freelance ISP; DNS server with DNSSEC, DoH, DoT |
| 5 | Infrastructure Engineer | TikAcademy | Mar 2021 — Dec 2023 | project-based |
| 6 | Cloud Engineer | Droptek | Jan 2022 — Jul 2023 | |
| 7 | Sysadmin · Network · Wireless · Cloud Engineer | EJ Soluciones | Sep 2019 — Dec 2021 | VMware vCenter, migrations, backups; Windows Server, AD, DNS, GPOs, disk quotas, remote access, AD migrations, Entra ID, Microsoft Security, firewall, hardening |
| 8 | IT Support Coordinator | PEG Soluciones – Teltic | Aug 2016 — Dec 2021 | CGNAT, port block allocation for exposing network services |
| 9 | Network Administrator & Researcher — SISSI | ITM | Aug 2016 — Oct 2021 | |
