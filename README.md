# Email Signature Assets (`ea`)

Central public asset repository for client HTML email signatures.

## Folder Convention

```text
clients/
└── <client-slug>/
    ├── <client>-logo.png        (2x Retina PNG, transparent background)
    └── <client>-pattern.png     (2x Retina PNG, if applicable)
```

## Active Clients

### 1. Simaru True Care (`clients/simaru-true-care/`)
* `simaru-logo.png` — `476 × 136 px` (displayed at `238 × 68 px`)
  * Raw URL: `https://raw.githubusercontent.com/Qresource/ea/main/clients/simaru-true-care/simaru-logo.png`
* `simaru-pattern.png` — `340 × 284 px` (displayed at `170 × 142 px`)
  * Raw URL: `https://raw.githubusercontent.com/Qresource/ea/main/clients/simaru-true-care/simaru-pattern.png`

## Notes
* Keep this repository **Public** so Outlook and other email clients can fetch images without authentication.
* Always export signature graphics as **2× Retina PNG** (Outlook does not support SVG).
* Use lowercase kebab-case folder and file names with no spaces to avoid URL-encoding issues.
