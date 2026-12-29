# Hi, I'm David 👋

**Barcelona ⇄ Tokyo** · on GitHub since 2015 · permanently in the wrong time zone for somebody

I make databases behave, and I build bots that tell me when they don't.

## The short version

- 🗄️ **Databases are my thing.** MySQL replication, Couchbase clusters, the lot. If it stores data and can fail at 3 a.m., I have opinions about it.
- 📈 **If it isn't monitored, it doesn't exist.** I collect Prometheus exporters the way other people collect sneakers.
- 🤖 **I automate conversations.** WhatsApp, Telegram, Viber: if an app has a chat window, I have probably written a bot for it.
- 🔭 **Everything I ship speaks OpenTelemetry.** Metrics, traces and logs, all landing in Grafana, with Tempo keeping the traces. If a request gets lost in my homelab, I can show you the exact span where it gave up.
- 🏠 **My light bulbs run custom firmware.** Zigbee is a lifestyle, not a protocol.

## What my repos say about me

Most of my work lives in the [martinezsaweczko](https://github.com/martinezsaweczko) organization.

| Evidence | Diagnosis |
| --- | --- |
| [WhatsappBot](https://github.com/martinezsaweczko/WhatsappBot), [whatsapp-golang](https://github.com/martinezsaweczko/whatsapp-golang) and [notifierWhatsapp](https://github.com/martinezsaweczko/notifierWhatsapp) | I wrote a WhatsApp bot, then rewrote it in Go, then wrote a second service so my servers could message me too. |
| [telegramDownloader](https://github.com/martinezsaweczko/telegramDownloader), [telegram-download-golang](https://github.com/martinezsaweczko/telegram-download-golang) and [newspaper](https://github.com/martinezsaweczko/newspaper) | I automated downloading the newspaper from Telegram. Twice, in two languages. Then I built a private newsstand to read it. |
| [k8s-homelab](https://github.com/martinezsaweczko/k8s-homelab) and [k8s-homelab-gitops](https://github.com/martinezsaweczko/k8s-homelab-gitops) | My house has a Kubernetes cluster, and the cluster has a deployment process. |
| [homeNetwork](https://github.com/martinezsaweczko/homeNetwork) | 700 KB of RouterOS scripts. The home Wi-Fi has version control and, frankly, better change management than most companies. |
| [proxysql-stale-connection-playground](https://github.com/martinezsaweczko/proxysql-stale-connection-playground), [prometheus-alertmanager-playground](https://github.com/martinezsaweczko/prometheus-alertmanager-playground) and [Ansible_MySQL](https://github.com/martinezsaweczko/Ansible_MySQL) | When a database misbehaves, I build it a lab so it can misbehave again under observation. |
| [claudeai-api](https://github.com/martinezsaweczko/claudeai-api), [llm-business-finetune](https://github.com/martinezsaweczko/llm-business-finetune) and [secondbrain](https://github.com/martinezsaweczko/secondbrain) | I fine-tune LLMs on a CPU, which is a hobby for patient people. I also talk to my notes, and they answer. |
| [family-ledger](https://github.com/martinezsaweczko/family-ledger) | The joint bank account has a dashboard. Romance is not dead, it's in MySQL. |
| The OpenTelemetry imports in [whatsapp-golang](https://github.com/martinezsaweczko/whatsapp-golang), [claudeai-api](https://github.com/martinezsaweczko/claudeai-api), [telegram-download-golang](https://github.com/martinezsaweczko/telegram-download-golang) and [go-api-template](https://github.com/martinezsaweczko/go-api-template) | My WhatsApp bot has distributed tracing. It is one bot. I regret nothing. |
| [go-api-template](https://github.com/martinezsaweczko/go-api-template) and [go-http-client](https://github.com/martinezsaweczko/go-http-client) | I got tired of writing the same Go service, so I wrote it one last time. |

## Preferences, as observed in the wild

| I reach for | When |
| --- | --- |
| **Go** | It has to run for years and nobody should need to touch it. |
| **Python** | It has to work by tonight. |
| **Shell** | It was supposed to be three lines. |
| **TypeScript + Svelte** | A human other than me has to look at it. |
| **RouterOS script** | The router started it. |

Other strongly held beliefs:

- An alert that nobody reads is a log line with ambitions.
- A manual task done twice is a bot waiting to be written.
- Replication lag is a feeling as much as a metric.
- Three pillars of observability, and I want all three: metrics tell me something is wrong, traces tell me where, logs tell me it was my fault.
- The best notification channel is the one you already have open, which is why my servers message me on WhatsApp.

## Currently

Teaching AI agents new skills, so the bots can eventually write the bots.

## Numbers, because of course there's a dashboard

Public repos in [martinezsaweczko](https://github.com/martinezsaweczko), counted on 29 December 2026:

| Public repos | Written from scratch | Forks | Stars |
| :---: | :---: | :---: | :---: |
| 28 | 20 | 8 | 2 (both cherished) |

Languages in the 20 repos written from scratch, by bytes of code:

| Language | Share | |
| --- | ---: | --- |
| Go | 39.2% | `████████████████░░░░░░░░░░░░░░░░░░░░░░░░` |
| TypeScript | 23.4% | `█████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |
| RouterOS Script | 9.8% | `████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |
| CSS | 9.2% | `████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |
| HTML | 6.1% | `██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |
| Svelte | 6.0% | `██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |
| JavaScript | 2.2% | `█░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |
| Python | 1.9% | `█░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |
| Shell, Makefile, Dockerfile, Jinja | 2.3% | `█░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` |

---

*This README is monitored. If you found a typo, an alert has already fired.*
