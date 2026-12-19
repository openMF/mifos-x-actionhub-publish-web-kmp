# AGENTS.md — mifos-x-actionhub-publish-web-kmp (Codex / Cursor / other AI)

> For non-Claude AI agents. Claude reads `CLAUDE.md`; both carry the same contract and both
> point at the constellation SoT: **[openMF/mifos-x-actionhub/DEVELOPMENT.md](https://github.com/openMF/mifos-x-actionhub/blob/main/DEVELOPMENT.md)**.

## Read first

Read the SoT before editing: https://github.com/openMF/mifos-x-actionhub/blob/main/DEVELOPMENT.md
It has the **"Where does my change go?" router (§2)** and the **ordered bottom-up change
procedure (§5)**.

## You are in a Tier-3 publish ladder

This repo is **Web (Kotlin/JS + Wasm) hosts** — it owns browser build + per-host deploy (gh-pages / cloudflare-pages / netlify / vercel).

## The three non-negotiables

1. **Read the SoT first.**
2. **Make the change in the right repo (router §2) and in order (bottom-up §5).** A change to
   Web (Kotlin/JS + Wasm) hosts build/sign/upload/deploy is HERE; cross-platform fan-out / inputs → the orchestrator;
   another platform → that `publish-*-kmp`; app dispatch → the consumer. Never hand-patch across
   tiers. Changing this repo = edit → keep `pr-check.yaml` green → merge → tag `vX.Y.Z` → bump the
   orchestrator pin.
3. **Never touch governance files** (`LICENSE`/`CONTRIBUTING.md`/`CODE_OF_CONDUCT.md`/`SECURITY.md`/
   `.github/workflows/cla-check.yml`).
