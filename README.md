<div align="center">

<img src="./assets/logo.png" alt="TimeEconomyPlugin Logo" width="300">

<br>

# ⏳ TimeEconomyPlugin

### Official Minecraft Plugin

Developed by **SpectroDinner DEV**

A project by **SpectroDinner™**

> *A modular Minecraft gameplay ecosystem where playtime is the currency. Built with Java 25 and Paper API.*

<br>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=23&pause=1800&color=58A6FF&center=true&vCenter=true&width=1000&lines=A+day+has+24+hours.+You+get+3.;v2.0.0+%E2%80%94+The+Void+Update;Built+with+Paper+API;Modular+Architecture;SpectroDinner+DEV" alt="A day has 24 hours. You get 3.">

<br>

<img src="https://img.shields.io/badge/Minecraft-26.1.2+-5CB85C?style=for-the-badge" alt="Minecraft 26.1.2 or newer">
<img src="https://img.shields.io/badge/Java-25-E76F00?style=for-the-badge" alt="Java 25">
<img src="https://img.shields.io/badge/Paper-API-2D9CDB?style=for-the-badge" alt="Paper API">
<img src="https://img.shields.io/badge/Version-v2.0.0-blue?style=for-the-badge" alt="Version 2.0.0">
<img src="https://img.shields.io/badge/Status-Released-success?style=for-the-badge" alt="Released">
<img src="https://img.shields.io/badge/Build-Maven-C71A36?style=for-the-badge" alt="Maven">
<img src="https://img.shields.io/badge/License-SPSL-8A2BE2?style=for-the-badge" alt="SPSL license">

<br><br>

<a href="https://github.com/Elmoderador/TimeEconomyPlugin/releases">
<img src="https://img.shields.io/badge/GitHub-Releases-181717?style=for-the-badge&logo=github" alt="GitHub Releases">
</a>
<a href="https://modrinth.com/plugin/timeeconomyplugin">
<img src="https://img.shields.io/badge/Modrinth-Download-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white" alt="Modrinth">
</a>

</div>

---

# 📖 Table of Contents

