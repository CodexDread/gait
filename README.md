# GAIT

A movement-tech mod for Forge 1.20.1, designed for furry/anthro Minecraft modpacks. Server-authoritative parkour abilities (pounce, wall jump, wall run, slide, mantle, dash, roll) with Figura avatar integration.

> **Status:** Phase 0 — Specification. No working code yet. See [`docs/`](docs/README.md) for the full developer handbook.

## What this is

GAIT (pronounced like the word) provides movement abilities for anthropomorphic player avatars in Minecraft. It's built to integrate with combat mods like EpicFight, with the [Vixen](https://github.com/Gilgames32/vixen) avatar project as the visual reference, and with a published rig specification so any compatible Figura avatar can use it.

## What this is not

- A standalone parkour mod. Use [FastMove](https://modrinth.com/mod/fastmove) or [ParCool!](https://www.curseforge.com/minecraft/mc-mods/parcool) if you want movement without the anthro/Figura layer.
- An avatar mod. GAIT *uses* Figura; it doesn't replace it.
- Released. There is no playable build yet.

## Getting started

- **Reading the design:** [`docs/README.md`](docs/README.md) is the entry point.
- **Contributing:** see [`CONTRIBUTING.md`](CONTRIBUTING.md).
- **Reporting issues:** GitHub Issues. Templates are in [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/).

## Project links

- Vixen (visual reference): https://github.com/Gilgames32/vixen
- License: see [`LICENSE`](LICENSE)

## Repository structure

```
.
├── docs/                   The developer handbook (start here)
├── src/                    Java source — empty in Phase 0
├── lua/                    Figura companion library — empty in Phase 0
├── gradle/                 Build infrastructure (added in Phase 1)
├── .github/                Issue templates, PR template, workflows
├── CONTRIBUTING.md         How to contribute
├── CODE_OF_CONDUCT.md      Community guidelines
├── LICENSE                 MIT
└── README.md               This file
```

## License

GAIT is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.

GAIT integrates with — but does not redistribute — third-party projects with their own licenses:
- [Vixen](https://github.com/Gilgames32/vixen) by Gilgames32 (CC BY-SA 4.0 for assets, MIT for Lua)
- [Figura](https://modrinth.com/mod/figura) by FiguraMC team (LGPL-3.0)
- [EpicFight](https://www.curseforge.com/minecraft/mc-mods/epicfight) public API (LGPL)
