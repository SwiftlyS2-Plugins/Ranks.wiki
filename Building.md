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
git clone https://github.com/SwiftlyS2-Plugins/Ranks.git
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

Each project writes a ready-to-deploy archive into its own `build/`:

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
    examples/            Alternative rank ladders
    translations/        en.jsonc, fi.jsonc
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

Each module is its own project, builds independently, and ships its own zip.

---

## Contributing

Repository conventions — comment style, changelog format, the release workflow, the invariants
to check by hand when changing the code, and the engineering rules behind the module API — live
with the code, in
[`.github/copilot-instructions.md`](https://github.com/SwiftlyS2-Plugins/Ranks/blob/main/.github/copilot-instructions.md).

`docs/functional-requirements.md` is the authority on *what* the plugin does;
`docs/implementation-guide.md` covers the architecture.

---

## Next steps

- [API Integration](API-Integration) — writing a module
- [Installation](Installation) — deploying what you built
