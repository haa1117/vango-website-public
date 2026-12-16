<div align="center">

# Vango Website

**The public site that introduces Vango and hands visitors on to the web app.**

**Web**<br/>
React · Vite · Firebase Hosting

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Web](https://img.shields.io/badge/Web-4A5568)

<img src="assets/screenshots/vango-website-faq.webp" width="400" alt="Website FAQ section" />
<br/><sub>The questions section of the public site.</sub>

</div>

---

## Links

- Website: [vango-7a661.web.app](https://vango-7a661.web.app)

## Project at a Glance

| | |
|---|---|
| **What it is** | Marketing site for the Vango app |
| **Platform** | Web, responsive |
| **Pages** | Home, About, Contact, Privacy, Terms |

## Project Showcase

The image is a capture of the public site's questions section.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/vango-website-faq.webp" width="420" alt="Website FAQ section"/><br/><sub><b>Questions</b><br/>Plain answers</sub></td>
  </tr>
</table>

## Key Features

- **Pages.** Home, About, Contact, Privacy and Terms.
- **Themes and motion.** Light and dark, with motion effects.
- **Handover to the app.** Sign-in, demo and invitation links lead into the web app.

## Engineering Highlights

### One domain for site and app
- **Problem:** visitors should move from reading to using without changing address.
- **Approach:** the site is served at the root and the Flutter web app under /app/, with redirects for sign-in and invitation links.
- **Outcome:** links stay short and predictable.

### A consistent look in two themes
- **Problem:** light and dark versions drift apart easily.
- **Approach:** colours and spacing come from design tokens in plain CSS.
- **Outcome:** one change updates both themes.

### Self-hosted fonts
- **Problem:** third-party font requests add delay and share visitor data.
- **Approach:** fonts are bundled with the site.
- **Outcome:** fewer external requests.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Vango Website system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Site"]
        N0_0["Home"]
        N0_1["About"]
        N0_2["Contact"]
        N0_3["Legal"]
    end
    subgraph L1["Hosting"]
        N1_0["Firebase Hosting"]
        N1_1["Redirects"]
    end
    subgraph L2["App"]
        N2_0["Flutter web under /app/"]
    end
    L0 --> L1
    L1 --> L2
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Front end | React 18, React Router, Vite, CSS design tokens |
| Fonts | Fontsource |
| Hosting | Firebase Hosting |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio case study. No source code is included. See [RIGHTS.md](RIGHTS.md) for usage terms.
