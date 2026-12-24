# CADPOINT Certificate Verification Website

## Folder structure

```text
/
├── index.html
├── verify/
│   └── CPSW19026.html
├── certimg/
│   ├── CPSW19026-001.png
│   └── CPSW19026-002.png
└── vercel.json
```

## Lookup and naming

The main page accepts the printed certificate number (example `CP/SW/19/026`), normalizes it by removing punctuation, and redirects to `/verify/CPSW19026.html`. The individual HTML page displays certificate details and its two images.

Image naming rule: remove all non-alphanumeric characters from the certificate number, then append `-001.png` for the front and `-002.png` for the second page. Store all certificate images in `certimg/`.

## Add a new certificate

1. Add its printed certificate number to the `certificateNumbers` array in `index.html`.
2. Create a matching HTML file in `verify/`, named with the normalized certificate number, e.g. `ABCD20123.html`. Copy `verify/CPSW19026.html` and update the certificate details and image paths.
3. Add `ABCD20123-001.png` and `ABCD20123-002.png` to `certimg/`. In the detail page use `../certimg/ABCD20123-001.png` and `../certimg/ABCD20123-002.png`.

## Deploy

Upload all project files and folders to GitHub, import the repository into Vercel, select **Other** as Framework Preset, and deploy without a build command.

The site is static. Searchable numbers and individual records are public in the website source. A matching entry confirms publication on this portal, not independent legal authentication.
