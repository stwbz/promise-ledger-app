# PromiseLedger — Web App

A single-file web app for the **PromiseLedger** Intelligent Contract on GenLayer Studio (chain 61999): an on-chain registry that holds crypto projects to their public promises.

**Contract:** `0x6C99E433c614eDD12218a6F670e71e5B11e52B1D`
**Explorer:** https://explorer-studio.genlayer.com/address/0x6C99E433c614eDD12218a6F670e71e5B11e52B1D
**Contract source:** https://github.com/stwbz/promise-ledger

## What the app does

- **Live cases** — the two real cases already resolved on-chain (GenLayer x Ammora: UNCLEAR / EVIDENCE_INSUFFICIENT; Example Domain: KEPT / DELIVERED_AS_STATED), each marked as an on-chain verified record with its resolve transaction.
- **Project reputation** — kept / broken / unclear counters per project, mirroring `get_project_stats(project)`. Only FINAL verdicts move the counters.
- **Lifecycle explainer** — OPEN → EVIDENCE → RESOLVED → APPEAL → FINAL, including how validator consensus works over a canonical verdict string and why fetched pages are treated as untrusted evidence.
- **Contract interface** — every read/write method with signatures, the contract address, and explorer/source links.
- **Call builder** — validated forms for `open_case`, `add_evidence`, and `resolve` that produce a ready-to-use JSON payload (`{contract, chain_id, method, args}`). Validation mirrors the contract's own limits (project 1–64 chars, promise 20–600, URL ≤300 http(s), note ≤280). The page prepares calls; it does not sign or send transactions — execute the payload in GenLayer Studio or any GenLayer client on chain 61999 with your own wallet.

## Run it

Open `index.html` in any browser. No build step, no CDN, no dependencies — CSS and JS are inline and fonts are system fonts, so it works offline and on mobile.

## How the contract judges

`resolve(case_id)` fetches the promise source plus up to 3 evidence pages live (`gl.nondet.web.render`), and validators' LLMs judge **KEPT / BROKEN / UNCLEAR** with a reason code (`DELIVERED_AS_STATED`, `DEADLINE_MISSED`, `EVIDENCE_INSUFFICIENT`, …) under strict-equality consensus over the canonical `VERDICT|REASON_CODE` string. Free-text reasoning is excluded from consensus. One appeal with fresh evidence is allowed; only FINAL verdicts update reputation counters. No funds are ever held.

## Live test results (on-chain)

- Case 1 "GenLayer x Ammora" → UNCLEAR / EVIDENCE_INSUFFICIENT (JS-rendered quest page; the contract refuses to guess), closed to FINAL.
- Case 2 "Example Domain" → KEPT / DELIVERED_AS_STATED, proving live fetch + LLM consensus end to end.
