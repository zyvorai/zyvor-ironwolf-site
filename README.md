<div align="center">

# IronWolf

[![Docs](https://img.shields.io/badge/docs-zyvorai.github.io%2Fzyvor--ironwolf--site-0071e3?style=flat-square&labelColor=1d1d1f)](https://zyvorai.github.io/zyvor-ironwolf-site/)
[![Metal3](https://img.shields.io/badge/Metal3-BareMetalHost-00ADD8?style=flat-square&labelColor=1d1d1f)](https://metal3.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-operator-326CE5?style=flat-square&labelColor=1d1d1f&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![License: Zyvor Production v2.0](https://img.shields.io/badge/License-Zyvor%20Production%20v2.0-0071e3)](LICENSE)

[![Book a demo](https://img.shields.io/badge/Book_a_demo-0071e3?style=for-the-badge)](https://zyvor.dev/schedule?utm_source=github&utm_medium=ironwolf&utm_campaign=readme_hero)
[![60-day evaluation](https://img.shields.io/badge/60--day_evaluation-000000?style=for-the-badge)](https://zyvor.dev/poc?utm_source=github&utm_medium=ironwolf&utm_campaign=readme_hero)
[![Read the docs](https://img.shields.io/badge/Read_the_docs-63e6be?style=for-the-badge)](https://zyvorai.github.io/zyvor-ironwolf-site/)

<img src="assets/hero/ironwolf-hero-dark.jpg" alt="IronWolf — Metal3 bare-metal automation for enterprise fleets" width="100%">

### Claim the metal. Keep the fleet honest.

**IronWolf extends Metal3 Bare Metal Operator** with enterprise fleet automation: ClusterClaim scheduling, firmware compliance, host quarantine, two-person approvals, and a production dashboard — packaged so `helm install` feels finished.

**ClusterClaim + what-if** · **Fleet health grade** · **Quarantine** · **Approvals** · **Product package seeds**

[**Docs site**](https://zyvorai.github.io/zyvor-ironwolf-site/) · [**Library**](https://zyvorai.github.io/zyvor-ironwolf-site/library.html) · [**OpenAPI**](docs/openapi/ironwolf-dashboard-api.yaml) · [**Talk to Zyvor**](https://zyvor.dev/?utm_source=github&utm_medium=ironwolf&utm_campaign=readme_hero)

[Client overview (PDF)](docs/IronWolf-Client-Overview.pdf)

</div>

---

> **This repository publishes documentation and the product site only.** There is no product source code here. Operator images, Helm charts, and the dashboard ship with your commercial package; this page describes them.

## Why IronWolf

| When this happens… | IronWolf gives you… |
|---|---|
| You need bare metal for a control plane and workers, yesterday | ClusterClaim scheduling with binpack, spread, or topology-aware strategies |
| You’re not sure the claim will fit | What-if dry-run and a capacity plan against live inventory |
| Firmware drift is invisible until something breaks | Fleet firmware compliance with JSON and CSV export |
| A host is unsafe but still in the pool | Quarantine that blocks destructive mutations until cleared |
| Power-off / deprovision needs two people | Approval workflow with optional Slack or webhook notify |
| Helm left you with a blank install | Product package seeds: branding, notify prefs, starter AlertPolicy, readiness API |

IronWolf sits on Metal3 BareMetalHost. It does not replace Ironic or BMO — it automates the day-2 fleet around them.

## The console

Store-style dashboard for hosts, approvals, and capacity planning. Light and dark themes; quarantine and two-person review are first-class.

| Light | Dark |
|---|---|
| <img src="assets/screens/hosts-desktop-light.jpg" alt="Hosts browse, light"> | <img src="assets/screens/hosts-desktop-dark.jpg" alt="Hosts browse, dark"> |
| <img src="assets/screens/approvals-desktop-light.jpg" alt="Approvals, light"> | <img src="assets/screens/capacity-desktop-dark.jpg" alt="Capacity planner, dark"> |

*UI frames are product concept shots of the IronWolf dashboard language (hosts, approvals, capacity).*

## What’s in the product package

| Area | What you get |
|---|---|
| **Operator** | CRDs and controllers for claims, pools, firmware, power, energy, security, remediation, backups, restores |
| **Dashboard** | Store-style UI for hosts, claims, approvals, capacity, firmware compliance, observability |
| **Helm seeds** | `values-production.yaml` + `values-package.yaml` for branding, notify prefs, starter AlertPolicy |
| **Readiness** | `GET /api/v1/package/readiness` checklist for CRDs, operator pods, Grafana, approvals |
| **Fleet ops** | Health score, quarantine, dry-run, capacity plan, WS fan-out for approvals and bootstrap jobs |
| **IaC** | Terraform typed resources and Crossplane composition examples (with your package) |

## Install

Needs a cluster with Metal3 Bare Metal Operator (and Ironic for real hardware). Charts and images come with the commercial package.

```bash
helm upgrade --install ironwolf oci://ghcr.io/zyvorai/charts/ironwolf \
  --namespace ironwolf-system --create-namespace \
  -f values-production.yaml \
  -f values-package.yaml \
  --set dashboard.observability.grafanaUrl=http://HOST:30301

# Package readiness
curl -sS -H "X-API-Key: $IRONWOLF_API_KEY" \
  https://dashboard/api/v1/package/readiness
```

Full walkthrough: [docs/getting-started.md](docs/getting-started.md) · Helm reference: [docs/helm-values.md](docs/helm-values.md)

## Documentation

📖 **[Browse the docs site](https://zyvorai.github.io/zyvor-ironwolf-site/)** — landing, library, and guides.

| Guide | |
|---|---|
| [Getting started](docs/getting-started.md) | Install, license, first claim |
| [Using the dashboard](docs/customer/using-the-dashboard.md) | Approvals, quarantine, capacity |
| [Production checklist](docs/production-checklist.md) | Operator runbook (ops gates) |
| [Hardware certification](docs/guides/hardware-certification.md) | Matrix + physical BMC profiles |
| [OpenAPI](docs/openapi/ironwolf-dashboard-api.yaml) | Dashboard REST contract |
| [Architecture](docs/architecture.md) | Operator + dashboard + Metal3 |
| [Operations](docs/operations-guide.md) | Day-2 runbooks |
| [Troubleshooting](docs/troubleshooting.md) | Common failure modes |

## What we don’t claim yet

- Controller unit coverage is still climbing toward a 50%+ campaign on a large upstream BMH surface — not a package install blocker.
- Physical BMC certification profiles are secret-gated (`IRONWOLF_BMC_*`) and run in nightly CI when configured.
- Lab release E2E and Terraform Registry publish need CI secrets on your side.
- Production HA (TLS, Redis WS bridge, license) is an operator runbook, not a checkbox we flip for you.

## Pricing

| Plan | Elsewhere (USD, excl. tax) | India (INR, incl. 18% GST) |
|---|---|---|
| Professional | USD 400 per bare-metal node per year | INR 39,648 per bare-metal node per year |
| Enterprise | USD 650 per bare-metal node per year | INR 64,428 per bare-metal node per year |
| Annual minimum | USD 3,000 | INR 297,360 |

Volume: 256-499 nodes -10%, 500-999 -15%, 1,000 and above -20%; multi-year: 2 years -5%, 3 years -10%; discounts capped at 25% together. Minimums are annual contract values and apply after discounts.

Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking where a buy page exists; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact [sales@zyvor.dev](mailto:sales@zyvor.dev).

Trial: a 30-day trial key is available at [zyvor.dev/contact?intent=trial&product=ironwolf](https://zyvor.dev/contact?intent=trial&product=ironwolf). Buy / get a quote: [zyvor.dev/buy](https://zyvor.dev/buy).

## Talk to Zyvor

[Book a demo](https://zyvor.dev/schedule?utm_source=github&utm_medium=ironwolf&utm_campaign=readme_cta) · [60-day evaluation](https://zyvor.dev/poc?utm_source=github&utm_medium=ironwolf&utm_campaign=readme_cta) · [sales@zyvor.dev](mailto:sales@zyvor.dev)

---

<div align="center">

**IronWolf** by [Zyvor AI Labs](https://zyvor.dev) · © 2026 · [Site](https://zyvorai.github.io/zyvor-ironwolf-site/) · [License](LICENSE)

</div>

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([IronWolf site Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
