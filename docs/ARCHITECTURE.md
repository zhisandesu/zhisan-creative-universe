# Public architecture overview

This document describes the experience at a safe, public level. It omits credentials, service addresses, deployment topology, production prompts, and private asset pipelines.

## Visitor flow

```mermaid
sequenceDiagram
    participant V as Visitor
    participant S as Site shell
    participant G as Guide
    participant A as Creative archives

    V->>S: Open the site
    S->>V: Present two guides
    V->>G: Choose a guide
    G->>V: Introduce available paths
    V->>G: Ask to hear, read, or explore
    G->>A: Resolve an experience route
    A->>V: Open music, fiction, or the creative index
```

## Experience layers

| Layer | Responsibility |
| --- | --- |
| Application shell | Loading, language, navigation state, and route transitions |
| Guide layer | Character selection, dialogue, intent routing, voice, and local fallback |
| Music archive | Album selection, playback, lyrics, waveform motion, and MV presentation |
| Fiction archive | Work selection, chapters, 3D book interaction, scenes, and props |
| Creative index | Selected work, process notes, motion studies, and visual experiments |
| Media runtime | Images, audio, video, Live2D assets, 3D models, and progressive loading |

## Design principles

### The guide is the interface

The site hides conventional global navigation during the main experience. The visitor asks a character where to go, while local routing preserves a basic fallback path.

### Archives should feel physical

Songs appear as records and sleeves. Fiction appears as books, pages, relics, and environments. Each archive uses familiar objects to make a large body of work easier to enter.

### Motion carries meaning

Transitions show changes of place, attention, or narrative state. Decorative motion remains secondary to the current action.

### Heavy media loads progressively

The interface separates the first meaningful view from later character, video, and 3D payloads. Public performance notes will document measurable improvements without exposing infrastructure details.

## Planned public technical notes

- Designing a dual-guide entry without a conventional navigation bar
- Building deterministic local routing behind natural-language requests
- Progressive loading for Live2D, video, and 3D scenes
- Synchronizing interface motion with music and lyrics
- Turning a novel chapter into a spatial web scene
