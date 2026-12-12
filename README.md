# Matthew Fouts

I lead ecommerce programs and build multiplayer games. I led a same-day delivery rollout across 800+ stores, and I'm developing [Valor MMO](https://www.valormmo.com/) in C++ with Unreal Engine.

[Portfolio](https://www.mattfouts.com/) · [Executive Leadership Résumé](https://www.mattfouts.com/resume/) · [LinkedIn](https://www.linkedin.com/in/matthewfouts/)

## Unreal Engine tools

While testing [Valor MMO](https://www.valormmo.com/), I often need to know what changed between two builds. Two runs can have exactly the same number of failures even when a new test broke and an old one recovered.

[**Unreal Release Guardian**](https://github.com/Yidini/unreal-release-guardian) compares individual tests across automation reports and flags missing coverage, new warnings and slowdowns. In a [reproducible benchmark](https://github.com/Yidini/unreal-release-guardian#reproduce-the-benchmark), it found all 100 introduced failures in two synthetic reports of 10,000 tests each. The median comparison took **53.3 ms** over seven runs on Windows 11 with Python 3.14.

| Tool | What you can try |
| --- | --- |
| [Unreal Network Profiler](https://github.com/Yidini/unreal-network-profiler) | Compare two sample captures where bandwidth drops 10% while packet rate climbs 25%. |
| [Unreal Crash Analyzer](https://github.com/Yidini/unreal-crash-analyzer) | Find the recurring GPU crash in four sample reports without uploading any logs. |
| [Unreal Build Coordinator](https://github.com/Yidini/unreal-build-coordinator) | Plan eight jobs across three machines and export a CI matrix. |

All four tools run offline with the Python standard library. Each repository includes synthetic examples and automated tests.

### Unreal Engine 6 pull requests

I submitted four changes to UE6. Each link shows the current review status.

- [Character movement](https://github.com/UnrealEngine/UnrealEngine/pull/5) — Apply the same time limit when combining moves after a player releases the controls.
- [D3D11 diagnostics](https://github.com/UnrealEngine/UnrealEngine/pull/4) — Preserve the driver's device removal reason when a sync query fails.
- [Insights CSV exports](https://github.com/UnrealEngine/UnrealEngine/pull/6) — Keep timer and thread names containing commas or quotes in one field.
- [Sky lighting](https://github.com/UnrealEngine/UnrealEngine/pull/7) — Synchronize the last two partial sums in the distant skylight shader.

## Websites and projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.sensortags.com/"><img src="images/sensortags.webp" alt="SensorTags Shopify storefront with product search and a quote option"></a>

**[SensorTags](https://www.sensortags.com/)** · Shopify

I updated product photography and added structured data so retailers could find and compare security equipment. [Compare the product photos](https://www.mattfouts.com/work/sensortags-imagery-refresh/).

</td>
<td width="50%" valign="top">
<a href="https://www.valormmo.com/"><img src="images/valor.webp" alt="Valor MMO homepage showing a riverside castle and tournament grounds"></a>

**[Valor MMO](https://www.valormmo.com/)** · C++ and Unreal Engine

I work on multiplayer gameplay and release testing for a medieval MMORPG in pre-alpha. [Explore the website and game development work](https://www.belltowerdigital.com/portfolio/).

</td>
</tr>
</table>

- **[Bell Tower Digital](https://www.belltowerdigital.com/)** — I build websites and integrations for businesses and nonprofits, from Shopify storefronts to custom web applications.
- **[MattFouts.com](https://www.mattfouts.com/)** — I use Python to generate the pages and a Cloudflare Worker to handle redirects and caching. My favorite feature is the [interactive replay of a chess game I won in 2003](https://www.mattfouts.com/#chess).

## Retail launches

At American Eagle, I led the team that launched [same-day delivery with DoorDash](https://www.mattfouts.com/work/same-day-delivery/) across **800+ stores**. I coordinated **30+ technical teams** so the delivery option customers saw at checkout matched what stores could fulfill.

At Rural King, I led the [migration from Magento 1 to Magento 2](https://www.mattfouts.com/work/rural-king-magento-migration/) alongside work on order management and store pickup.

## Ecommerce, web and testing tools

These Python tools run locally with the standard library. Each includes examples and tests.

| Tool | Question it answers |
| --- | --- |
| [Catalog Preflight](https://github.com/Yidini/catalog-preflight) | Which rows in this product CSV have duplicate SKUs or pricing errors? |
| [Canonical Check](https://github.com/Yidini/canonical-check) | After a domain change, do any pages still point search engines to the old address? |
| [Release Test Diff](https://github.com/Yidini/release-test-diff) | Even if the failure count stayed the same, which tests broke, recovered or disappeared? |
