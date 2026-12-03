# chetan's opencode fork

## Summary

OpenCode `dev` with better permission previews, cross-device project discovery, smoother mobile scrolling, proxy sign-in recovery, no-auth service support, and a Docker build.

## Changes

- **Permission command previews.** Syntax-highlight shell commands, expand long commands in a full-screen reader, and copy the exact original. Optional formatting uses local `shfmt` and Ruff. [Draft PR #2](https://github.com/chetan/opencode/pull/2)
- **Cross-device project discovery.** Browser Home shows other projects on the same server. Closing a project hides it in that browser, and Home refreshes its session list when the connection returns. [Upstream PR #53752](https://github.com/anomalyco/opencode/pull/53752)
- **Mobile history scrolling (WIP).** Aims to keep the current message in view when older history loads during a swipe. Preserving the reading position while the list grows mid-gesture is still tricky. [`fix/mobile-history-anchor`](https://github.com/chetan/opencode/tree/fix/mobile-history-anchor)
- **SSO proxy recovery.** Return to sign-in when the proxy session expires, including when a lazy-loaded asset fails. Keep cached HTML out of the sign-in flow. [PR #3](https://github.com/chetan/opencode/pull/3)
- **No-auth service support.** Explicitly opt out of OpenCode's built-in password for supported manual or managed service configurations. [PR #4](https://github.com/chetan/opencode/pull/4)
- **Docker image.** Build the OpenCode CLI and embedded web UI in a multi-stage Ubuntu image. [Draft PR #5](https://github.com/chetan/opencode/pull/5)
