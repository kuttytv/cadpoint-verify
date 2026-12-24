# CADPOINT Certificate Verification Website — V4

## Exact project structure

```text
/
├── index.html
├── vercel.json
├── verify/
│   ├── CPSW19026.html
│   └── CPSW19026/
│       └── index.html
└── certimg/
    ├── CPSW19026-001.png
    └── CPSW19026-002.png
```

## Certificate route

The main search page redirects to:

`/verify/CPSW19026/`

This route is backed by the real static file `verify/CPSW19026/index.html`, rather than relying on a rewrite rule. The legacy `/verify/CPSW19026.html` file is also included.

## Images

- `certimg/CPSW19026-001.png` — certificate front
- `certimg/CPSW19026-002.png` — certificate second page

For `CP/SW/19/026`, punctuation is removed to produce `CPSW19026`.

## Deploy correctly to Vercel

1. Extract this ZIP.
2. In GitHub, open the repository connected to the Vercel project.
3. Upload the **contents inside** `cadpoint-verification-site-v4` to the repository root. Do not upload the enclosing folder as an extra nested directory.
4. Confirm `index.html`, `vercel.json`, `verify/`, and `certimg/` appear at the same repository level.
5. In Vercel → Project → Settings → Build and Development Settings, set Root Directory to `./` (repository root). For this plain HTML project, Framework Preset: Other; Build Command: blank; Output Directory: blank.
6. Commit/push to the production branch and wait for the new deployment to finish. Confirm the latest deployment is marked Ready.

## Test after deployment

- `/` — main search page
- `/verify/CPSW19026/` — certificate detail page (main route)
- `/verify/CPSW19026.html` — alternate direct HTML route

If all three return 404, Vercel is not deploying the repository root containing these files, or the deployment is not from the latest commit.
