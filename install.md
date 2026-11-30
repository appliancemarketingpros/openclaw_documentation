---
title: Install
source_url: https://docs.openclaw.ai/install
scraped_at: 2026-11-30
---

**Note**

Git installs (`--install-method git`) build from source. The current full-build guard requires at least a 4352 MiB Node heap, plus memory for native bundling and other build stages; a 4 GiB machine or container cannot meet the default budget. The roughly 4.7 GB runtime-bundling peak reported by the guard is not a total-memory guarantee for the entire build. On smaller hosts, use the default npm installer below, which installs prebuilt OpenClaw JavaScript. For containers, increase the container memory limit; extra host RAM alone does not raise it.