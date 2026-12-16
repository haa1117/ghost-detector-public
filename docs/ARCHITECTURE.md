# Architecture

Hunt screens combine device inputs with scripted effects and bundled content.

![System overview](../assets/diagrams/system-overview.svg)

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Hunt"]
        N0_1["Spirit box"]
        N0_2["Stories"]
        N0_3["Camera"]
    end
    subgraph L1["View models"]
        N1_0["Session state"]
    end
    subgraph L2["Data"]
        N2_0["Static catalogues"]
    end
    subgraph L3["Device"]
        N3_0["Camera"]
        N3_1["Sensors"]
        N3_2["Audio"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

## Layers

| Layer | Parts |
|---|---|
| Screens | Hunt, Spirit box, Stories, Camera |
| View models | Session state |
| Data | Static catalogues |
| Device | Camera, Sensors, Audio |

## Main flow

1. Choose a hunt tool.
2. The session plays scripted events over camera or radar.
3. Capture photos or read stories.
4. Everything is for entertainment only.

The labels here are conceptual. They do not reproduce production identifiers.