- [📖 About](#-about)
- [⭐ Project Philosophy](#-project-philosophy)
- [📊 Technical Overview](#-technical-overview)
- [📋 Requirements](#-requirements)
- [🧩 Core Systems](#-core-systems)
- [🛠️ Installation](#%EF%B8%8F-installation)
- [⚙️ Configuration](#%EF%B8%8F-configuration)
- [🏗️ Architecture](#%EF%B8%8F-architecture)
- [📂 Project Structure](#-project-structure)
- [🔨 Building From Source](#-building-from-source)
- [📦 Releases and Versioning](#-releases-and-versioning)
- [🤝 Contributing](#-contributing)
- [🔐 Security](#-security)
- [❓ FAQ](#-faq)
- [❤️ Credits](#%EF%B8%8F-credits)
- [📜 License](#-license)

---

# 📖 About

**TimeEconomyPlugin** is a Paper plugin where **playtime is the currency**. Every player has 3 hours per day. When they run out, the player is out until midnight. Banks, debts, jobs, an auction house, classes, clans and a whole second world are built on top of that one rule.

Instead of combining many unrelated plugins, TimeEconomyPlugin keeps its gameplay systems in one codebase, so they share the same player data, menus, languages and rules.

It is developed by **SpectroDinner DEV**, the software development branch of **SpectroDinner™**.

> [!NOTE]
> This page is the technical side of the project. For a player and server owner overview, see the [Modrinth page](https://modrinth.com/plugin/timeeconomyplugin). For what changed in this version, see the [release notes](https://github.com/Elmoderador/TimeEconomyPlugin/releases).

---

# ⭐ Project Philosophy

- 🎮 **Gameplay first.** Systems should feel natural inside Minecraft, not like something bolted on.
- ⚖️ **Balance matters.** Power always comes with progression, limits and a cost. The goal is interesting mechanics, not bigger numbers.
- 🛠️ **Quality and maintainability.** Clean code, modular design, clear documentation. What doesn't meet that is redesigned or removed.

---

# 📊 Technical Overview

| Property | Value |
|-----------|-------|
| 📌 Current version | v2.0.0 — The Void Update |
| 🎮 Minecraft | 26.1.2+ (`api-version: 26.1`) |
| 🔧 Server API | Paper API |
| ☕ Java | 25 to run and to build (bytecode level 21) |
| 📦 Build tool | Maven, one parent POM for Paper and Velocity |
| 🗄️ Storage | YAML, written atomically. No database |
| 🔌 Required dependencies | None |
| 🌉 Compatibility | Java Edition, Bedrock (Geyser/Floodgate), offline mode |
| 🌍 Languages | 5: Spanish, English, Basque, Swedish and German |
| 📝 Localization keys | 1,900+ per language |
| 📂 Java files | 370+ in the plugin |
| ⌨️ Commands | 62 |
| 📜 License | SpectroDinner Public Source License |

---

# 📋 Requirements

| Required | Version |
|------------|---------|
| 🔧 Paper | 26.1.2 or newer |
| ☕ Java | 25 |

> [!IMPORTANT]
> v2.0.0 does not load on Minecraft 1.21.x servers.
>
> **Citizens is no longer required.** It is now an optional integration.

## Optional integrations

All of them are detected at startup. If one is missing, the plugin uses its own fallback.

| Plugin | Purpose | Without it |
|--------|---------|------------|
| 👥 Citizens | Player-like service NPCs and the class cinematic | Villagers and a simpler animation |
| 🌉 Geyser / 🔑 Floodgate | Bedrock players and their authentication | Java Edition only |
| 🔄 ViaVersion / ViaBackwards / ViaRewind | Other client versions | Only the server's own version |
| 🔧 Velocity | Hybrid premium and non-premium login, by adding the same jar to the proxy (3.5.1 or newer) | Standard login |

> [!TIP]
> Citizens builds are tied to a Minecraft version. Use one that supports yours: for 26.1.2, that is a 2.0.44 build with `v26_1_R1` support.

---

# 🧩 Core Systems

| System | What it includes | Main entry points |
|---------|------|-------------|
| ⏳ **Time economy** | Daily budget, bank, debts, auction house, Time Shop, kits, time chests, flight passes | `/tiempo`, `/ah`, `/shop`, `/kit` |
| 📈 **Progression** | Jobs, contracts, achievements, titles, challenges, mastery, prestige, streaks, seasons | `/work`, `/contracts`, `/challenges`, `/mastery`, `/prestige` |
| ⚔️ **Classes** | Six classes, two perks and two drawbacks each, one exclusive perk per class | `/clase` |
| 🌌 **The Void** | Second world, Altar, thirteen bosses, Atlas, Forge, relics, rifts and pulses | `/void` |
| ⏱️ **Endgame** | Clock Challenge, Armory of the Twelve Hours, Minutemen | `/void reto`, `/void arsenal`, `/void minutero` |
| 🗡️ **Gear** | Legendary Spear, Void Spear, Void Armor and the weapons of the guardians | `/void forja`, `/claim` |
| 🕯️ **Server memory** | The Path (tutorial), Time Capsules, the Chronicle | `/camino`, `/capsula`, `/cronica` |
| 🏰 **Community** | Clans, clan chat, reputation, profiles, events, suggestions | `/clan`, `/profile`, `/event`, `/suggest` |
| 🧭 **Travel** | Homes, warps, teleport requests, multiple worlds | `/home`, `/warp`, `/tpa`, `/mundo` |
| 🛡️ **Staff** | Staff mode, vanish, sanctions, history, trust levels | `/staff`, `/trust`, `/setup` |
| 🔐 **Authentication** | Register and login for offline mode, automatic bypass for verified accounts | `/register`, `/login` |
| 🤖 **Discord and REST** | HTTP bridge, webhook events and a standalone bot | `bridge.yml` |

`/menu` opens the main menu, from which almost everything can be reached.

## Development status

| Component | Status |
|-----------|:------:|
| Plugin core, economy, classes and gear | ✅ Released |
| The Void | ✅ Released |
| Clans, authentication and staff tools | ✅ Released |
| Discord bot and REST bridge | ✅ Released |
| Balance of the new bosses | 🟡 Looking for feedback |
| Basque, Swedish and German translations | 🟡 Need a native review |
| Documentation | 🟡 Improving |

---

# 🛠️ Installation

1. Download `TimeEconomy.jar` from the [latest release](https://github.com/Elmoderador/TimeEconomyPlugin/releases).
2. Place it inside your server's `plugins` folder and start the server.
3. Set the server language in `plugins/TimeEconomy/config.yml`. The default is Spanish (`es_es`). For English, use `idioma: en_US`.
4. Type `/void` once to create the Void world. Expect a pause of about two seconds, only that time.

| Release file | Where it goes |
|---|---|
| `TimeEconomy.jar` | `plugins/` of your Paper server. Optionally, also `plugins/` of your Velocity proxy |
| `TimeEconomy-v2.0.0.zip` | Full source, Discord bot and compiled jars |

**One jar, two platforms.** Paper reads `plugin.yml` and Velocity reads `velocity-plugin.json`, so each one starts only its own part. If you had `TimeEconomy-Velocity.jar` on your proxy, delete it before adding `TimeEconomy.jar`. Your config is kept.

> [!WARNING]
> **Updating from an older version?** Stop the server and back up your worlds and `plugins/TimeEconomy` first. Existing config files are kept: new content is added once, without overwriting your changes.

---

# ⚙️ Configuration

Every system has its own commented file in `plugins/TimeEconomy/`. These are the ones you will probably open first:

| File | Controls |
|---|---|
| `config.yml` | Language, homes, auction house, accessibility, premium login |
| `voidgate.yml` | Cost of crossing into the Void and how fast time runs inside |
| `voidbosses.yml` | The bosses. Edit one, or add your own |
| `voidforge.yml` | Forge recipes |
| `shop.yml`, `kits.yml`, `chests.yml` | Economy content |
| `work.yml`, `contracts.yml`, `challenges.yml` | Ways to earn |
| `disenos.yml` | Resource pack |
| `bridge.yml` | REST bridge and Discord webhook |
| `lang/` | Every text in the plugin |

## Network ports

| Port | Used by | Default |
|---|---|---|
| `8150` TCP | Resource pack server. Players must be able to reach it | Off. Toggle it with `/void admin disenos` |
| `8787` TCP | REST bridge | Off, and bound to `127.0.0.1` when enabled |

You can also host the resource pack yourself and set its URL in `disenos.yml`.

---

# 🏗️ Architecture

```text
                      Minecraft Server
                             │
                         Paper API
                             │
                  TimeEconomyPlugin (core)
      profiles · platforms · storage · skins · languages
                             │
      ┌───────────────┬──────┴────────┬────────────────┐
      ▼               ▼               ▼                ▼
   Economy        Progression      The Void       Management
   Bank           Jobs             Altar          Clans
   Auctions       Contracts        Bosses         Staff
   Time Shop      Challenges       Atlas          Trust
   Classes        Prestige         Forge          Authentication
                             │
                             ▼
                    REST bridge (:8787)
                             │
                             ▼
              Discord bot (separate process)
```

- **`core`** holds everything shared: player profiles, Java/Bedrock detection, storage and compatibility between versions.
- **Optional plugins stay optional.** If one of them is missing, that integration is reported as unavailable instead of breaking the startup.
- **Bosses are data.** They are defined in YAML, and their bodies are vanilla display entities, so clients don't need anything installed.
- **Safe writes.** Data files are written aside and swapped in one go. An unreadable file is backed up instead of overwritten.
- **The Discord bot is independent.** It shares no code or files with the plugin, and can run on another machine.

## REST bridge

Disabled by default. Enable it in `bridge.yml`. A token is generated on first start, and every request must send it in the `X-TimeEconomy-Token` header.

| Endpoint | Returns |
|---|---|
| `/api/estado` | Server status |
| `/api/jugador` | A player's time, class, clan and platform |
| `/api/leaderboard` | Player and clan rankings |
| `/api/void` | Altar, guardians and portal |
| `POST /api/admin/tiempo` | Adds or removes time |

> [!CAUTION]
> Treat the token like a password, and don't expose the bridge port to the internet.

---

# 📂 Project Structure

This is the layout of the source included in `TimeEconomy-v2.0.0.zip`:

```text
TimeEconomy-v2.0.0/
│
├── pom.xml                     Parent POM: builds Paper + Velocity
├── CHANGELOG.md                Full list of changes (Spanish)
├── LORE.md                     The whole story. Full of spoilers!
│
├── TimeEconomyPlugin/          Paper plugin
│   └── src/main/
│       ├── java/
│       └── resources/          plugin.yml, languages, resource pack
│
├── TimeEconomyVelocity/        Velocity side, bundled into TimeEconomy.jar
├── TimeEconomyDiscordBot/      Discord bot (separate Maven project)
└── TimeEconomyResourcePack/    Python scripts that generate the pack
```

---

# 🔨 Building From Source

You need **JDK 25** and **Maven**.

1. Download and extract `TimeEconomy-v2.0.0.zip` from the [latest release](https://github.com/Elmoderador/TimeEconomyPlugin/releases).
2. Build everything with a single command:

```bash
cd TimeEconomy-v2.0.0
mvn clean package
```

The result, for both Paper and Velocity, is:

```text
TimeEconomyPlugin/target/TimeEconomy.jar
```

The Discord bot is built on its own:

```bash
cd TimeEconomyDiscordBot
mvn clean package
```

---

# 📦 Releases and Versioning

Releases are published on [GitHub](https://github.com/Elmoderador/TimeEconomyPlugin/releases), with the compiled jar, the source and the release notes.

Version numbers use the `MAJOR.MINOR.PATCH` format:

- **Major:** large updates that change the game.
- **Minor:** new features and gameplay systems.
- **Patch:** bug fixes and small improvements.

| Version | Status | Highlights |
|:------:|:------:|-------------|
| 🚀 v2.0.0 | ✅ Released | The Void Update |
| 🔮 Future versions | 📅 Planned | New gameplay and architecture improvements |

---

# 🤝 Contributing

Contributions are welcome: bug reports, ideas, translations, documentation, testing and pull requests.

**Reporting a bug?** Search the [existing issues](https://github.com/Elmoderador/TimeEconomyPlugin/issues) first, then include:

- Steps to reproduce it.
- Your Paper, Java and TimeEconomy versions.
- Other plugins installed.
- The relevant part of `logs/latest.log`. Remove IP addresses and tokens before posting it.

**Sending code?** Respect the existing architecture, keep it simple, and don't add dependencies without discussing it first.

**Most useful right now:**

- ⚔️ Feedback on boss difficulty. They were tested mostly with simulated players.
- 🌍 Reviews of the Basque, Swedish and German texts by native speakers.

---

# 🔐 Security

If you discover a vulnerability, ⚠️ **please don't publish the details in a public issue.**

1. Report it privately.
2. Explain how to reproduce it.
3. Allow time for it to be investigated and fixed.

Security reports are handled with priority.

---

# ❓ FAQ

<details>
<summary><b>Which versions are supported?</b></summary>

Paper 26.1.2 or newer, with Java 25. Spigot and Folia are not tested.

</details>

<details>
<summary><b>Do players need to install anything?</b></summary>

No. The resource pack is optional and only changes how things look.

</details>

<details>
<summary><b>Do I need a database?</b></summary>

No. Everything is stored in YAML files inside `plugins/TimeEconomy`.

</details>

<details>
<summary><b>Do I need Velocity or the Discord bot?</b></summary>

No, both are optional. The Velocity side is only for proxies that accept premium and non-premium players at the same time.

</details>

<details>
<summary><b>Can I use it on my server?</b></summary>

Yes, within the terms of the license. Read [License](#-license) if your server or project is commercial.

</details>

---

# ❤️ Credits

| Role | Member |
|------|--------|
| 🏢 Organization | SpectroDinner™ |
| 💻 Development branch | SpectroDinner DEV |
| 👨‍💻 Lead developer | Elmoderador |

<div align="center">

<img src="https://skillicons.dev/icons?i=java,maven,github" alt="Java, Maven and GitHub">

</div>

If you find TimeEconomyPlugin useful, a ⭐ on the repository helps a lot.

---

# 📜 License

TimeEconomyPlugin is distributed under the **SpectroDinner Public Source License (SPSL)**: source-available and non-commercial. See the [`LICENSE`](./LICENSE) file for the full terms.

Releases published on Modrinth are distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

---

<div align="center">

Created by **SpectroDinner™**

Developed under **SpectroDinner DEV**

<br>

<img src="https://img.shields.io/badge/THANKS_FOR_VISITING-❤-red?style=for-the-badge" alt="Thanks for visiting">

<br><br>

<sub>Copyright © 2024 - SpectroDinner™</sub>
<br>
<sub>Licensed under the SpectroDinner™ Public Source License</sub>

</div>
