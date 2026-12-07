---
"@cronn/playwright-utils": patch
---

Fix `during` removing the interception before requests sent asynchronously by the action (e.g. on blur or after a debounce) were intercepted. `during` now waits until the interception has handled a matching request and rejects if none arrives within the `expect` timeout.
