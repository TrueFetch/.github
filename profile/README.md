<p align="center">
  <a href="https://truefetch.io/"><img src="https://truefetch.io/brand/truefetch-banner-1500x500.png" alt="TrueFetch — Web data APIs. Built for workflows and agents." width="100%"></a>
</p>

# TrueFetch

**Web data APIs. Built for workflows and agents.**

TrueFetch is a web data API platform for developers and AI agents. It connects web sources to applications through REST and, as the service opens, to compatible AI clients through MCP. Every product describes its sources, filters, output fields and billing rules; every response separates a completed search, a valid empty answer, partial delivery and failure.

## Not a marketplace

A marketplace lists many publishers, each with their own inputs, response shapes, error codes and price units. TrueFetch builds, runs and fixes every task itself, so one contract covers the whole catalog.

| | |
|---|---|
| **One maintainer** | One official product per task. Built, run and fixed by TrueFetch, not by a third-party publisher. |
| **One request format** | The same reserved inputs — `query`, `url`, `source`, `limit`, `country` — and one response envelope and error object across every product. |
| **One price list** | One credit balance, one set of billing units and one published rate per operation. Purchased credits never expire. |
| **Pay for delivery** | Charged only for delivered results. Every response reports its own usage and credits charged. |

## Start here

- 🌐 **Website** — [truefetch.io](https://truefetch.io/)
- 📚 **API catalog** — [truefetch.io/apis](https://truefetch.io/apis/) · 90 planned tasks across jobs, commerce, property, vehicles, video, transcripts, search and more
- 🧭 **Documentation** — [truefetch.io/docs](https://truefetch.io/docs/) · conventions, response outcomes, errors, billing design
- 💳 **Pricing** — [truefetch.io/pricing](https://truefetch.io/pricing/) · pay-as-you-go credits, no subscription
- 🤖 **For AI clients** — [MCP plan](https://truefetch.io/mcp/) · [`llms.txt`](https://truefetch.io/llms.txt) · [`apis.json`](https://truefetch.io/apis.json)
- ✍️ **Blog** — [truefetch.io/blog](https://truefetch.io/blog/) · guides and documented comparisons, no benchmarks without a recorded experiment
- 📡 **Release status** — [truefetch.io/status](https://truefetch.io/status/)

## Repositories

- [`catalog`](https://github.com/TrueFetch/catalog) — the machine-readable product catalog (`apis.json`, `apis.md`, `llms.txt`) and fixed sample responses, mirrored from the website build.
- [`jev-job-filter`](https://github.com/TrueFetch/jev-job-filter) — turn a jobs JSON file into a shortlist with TypeSafe Jev: explicit relevance criteria, source links preserved, uncertainty routed for review. Python and TypeScript.

## Where we are

Accounts and the workspace are open for testing. The first API, **Job Scraper**, is in development; execution, payments and MCP connections open with the first release. The [release status page](https://truefetch.io/status/) lists what is open today.

## Contact

[hello@truefetch.io](mailto:hello@truefetch.io) · [X](https://x.com/TrueFetch_io) · [YouTube](https://www.youtube.com/@TrueFetch) · [Telegram](https://t.me/truefetch)

Third-party names identify candidate sources or integration contexts. They do not imply endorsement, affiliation or confirmed support.
