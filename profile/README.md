# SuperCoolMinecraftDevs

We build the infrastructure Minecraft never gave you.

Not mods, not resource packs, not launcher skins. The layer underneath: operating systems, runtimes, and servers, for people who think "vanilla" is a starting point rather than a ceiling.

## What we build

| Project | What it does | Status |
| --- | --- | --- |
| [**PhantomMC**](https://github.com/SuperCoolMinecraftDevs/PhantomMC) | A diskless Minecraft appliance. Boot from USB, pull the stick out, play entirely from RAM. Nothing touches your drives. | ![status](https://img.shields.io/badge/status-pre--alpha-orange?style=flat-square) |
| [**OmniRuntime**](https://github.com/SuperCoolMinecraftDevs/OmniRuntime) | Run Minecraft server plugins written in Rust, Go, or Python. A WebAssembly host for Paper with sandboxing and real hot reloading. | ![status](https://img.shields.io/badge/status-early%20development-yellow?style=flat-square) |

More projects will show up here as they're ready. Watch this org, or star a repo, to find out when that happens.

## How we work

A few things stay true across everything we ship:

- **Every expensive decision gets an ADR.** If a project made a tradeoff worth arguing about, it's written down in `docs/adr`, not buried in a commit message.
- **A broken build never becomes a release.** CI gates every merge.
- **We say what a project doesn't do.** Scope creep is a bug, so each README spells out what's deliberately out of bounds.
- **Status badges tell the truth.** If a project says "pre-alpha," it means pre-alpha.

## Contributing

Each project has its own `CONTRIBUTING.md` with specifics, but the shape is the same everywhere: open an issue before a large PR, keep commits small, and expect a decision record if you're proposing something structural. If a repo doesn't spell it out itself, see the [org-wide contributing guide](https://github.com/SuperCoolMinecraftDevs/.github/blob/main/CONTRIBUTING.md) for the default.

## Security

Found a vulnerability? Please don't open a public issue. See [SECURITY.md](https://github.com/SuperCoolMinecraftDevs/.github/blob/main/SECURITY.md) instead.
