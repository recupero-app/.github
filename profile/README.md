<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="icon-dark.svg">
    <img src="icon.svg" alt="Recupero logo" width="96" height="96">
  </picture>
</p>

<h1 align="center">Recupero</h1>

<p align="center"><strong>Smart scheduling. No cloud. No AI. No subscription.</strong></p>

<p align="center">

[Website](https://recupero.dev) ·
[Documentation](https://docs.recupero.dev) ·
[Installation](https://docs.recupero.dev/?page=installation) ·
[Releases](https://github.com/recupero-app/recupero/releases) ·
[Discussions](https://github.com/recupero-app/recupero/discussions)

</p>

Recupero is a self-hosted, resource-efficient calendar assistant. It reads
your tasks, finds time for them in your calendar and reschedules when plans
change. It is for people who keep their tasks and calendars on their own
CalDAV server and want automatic scheduling without handing their data to a
cloud service.

**How it works:** to-dos from your CalDAV task lists → the planner fits them
into free time within your working hours → blocks appear as events in your
calendar, and move when something changes.

## Principles

- **Self-hosted:** runs on your own hardware, down to a small single-board
  computer, as a static binary or a minimal container image.
- **Built on CalDAV:** works with the task lists and calendars you already
  use; Recupero only ever changes its own blocks.
- **No cloud, no AI, no subscription:** no telemetry, rules you can read
  instead of a model, free and open source under the MIT Licence.
- **Resource-efficient:** a small worker written in Rust that asks only for
  what changed.
- **Configured in one file:** `instance.json`, described by a JSON Schema,
  with an optional configuration UI.

## Status

Recupero is in early development. The latest published version is the
pre-release [`0.1.0-rc.1`](https://github.com/recupero-app/recupero/releases/tag/v0.1.0-rc.1),
which loads and checks its configuration but does not schedule yet. The
`main` branch already reads CalDAV to-dos, plans them and writes the blocks
to your calendar; the first stable release, 0.1.0, will ship that.

## Repositories

| Repository | Content |
| --- | --- |
| [recupero](https://github.com/recupero-app/recupero) | The worker, planner and configuration UI (Rust), with Docker images on `ghcr.io` |
| [docs](https://github.com/recupero-app/docs) | Source of the [user documentation](https://docs.recupero.dev): plain Markdown, rendered by [markdown-pages.js](https://github.com/schreibtischhelden/markdown-pages.js) |
| [website](https://github.com/recupero-app/website) | Source of the [project website](https://recupero.dev) |
| [.github](https://github.com/recupero-app/.github) | This profile and the shared community health files |

## Get involved

- Questions and ideas are welcome in
  [Discussions](https://github.com/recupero-app/recupero/discussions), bugs
  and feature requests in [Issues](https://github.com/recupero-app/recupero/issues).
- Develop without a real calendar server:
  [caldav-sandbox-baikal](https://github.com/schreibtischhelden/caldav-sandbox-baikal) by
  schreibtischhelden starts a seeded CalDAV server with one command.
- Read the [contributing guidelines](https://github.com/recupero-app/.github/blob/main/CONTRIBUTING.md)
  and our [code of conduct](https://github.com/recupero-app/.github/blob/main/CODE_OF_CONDUCT.md).
- Found a security issue? Please follow the
  [security policy](https://github.com/recupero-app/.github/blob/main/SECURITY.md)
  and report it privately.
- Need help? See [getting support](https://github.com/recupero-app/.github/blob/main/SUPPORT.md).
