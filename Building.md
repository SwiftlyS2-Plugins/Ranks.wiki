# Building

Building Ranks and its modules from source.

---

## Requirements

| | |
|---|---|
| **.NET SDK** | 10.0.x |
| **SwiftlyS2** | Restored automatically from NuGet |
| **Git** | For cloning |

No database is needed to build — only to run.

---

## Clone

```bash
git clone https://github.com/shmitzas/Ranks.git
cd Ranks
```

---

## Build

Core:

```bash
dotnet restore Ranks/Ranks.csproj
dotnet publish Ranks/Ranks.csproj -c Release
```

A module:

```bash
dotnet restore Modules/Ranks_WeaponStats/Ranks_WeaponStats.csproj
dotnet publish Modules/Ranks_WeaponStats/Ranks_WeaponStats.csproj -c Release
```

Each project's `CreateZip` target writes a ready-to-deploy archive to its own `build/`, named from
the `[PluginMetadata]` version:

```
Ranks/build/Ranks-v1.0.0.zip
Modules/Ranks_WeaponStats/build/Ranks_WeaponStats-v1.0.0.zip
```

Unzip into `addons/swiftlys2/plugins/`.

---

## Layout

```
Ranks.Contract/          The shared interface modules bind against
Ranks/                   Core
  resources/
    examples/            Alternative ladders
    translations/        en.jsonc
    exports/             Ranks.Contract.dll, for modules to reference
  src/
Modules/
  Ranks_WeaponStats/
  Ranks_EloPoints/
  Ranks_CustomCombos/
  Ranks_Prestige/
docs/
  functional-requirements.md
  implementation-guide.md
```

Each module is its own project, builds independently, and ships its own zip. Three of them publish
their own contract assembly into their own `resources/exports/`.

---

## Self-checks

Core and the modules run assertion-based self-checks at load, from the entrypoint. They cover the
things no amount of manual testing would surface as *wrong* rather than merely odd:

| Check | Covers |
|-------|--------|
| `TableNamesSelfCheck` | Prefix and suffix resolution |
| `ScoringSelfCheck` | The warmup / bot death gate truth table |
| `ScoreboardSelfCheck` | Engine rank-type mapping, the custom icon formula, overlay fallback |
| `PrestigeSelfCheck` | Level resolution and the deduction |

They throw rather than log — an incorrect engine rank type produces a scoreboard that is plausibly
wrong rather than visibly broken, so it has to fail loudly at load.

---

## Releasing

Releases run from `.github/workflows/release.yml`, either on `workflow_dispatch` with a target
chosen from a list, or on a push to `main` whose commit message contains `[release]`.

**The CHANGELOG is the source of truth for the version.** The workflow reads the topmost
`## [x.y.z]` heading and `[PluginMetadata]` only has to agree with it — a mismatch fails the build
rather than shipping a mislabelled zip.

| Target | Tag | Also bundles |
|--------|-----|--------------|
| `core` | `v1.0.0` | Every module's zip, so a release names a known-good set |
| A module | `Ranks_WeaponStats-v1.0.0` | Nothing |

> [!NOTE]
> **A core release bundles the modules deliberately.** Otherwise nobody can tell which module zip
> belongs with which core version.

---

## Contributing

| Topic | Convention |
|-------|------------|
| **Changelog** | Keep a Changelog format, per `.github/instructions/changelog.instructions.md` |
| **READMEs** | `.github/readme-instructions.md` |
| **Alerts** | Only `[!NOTE]`, `[!WARNING]`, `[!CAUTION]` — blank line after the marker |
| **Comments** | Explain what the code cannot say itself; no restating the next line |

`docs/functional-requirements.md` carries the `FR-*` identifiers the source comments reference, and
`docs/implementation-guide.md` the architecture.

### Documentation

This wiki is a separate repository (`Ranks.wiki`), so a change to a setting name has to be made in
two places. Four things are worth re-checking after editing either it or the README:

| Check | Why |
|-------|-----|
| Internal links resolve | A wiki link is a bare page name, so a renamed page breaks silently |
| `#section` anchors exist | Renaming a heading breaks every link into it, with no warning |
| JSONC keys match the source | **The one that matters** — a setting renamed in code and not here is invisible until an operator copies a block that does nothing |
| README links resolve, Home reaches every page | An unlinked page is unreachable; the wiki has no automatic index |

---

## Next steps

- [API Integration](API-Integration) — writing a module
- [Installation](Installation) — deploying what you built
