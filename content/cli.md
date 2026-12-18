---
eleventyNavigation: { parent: More, key: CLI }
title: <em>One</em> CLI
description: https://github.com/open-sveti/one/tree/main/cli
bricks:
  - path: https://raw.githubusercontent.com/open-sveti/one/refs/heads/main/cli/README.md
    section: content
  - md: |-
      ---
      ## <sup style>Appendix</sup>
      How it works:
  - path: "https://raw.githubusercontent.com/open-sveti/one/refs/heads/main/cli/package.json"
    wrap: ["```json\n", "\n```"]
---

### Find and kill hanging 11ty processes <sub style>(and others)</sub>

```sh
P='buildawesome|eleventy|tailwind|\.bin/serve' && pgrep -fl "$P" && read -r _ && pkill -f "$P"
```
