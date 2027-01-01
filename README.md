<p align="center">
  <a href="https://buntatoes.dev/">
    <img src="./banner-h.svg" alt="buntatoes — systems software, compilers, Linux and FreeBSD" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/buntatoes"><img src="https://komarev.com/ghpvc/?username=buntatoes&amp;color=blue&amp;style=flat" alt="Profile views" /></a>
  <a href="https://buntatoes.dev/"><img src="https://img.shields.io/badge/web-buntatoes.dev-111827.svg" alt="buntatoes.dev" /></a>
  <a href="https://h-lang.dev/"><img src="https://img.shields.io/badge/language-h--lang.dev-e62429.svg" alt="h-lang.dev" /></a>
  <a href="https://langbench.org/"><img src="https://img.shields.io/badge/benchmarks-langbench.org-2563eb.svg" alt="langbench.org" /></a>
  <a href="mailto:hlnproject@proton.me"><img src="https://img.shields.io/badge/email-hlnproject%40proton.me-334155.svg" alt="hlnproject@proton.me" /></a>
</p>

<p align="center">
  Serious contributors and contributions are welcome — see each repository's <code>CONTRIBUTING.md</code>.
</p>

<p align="center">
  <a href="#h-ecosystem"><strong>H Ecosystem</strong></a> ·
  <a href="#systems--compatibility"><strong>Systems</strong></a> ·
  <a href="#developer-tools"><strong>Dev Tools</strong></a> ·
  <a href="#ecosystem-map"><strong>Stack Map</strong></a> ·
  <a href="#quick-commands"><strong>Quick Commands</strong></a> ·
  <a href="#links"><strong>Links</strong></a>
</p>

---

<a id="h-ecosystem"></a>

<details open>
<summary><strong>H Ecosystem (<a href="https://github.com/hlangdev">hlangdev</a>)</strong> — Languages, runtime, and benchmarks</summary>

<br />

