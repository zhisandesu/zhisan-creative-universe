# ZHISAN — Interactive Creative Universe

> An AI-guided personal website where original music, dark-fantasy fiction, and cinematic web experiments share one world.

[Enter the live experience](https://zhisan.site/)

This is the public showcase repository for `zhisan.site`. It documents the experience, design decisions, and development process without publishing production services or restricted creative assets.

## Preview

| Choose a guide | Enter the archive |
| --- | --- |
| ![Choose between ELARA and VELSHA](media/screenshots/assistant-choice.png) | ![ELARA welcomes the visitor](media/screenshots/elara-guide.png) |

| Music as a record archive | Fiction as a spatial archive |
| --- | --- |
| ![A record-player interface for the music archive](media/screenshots/music-selector.png) | ![A three-dimensional book entrance for The Last Leaf](media/screenshots/novel-archive.png) |

![The About page turns typography and pointer movement into a living field](media/screenshots/about-particle-field.png)

## Latest field note

[**002 — Three Interfaces, One World**](notes/002-three-interfaces-one-world.md)

Three short interface films show how the same world changes form: an assistant speaks in character, a record becomes a music archive, and a novel chapter opens into a rotatable 3D object.

![Field Note 002 — assistant voice interaction](media/video/interface-story-01-assistant-voice-poster.jpg)

### Interface stories

| Assistant voice interaction | Music archive | Novel and 3D archive |
| --- | --- | --- |
| [![Watch ELARA answer with synchronized text, motion, and generated voice](media/video/interface-story-01-assistant-voice-poster.jpg)](media/video/interface-story-01-assistant-voice.mp4) | [![Watch a record enter the turntable and reveal the full music archive](media/video/interface-story-02-music-archive-poster.jpg)](media/video/interface-story-02-music-archive.mp4) | [![Watch The Last Leaf open from a 3D book into reading and a rotatable chapter object](media/video/interface-story-03-novel-3d-poster.jpg)](media/video/interface-story-03-novel-3d.mp4) |

Each film is a 21–30 second live interface capture with an editorial 3:4 presentation layer. Click a preview to watch the MP4.

### Motion studies

| About / responsive field | Assistant-guided navigation |
| --- | --- |
| [![Watch the About page respond to pointer movement](media/video/about-particle-field-poster.png)](media/video/about-particle-field.mp4) | [![Watch ELARA guide a visitor to the fiction archive](media/video/assistant-guided-navigation-poster.png)](media/video/assistant-guided-navigation.mp4) |

Click either preview to watch the MP4.

## 中文简介

`zhisan.site` 不是传统作品集。访客先选择 ELARA 或 VELSHA，再由角色带领进入音乐、小说和创作档案。

网站目前包含三条相互连接的内容线：

- **AI 向导**：两位性格与表现方式不同的引路人。
- **原创音乐**：虚拟歌手 Blanche 的歌曲、歌词、封面和影像。
- **暗黑幻想小说**：《最后的落叶》的章节、场景和三维道具。

这个仓库将持续发布界面演示、交互短片、设计复盘、架构说明和版本记录。生产源码、接口配置、原始素材、角色模型、完整音乐与小说正文不在公开范围内。

## Signature experiences

### Choose your guide

ELARA and VELSHA create two distinct entrances into the same creative archive. The guide becomes part of the interface rather than a decorative chatbot.

### Listen inside the world

Music appears through record sleeves, vinyl interactions, synchronized lyrics, waveform motion, and music-video fragments.

### Read a spatial archive

The Last Leaf combines chapters with a three-dimensional book, scene art, props, and environmental storytelling.

### Watch the site evolve

The project treats the personal website as a living work. New releases can add a song, chapter, character performance, interaction, or visual study.

## Experience map

```mermaid
flowchart LR
    A["Visitor enters"] --> B["Choose ELARA or VELSHA"]
    B --> C["AI-guided conversation"]
    C --> D["Music archive"]
    C --> E["The Last Leaf"]
    C --> F["Creative index"]
    D --> G["Songs · Lyrics · MV"]
    E --> H["Chapters · Scenes · 3D props"]
    F --> I["Design · Motion · Experiments"]
```

## Technology map

- React and TypeScript for the application shell
- Three.js and React Three Fiber for spatial scenes
- PixiJS and Live2D runtime integration for character presentation
- Framer Motion and custom CSS for interface choreography
- Server-backed language and voice services for the guides
- Asset preparation pipelines for images, video, audio, and 3D models

The public architecture overview lives in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Building in public

This repository follows four recurring update types:

1. **Experience note** — what changed for the visitor.
2. **Design note** — why an interaction or visual direction changed.
3. **Technical note** — a reusable implementation lesson.
4. **Release note** — a concise record of shipped work.

See [docs/OPERATIONS.md](docs/OPERATIONS.md) for the first-month publishing plan.

## Repository scope

This repository contains documentation and approved preview media. It does not grant permission to redistribute character art, models, music, fiction, video, or other original creative assets.

Read [RIGHTS.md](RIGHTS.md) before reusing any material. Third-party software and marks remain the property of their respective owners.

## AI disclosure

The project uses AI-assisted tools in parts of ideation, image production, audio production, code development, and testing. Creative direction, selection, editing, integration, and final publishing remain human-led. Individual releases may include more specific disclosures.

## Status

The live experience is under active development. This showcase repository begins with documentation and selected previews; reusable code examples may move into separate open-source repositories later.
