<p align="center">
  <a href="https://truefetch.io/"><img src="https://truefetch.io/brand/truefetch-banner-1500x500.png" alt="TrueFetch — Live web data for workflows and AI agents." width="100%"></a>
</p>

# TrueFetch

**Live web data for workflows and AI agents.**  
Get rich, structured web data through **REST APIs** or **Remote MCP**.

TrueFetch is a web data API platform built for automation workflows, developer pipelines, and AI agents. Every product documents its sources, filters, output fields, and credit billing rules; every response separates verified delivery, valid empty results, partial delivery, and failure.

## Not a marketplace

A marketplace lists many publishers, each with their own inputs, response shapes, error codes, and price units. TrueFetch builds, runs, and maintains every task itself, so one contract covers the whole catalog.

| | |
|---|---|
| **One maintainer** | One official product per task. Built, run, and fixed by TrueFetch, not by a third-party publisher. |
| **One request format** | The same reserved inputs — `query`, `url`, `source`, `limit`, `country` — and one normalized response envelope and error object across every product. |
| **One price list** | One credit balance (`$10` Starter for `10,000` credits, `$1.00` per `1,000` delivered records). Purchased credits never expire. |
| **Pay for delivery** | Charged only for verified delivered results (`$0` on failed runs). Every response reports its own usage and credits charged. |

## Start here

- 🌐 **Website** — [truefetch.io](https://truefetch.io/)
- 📚 **API catalog** — [truefetch.io/products](https://truefetch.io/products/) · structured tasks across jobs, commerce, property, vehicles, video, transcripts, search, and more
- 🧭 **Documentation** — [truefetch.io/docs](https://truefetch.io/docs/) · conventions, response outcomes, errors, and billing design
- 🔌 **Remote MCP** — [truefetch.io/docs/mcp](https://truefetch.io/docs/mcp/) · Streamable HTTP endpoint `https://api.truefetch.io/mcp` (Registry ID `io.truefetch/mcp`)
- 💳 **Pricing** — [truefetch.io/pricing](https://truefetch.io/pricing/) · pay-as-you-go credits, no subscription; eligible new accounts receive `1,000` welcome credits including a `25-credit` trial
- 🤖 **For AI clients** — [`openapi.json`](https://truefetch.io/openapi.json) · [`llms.txt`](https://truefetch.io/llms.txt) · [`auth.md`](https://truefetch.io/auth.md) · [`SKILL.md`](https://truefetch.io/SKILL.md) · [Agent Skills Index](https://truefetch.io/.well-known/agent-skills/index.json)
- 📊 **Reports & Blog** — [truefetch.io/reports](https://truefetch.io/reports/) · [truefetch.io/blog](https://truefetch.io/blog/)
- 📡 **Release status** — [truefetch.io/status](https://truefetch.io/status/)

## Repositories

- [`catalog`](https://github.com/TrueFetch/catalog) — the machine-readable product catalog and fixed sample responses, mirrored from the website build.
- [`jev-job-filter`](https://github.com/TrueFetch/jev-job-filter) — turn a jobs JSON file into a shortlist with TypeSafe Jev: explicit relevance criteria, source links preserved, uncertainty routed for review. Python and TypeScript.

## Where we are

The catalog, API contracts, and Remote MCP integration are actively being prepared for full public release. Check the [release status page](https://truefetch.io/status/) for what is open today.

## Contact

[hello@truefetch.io](mailto:hello@truefetch.io) · [X](https://x.com/TrueFetch_io) · [YouTube](https://www.youtube.com/@TrueFetch) · [Telegram](https://t.me/truefetch) · [Bluesky](https://bsky.app/profile/truefetch.bsky.social) · [Postman](https://www.postman.com/truefetch-3104059) · [Hugging Face](https://huggingface.co/TrueFetch)

Third-party names identify candidate sources or integration contexts. They do not imply endorsement, affiliation, or confirmed support.