| Project | License | What it does |
| :--- | :---: | :--- |
| **[h-lang](https://github.com/hlangdev/h-lang)** | [![Apache-2.0](https://img.shields.io/badge/Apache--2.0-blue.svg)](https://github.com/hlangdev/h-lang/blob/main/LICENSE) | Self-hosted systems language (`hlc`) with static typing, nil safety, optional GC, LLVM/C11 backends, and freestanding WebAssembly. |
| **[hv-lang](https://github.com/hlangdev/hv-lang)** | [![Apache-2.0](https://img.shields.io/badge/Apache--2.0-blue.svg)](https://github.com/hlangdev/hv-lang/blob/main/LICENSE) | Security-hardened userspace dialect of H (`hvc`) with Broker/Target OS sandboxing, provenance tracking, and verified policy bytecode. |
| **[hbench](https://github.com/hlangdev/hbench)** | [![BSD-3-Clause](https://img.shields.io/badge/BSD_3--Clause-green.svg)](https://github.com/hlangdev/hbench/blob/main/LICENSE) | Cross-language speed, Peak RSS memory, and equal-program code conciseness suite powering [langbench.org](https://langbench.org). |

</details>

<a id="systems--compatibility"></a>

<details open>
<summary><strong>Systems &amp; Compatibility</strong> — Disk imaging, logging, and mod management</summary>

<br />

| Project | License | What it does |
| :--- | :---: | :--- |
| **[cinderboot](https://github.com/buntatoes/cinderboot)** | [![LGPL-2.1](https://img.shields.io/badge/LGPL--2.1-red.svg)](https://github.com/buntatoes/cinderboot/blob/main/LICENSE) | Bootable USB creator for Linux and Windows in H with small C OS shims. Linux multiboot, Windows 10/11 ISOs, SHA-256 read-back verification, desktop UI, and CLI. |
| **[shunt](https://github.com/buntatoes/shunt)** | [![MITNC-1.1](https://img.shields.io/badge/MITNC--1.1-black.svg)](https://github.com/buntatoes/shunt/blob/main/LICENSE) | Automotive and battery-lab ASAM MDF4/MDF4.3 and CAN DBC viewer, live logger, and CLI written in H. |
| **[samm-linux](https://github.com/buntatoes/samm-linux)** | [![MIT](https://img.shields.io/badge/MIT-yellow.svg)](https://github.com/buntatoes/samm-linux/blob/main/LICENSE) | Unofficial Linux mod manager for Sonic Adventure DX (App ID 71250) and Sonic Adventure 2 (App ID 213610) via Steam and Proton. Reads/writes standard `mod.ini` and `*ModLoader.ini` files directly, with load-order profiles, conflict detection, safe archive extraction, Steam launch, native desktop GUI, and CLI. Ships zero copyrighted assets, logos, or DLLs. |

</details>

<a id="developer-tools"></a>

<details open>
<summary><strong>Developer Tools</strong> — Static analysis, hygiene, ABI checks, and code indexing</summary>

<br />

| Project | License | What it does |
| :--- | :---: | :--- |
| **[airlock](https://github.com/buntatoes/airlock)** | [![MITNC-1.1](https://img.shields.io/badge/MITNC--1.1-black.svg)](https://github.com/buntatoes/airlock/blob/main/LICENSE) | Multicore pre-commit and release artifact scanner written in OCaml 5 with zero external dependencies. |
| **[ripple](https://github.com/buntatoes/ripple)** | [![MIT-CMU](https://img.shields.io/badge/MIT--CMU-yellow.svg)](https://github.com/buntatoes/ripple/blob/main/LICENSE) | Multi-repository workspace status matrix, dependency graph, hygiene doctor, and streaming topological parallel test runner in Haskell (Rust, Go, Node.js, Python, Haskell, Zig, Make, and H) with zero external dependencies. |
| **[sightline](https://github.com/buntatoes/sightline)** | [![GPL-3.0](https://img.shields.io/badge/GPL--3.0-red.svg)](https://github.com/buntatoes/sightline/blob/main/LICENSE) | Local code knowledge graph CLI and stdio MCP server in H. Indexes H, C/C++, and Zig into SQLite with FTS5 search and blast-radius queries. |
| **[scalpel](https://github.com/buntatoes/scalpel)** | [![GPL-3.0](https://img.shields.io/badge/GPL--3.0-red.svg)](https://github.com/buntatoes/scalpel/blob/main/LICENSE) | PHP 8.6 static analyzer and architectural linter in Scala 3, paired with a PHP 8.6 CLI and web report dashboard. |
| **[stride](https://github.com/buntatoes/stride)** | [![GPL-3.0](https://img.shields.io/badge/GPL--3.0-red.svg)](https://github.com/buntatoes/stride/blob/main/LICENSE) | Cross-platform ABI and binary struct layout verifier in Scala 3 and F#. |

</details>

---

<a id="ecosystem-map"></a>

<details>
<summary><strong>Ecosystem Map</strong> — Click to view how the projects fit together</summary>

<br />

```mermaid
flowchart LR
  H["h-lang (hlc)"] --> HV["hv-lang (hvc)"]
  H --> HB["hbench"]
  HV --> HB
  H --> CB["cinderboot"]
  H --> SN["shunt"]
  H --> SL["sightline"]
  AL["airlock"] -. "hygiene gate" .-> H
  RP["ripple"] -. "workspace tests" .-> H
  ST["stride"] -. "ABI checks" .-> H
  ST -. "ABI checks" .-> SH
  SC["scalpel"]
```

</details>

<a id="quick-commands"></a>

<details>
<summary><strong>Quick Commands</strong> — Click to expand install commands for H, HV, and hbench</summary>

<br />

```sh
# Install H (Linux, macOS, FreeBSD)
curl -fsSL https://h-lang.dev/install.sh | sh

# Install HV (requires hlc)
curl -fsSL https://raw.githubusercontent.com/hlangdev/hv-lang/main/scripts/install.sh | sh

# Homebrew (Linux & macOS)
brew tap hlangdev/hlang
brew install h-lang hv-lang hbench
```

</details>

<details>
<summary><strong>Languages &amp; Focus Areas</strong> — Click to expand</summary>

<br />

| Area | Stack |
| :--- | :--- |
| Compilers &amp; runtimes | H, HV, C11, LLVM, WebAssembly |
| OS &amp; compatibility | Linux (`x86_64`, `aarch64`), FreeBSD (`x86_64`), Wayland / X11, Vulkan |
| Verification &amp; tooling | Haskell, OCaml 5, Scala 3, F#, SQLite FTS5, PHP 8.6 |

</details>

---

<a id="links"></a>

## Links

- **Catalog:** [buntatoes.dev](https://buntatoes.dev/)
- **H Ecosystem:** [github.com/hlangdev](https://github.com/hlangdev) · [h-lang.dev](https://h-lang.dev/) · [langbench.org](https://langbench.org/)
- **Repositories:** [github.com/buntatoes](https://github.com/buntatoes?tab=repositories)
- **Contact:** [hlnproject@proton.me](mailto:hlnproject@proton.me)
