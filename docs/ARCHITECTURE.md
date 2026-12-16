# Architecture

A static site with redirects into the web app.

![System overview](../assets/diagrams/system-overview.svg)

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

## Layers

| Layer | Parts |
|---|---|
| Site | Home, About, Contact, Legal |
| Hosting | Firebase Hosting, Redirects |
| App | Flutter web under /app/ |

## Main flow

1. A visitor reads the site.
2. A sign-in or invitation link redirects into the web app.

The labels here are conceptual. They do not reproduce production identifiers.
