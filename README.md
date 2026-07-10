# IRO - Issues Reporting Outlet

A lightweight, web-based system for **relating and reporting issues concerning
AAUA students and Akungba-Akoko indigenes** (Akungba, Iwaro, Etioro, Ayegunle).
Built for CSC 426 (Software Engineering), Adekunle Ajasin University, Akungba-Akoko.

Anyone in the community - a student, an indigene, a staff member or a visitor -
can log an issue, optionally anonymously, and receive a unique case reference
(`IRO-YYYY-NNNN`). Every report appears on a public register that the community
and the outlet's administrators can search, filter and track to resolution.

---

## Live app

The app is a single, self-contained `index.html` - no build step, no server, no
dependencies. Open it directly in a browser, or deploy it for free with GitHub Pages.

### Deploy with GitHub Pages
1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute the app is live at `https://<your-username>.github.io/<repo>/`.

Data is stored in the browser's `localStorage`, so reports persist per device.
(In sandboxed previews the app falls back to in-memory storage automatically.)

---

## Features

- **Report an issue** - role selection (Student / Indigene / Staff / Visitor),
  area, category, urgency, optional location, and an anonymous option.
- **Unique case references** - every report gets an `IRO-YYYY-NNNN` ID.
- **Public register** - searchable, filterable list of all reported issues with
  live statistics (total, open, resolved, high-urgency).
- **Accessible & responsive** - labelled fields, keyboard focus states, reduced-motion
  support, and a layout that works on phones.
- **Safe by default** - all user text is HTML-escaped before rendering.

---

## Object model

The app is structured around five classes:

| Class | Role |
|-------|------|
| `Issue` | Domain model for a single report |
| `IssueStore` | Persistence, unique references, queries, statistics |
| `ReportForm` | "Report an issue" view controller |
| `IssueLog` | "Public register" view controller |
| `IROApp` | Application controller and navigation |

Full details in [`docs/IRO_Object_Listing.md`](docs/IRO_Object_Listing.md).

---

## Documentation

| Document | File |
|----------|------|
| Software Requirements Specification | [`docs/IRO_SRS.docx`](docs/IRO_SRS.docx) |
| Ishikawa (problem analysis) - diagram | [`docs/IRO_Ishikawa.png`](docs/IRO_Ishikawa.png) |
| Ishikawa - editable (draw.io) | [`docs/IRO_Ishikawa.drawio`](docs/IRO_Ishikawa.drawio) |
| Use-case diagram | [`docs/IRO_UseCase.png`](docs/IRO_UseCase.png) |
| Use-case - editable (draw.io) | [`docs/IRO_UseCase.drawio`](docs/IRO_UseCase.drawio) |
| Object listing | [`docs/IRO_Object_Listing.md`](docs/IRO_Object_Listing.md) |
| Questionnaire (Google Form content) | [`docs/IRO_Questionnaire.md`](docs/IRO_Questionnaire.md) |

The `.drawio` files open directly at [draw.io](https://app.diagrams.net) for editing.
The `.svg` versions of both diagrams are also included for high-quality printing.

---

## Repository structure

```
IRO/
├── index.html                    # The web app (also the code listing)
├── README.md
└── docs/
    ├── IRO_SRS.docx              # Software Requirements Specification
    ├── IRO_Ishikawa.drawio       # Ishikawa - editable
    ├── IRO_Ishikawa.svg / .png   # Ishikawa - rendered
    ├── IRO_UseCase.drawio        # Use-case - editable
    ├── IRO_UseCase.svg / .png    # Use-case - rendered
    ├── IRO_Object_Listing.md     # Object listing
    └── IRO_Questionnaire.md      # Google Form content
```

---

## Author

**Daniel Fadamitan** - [dalgoridim.com](https://dalgoridim.com) · [github.com/Invalid8](https://github.com/Invalid8)
