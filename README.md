# Reese Idell — Cybersecurity Portfolio

A static portfolio website for GitHub Pages.

## Sections

- Resume: education, experience, skills, and certifications
- Projects: selected work with links to standalone repositories or write-ups
- Labs: hands-on practice notes
- Tutorials: practical guides
- Blog: reflections and technical notes
- Contact: email and professional profiles

## Featured projects

- `sites/src/projects/rocky-linux-cis-remediation/`: Rocky Linux 9 CIS hardening lab
- `sites/src/projects/ips-dashboard/`: Suricata alert dashboard and security assessment plan
- `sites/src/tutorials/`: systemd, firewalld, RBAC/ABAC, and DNS tutorials
- `sites/src/labs/`: NIST 800-53 control assessment and Active Directory administration lab write-ups

The IPS dashboard case study reflects the status in its source documents: the penetration-test rules of engagement are pending signatures, and no completed findings report was provided. Update the case study with redacted results only after the engagement is authorized and documented.

## Publish with GitHub Pages

The source site lives in `sites/src`. The included `.github/workflows/pages.yml` workflow publishes that folder to GitHub Pages.

The project site URL will be `https://idellr.github.io/Portfolio/`.

1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **GitHub Actions**.
3. Push the workflow changes to `main`, or run **Deploy portfolio to GitHub Pages** from the Actions tab. The workflow deploys `sites/src` on subsequent pushes to `main`.

The site is plain HTML and CSS; no build step is required. Update files in `sites/src`, then push changes to `main`.

## Personalize before sharing

Keep the resume, contact details, project summaries, and lab write-ups in `sites/src/index.html` current. Keep public write-ups free of credentials, personal data, and information about systems you are not authorized to test.
