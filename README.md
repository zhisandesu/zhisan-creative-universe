# ZHISAN — Interactive Creative Universe

> A personal website that opens onto a desktop. Pick a game, browse the music collection or ask Velsha to take you somewhere.

[Enter the live experience](https://zhisan.site/)

This is the public showcase repository for `zhisan.site`. It documents the experience, design decisions, and development process without publishing production services or restricted creative assets.

## Preview

| The desktop today | Earlier guide interface |
| --- | --- |
| ![Desktop with games, a music player and Velsha](media/screenshots/desktop-guest.webp) | ![ELARA welcomes the visitor](media/screenshots/elara-guide.png) |

| Music as a record archive | Fiction as a spatial archive |
| --- | --- |
| ![A record-player interface for the music archive](media/screenshots/music-selector.png) | ![A three-dimensional book entrance for The Last Leaf](media/screenshots/novel-archive.png) |

![The About page turns typography and pointer movement into a living field](media/screenshots/about-particle-field.png)

## Latest field note

[**001 — Two Voices, One Archive**](notes/001-two-voices-one-archive.md)

I gave a personal website two personalities, then let visitors choose how they enter. The expanded first field note follows that guide into the record-player music archive, the spatial fiction shelf, and two short motion studies.

![Field Note 001 cover](media/launch-01/card-01.png)

### Motion studies

| About / responsive field | Assistant-guided navigation |
| --- | --- |
| [![Watch the About page respond to pointer movement](media/video/about-particle-field-poster.png)](media/video/about-particle-field.mp4) | [![Watch ELARA guide a visitor to the fiction archive](media/video/assistant-guided-navigation-poster.png)](media/video/assistant-guided-navigation.mp4) |

Click either preview to watch the MP4.

## 中文简介

我把个人网站做成了电脑桌面。想玩游戏，双击桌面的图标。想听歌，去播放器里翻唱片。找不到入口，问问左下角的维尔莎。

这里也保留了早期版本的交互记录。

- **AI 向导**　早期版本可以在 ELARA 和 VELSHA 之间选择，当前桌面由维尔莎带路。
- **原创音乐**：虚拟歌手 Blanche 的歌曲、歌词、封面和影像。
- **暗黑幻想小说**：《最后的落叶》的章节、场景和三维道具。

这个仓库将持续发布界面演示、交互短片、设计复盘、架构说明和版本记录。生产源码、接口配置、原始素材、角色模型、完整音乐与小说正文不在公开范围内。

## Signature experiences

### Choose your guide

In the earlier version, visitors could [choose between ELARA and VELSHA](media/screenshots/assistant-choice.png). The current desktop opens directly, with Velsha in the lower left.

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
