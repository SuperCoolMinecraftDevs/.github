```
 ______     __  __     ______   ______     ______     ______     ______     __
/\  ___\   /\ \/ /    /\  == \ /\  ___\   /\  ___\   /\  __ \   /\  ___\   /\ \
\ \___  \  \ \  _"-.  \ \  __< \ \ \____  \ \ \____  \ \ \/\ \  \ \  __\   \ \ \____
 \/\_____\  \ \_\ \_\  \ \_\ \_\ \ \_____\  \ \_____\  \ \_____\  \ \_____\  \ \_____\
  \/_____/   \/_/\/_/   \/_/ /_/  \/_____/   \/_____/   \/_____/   \/_____/   \/_____/
```

**We build the infrastructure Minecraft never gave you.**

Not mods. Not resource packs. The layer underneath — operating systems,
runtimes, and servers — for people who think "vanilla" is a starting point,
not a ceiling.

---

## What we build

| Project | What it does | Status |
| --- | --- | --- |
| [**PhantomMC**](https://github.com/SuperCoolMinecraftDevs/PhantomMC) | A diskless Minecraft appliance. Boot from USB, pull the stick out, play entirely from RAM. Nothing touches your drives. | ![status](https://img.shields.io/badge/status-pre--alpha-orange?style=flat-square) |
| [**OmniRuntime**](https://github.com/SuperCoolMinecraftDevs/OmniRuntime) | Run Minecraft server plugins written in Rust, Go, or Python. A WebAssembly host for Paper with sandboxing and real hot reloading. | ![status](https://img.shields.io/badge/status-early%20development-yellow?style=flat-square) |

More projects land here as they're ready to be seen. Watch this org, or star a
repo, to know when that happens.

## How we work

A few things stay true across everything we ship:

- **Every expensive decision gets an ADR.** If a project made a tradeoff worth
  arguing about, it's written down in `docs/adr`, not buried in a commit message.
- **A broken build never becomes a release.** CI gates every merge.
- **We say what a project doesn't do.** Scope creep is a bug. Each README has
  a section on what's deliberately out of bounds.
- **Small commits, honest status badges.** "Pre-alpha" means pre-alpha.

## Contributing

Each project has its own `CONTRIBUTING.md` with specifics, but the shape is
the same everywhere: open an issue before a big PR, keep commits small, and
expect a decision record if you're proposing something structural. See the
[org-wide contributing guide](https://github.com/SuperCoolMinecraftDevs/.github/blob/main/CONTRIBUTING.md)
for the default if a repo doesn't spell it out itself.

## Security

Found a vulnerability? Please don't open a public issue — see
[SECURITY.md](https://github.com/SuperCoolMinecraftDevs/.github/blob/main/SECURITY.md).
