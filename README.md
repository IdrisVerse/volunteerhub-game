# VHO – What's Your Volunteer Persona?

An Arabic (RTL) interactive quiz that reveals the user's "volunteer persona".
It is a fully static, single-file website: all CSS, JavaScript and images are
inlined in `index.html`. The only external resource is Google Fonts
(Tajawal, Permanent Marker).

## Project structure

```
.
├── index.html   # the entire website
├── .gitignore
└── README.md
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on Vercel

| Setting            | Value                       |
| ------------------ | --------------------------- |
| Framework Preset   | **Other**                   |
| Root Directory     | `./` (repository root)      |
| Build Command      | *(leave empty)*             |
| Install Command    | *(leave empty)*             |
| Output Directory   | *(leave empty / `.`)*       |

No SPA rewrites are needed: the site is one page and screens are switched in JavaScript.
