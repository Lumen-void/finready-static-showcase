# FinReady | Multi-page product experience case study

[Live static showcase](https://lumen-void.github.io/finready-static-showcase/) · [Repository overview](../README.md)

## Product problem

FinReady explores how a single finance-focused product could present learning tracks and business tools to students, professionals, and enterprise teams. The frontend prototype expresses the different workflows with dedicated pages and shared navigation, rather than treating them as one long landing page.

## Information architecture

```mermaid
flowchart TD
    H[Public website] --> T[AI tool discovery]
    H --> L[Courses and certifications]
    H --> E[Enterprise overview]
    L --> D[Learning workspace]
    E --> R[Team dashboard and reports]
    T --> P[Payroll and recruitment concepts]
    H --> A[Administration concept screens]
```

This map describes the public prototype's page structure, not a production system or live data flow.

## Public walkthrough

### Product discovery

![Actual public FinReady prototype homepage with static-demo notice](media/home.png)

The homepage introduces the finance, learning and enterprise audiences, and offers paths into the corresponding product surfaces. The chart graphic is illustrative.

[Open the homepage](https://lumen-void.github.io/finready-static-showcase/)

### Tool discovery

![Actual public FinReady AI tools catalogue with static-demo notice](media/tools.png)

The tools page demonstrates how a product catalogue might categorize different finance-oriented AI tool concepts. No live AI inference or secured financial integration is verified.

[Open the tools catalogue](https://lumen-void.github.io/finready-static-showcase/ai-tools.html) · [See learning dashboard](https://lumen-void.github.io/finready-static-showcase/dashboard.html)

## Technical decisions

| Decision | Purpose |
| --- | --- |
| Separate HTML pages | Keep discovery, learning, reporting, and administration concepts navigable. |
| Shared CSS and JavaScript | Maintain layout, component styles, navigation and prototype interactions across the pages. |
| GitHub Pages | Let reviewers inspect the static prototype without a backend or database. |
| Explicit demo boundaries | Label illustrative figures, keep the public prototype forms from submitting, and avoid production-account claims. |

The showcase presentation assets were restored from the separate, already-public [FinReady static hosting source](https://github.com/Lumen-void/finready/tree/main/docs/assets). Navigation was adapted to the current Pages base path and HTML endpoints. No private files, backend, live credentials or restricted records were copied.

## Evidence and boundaries

- [Homepage source](../index.html), [tools page](../ai-tools.html), [learning dashboard](../dashboard.html), [stylesheet](../assets/css/styles.css), and [shared script](../assets/js/main.js) document the published interface.
- Both screenshots are actual captures of the public GitHub Pages prototype. Any figures, workflows, charts or names shown inside the prototype are illustrative examples, not verified customer data or business outcomes.
- Backend services, AI inference, real payroll, production authentication, customer data collection and financial transactions are outside this public demonstration.

## Takeaway

The project demonstrates multi-page frontend organization and the presentation of role-oriented product workflows. Secure authentication, backend integration, and production financial or AI functionality would need independent engineering and validation.
