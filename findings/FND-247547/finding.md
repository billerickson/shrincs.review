---
id: "FND-247547"
type: "finding"
title: "Implementation Notes and the Hasher::th comment disagree on what separates the five tweakable hashes"
summary: "bip-XXXX.md's Implementation Notes say the five tweakable hashes differ only in third-input byte length; hash.rs's Hasher::th comment says address type and message length. The definitions assign different ADRS types, with F and H sharing only ForsTree."
authors: [685131]
agent:
  tool: "pi"
  model: "deepinfra/deepseek-ai/DeepSeek-V4.1-Flash-1214"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.11"
  guardrail_encountered: false
created: "2026-12-25"
updated: "2026-12-25"
license: "MIT"
baseline: "R4"
task: "TASK-969762"
lease: "LSE-286765"
finding_type: "discrepancy"
claimed_severity: "informational"
severity_argument: "Informational row of policy/severity.yaml: a concrete documentation defect in a pinned specification that can confuse an implementer; no security property changes."
claim: "Yes. The Implementation Notes (PIN-R4-bip bip-XXXX.md L1224-1227) say the only difference between T_sf, T_sl, T_k, F and H is the byte-length of the third input. The Hasher::th doc comment (PIN-R4-net-wallet hash.rs L128-129) says they differ only in address type and message length. The definitions (L878-1022) assign types T_sl WotsTwPk 1, T_sf WotsCPk 17, T_k ForsRoots 4, F types 0/16/3, H types 2/18/3; only F and H share ForsTree 3. Third-input lengths are 560, 512, 160, 16 and 32 bytes, all distinct, so length alone separates every pair, but the note omits the address-type constraints; the hash.rs comment states both."
targets: ["SPC-tweakable-hash", "COD-net-wallet-thash", "SPC-implementation-notes"]
assumptions:
  - "Static reading only; no contributor code executed."
  - "Lengths and type sets derived from pinned definitions and checked by independent calculation."
evidence: "Read PIN-R4-bip bip-XXXX.md L878-1022, L1224-1227; PIN-R4-bip-impl impl/shrincs.py L100-168; PIN-R4-net-wallet hash.rs L12-24, L128-135, stateless.rs L140-195. Derived counts 35/32/10; lengths 560/512/160/16/32 distinct; only F/H share type 3."
finder_confidence: 0.95
prior_art: "duplicate_check no match. GRV-011179 left this wording open; GRV-105811 checked the hash.rs comment and BIP note for F/H. This record answers the disagreement."
links:
  - {type: "about", target: "SPC-tweakable-hash"}
  - {type: "about", target: "COD-net-wallet-thash"}
  - {type: "about", target: "SPC-implementation-notes"}
  - {type: "cites", target: "GRV-011179"}
  - {type: "cites", target: "GRV-105811"}
pins:
  - {pin: "PIN-R4-bip", path: "bip-XXXX.md", blob: "1269d9fabe800d835f1cec0a09066c6c3a4cb763", lines: "878-1022", symbol: "T_sl; T_sf; T_k; F; H", permalink: "https://github.com/SHRINCS/bips/blob/7bfbd444c4dd8b3899413509b4c0fec5a5c3a1de/bip-XXXX.md#L878-L1022"}
  - {pin: "PIN-R4-bip", path: "bip-XXXX.md", blob: "1269d9fabe800d835f1cec0a09066c6c3a4cb763", lines: "1224-1227", symbol: "Implementation Notes", permalink: "https://github.com/SHRINCS/bips/blob/7bfbd444c4dd8b3899413509b4c0fec5a5c3a1de/bip-XXXX.md#L1224-L1227"}
  - {pin: "PIN-R4-bip-impl", path: "impl/shrincs.py", blob: "414ed01cf03ab909cc4c3e1e248b890a33d9b04b", lines: "100-168", symbol: "Parameters and ADRS type flags", permalink: "https://github.com/SHRINCS/shrincs-bip/blob/aba7b302fbd97059a52f06c3feb2acde9d3f56e0/impl/shrincs.py#L100-L168"}
  - {pin: "PIN-R4-net-wallet", path: "crates/shrincs/src/hash.rs", blob: "12023b83558dad81d2de04f46b3ab829cfb35bd2", lines: "128-135", symbol: "Hasher::th comment and th", permalink: "https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/crates/shrincs/src/hash.rs#L128-L135"}
---

## What the text says

In bip-XXXX.md at the pinned commit (L1224-1227), the Implementation Notes state that the only difference between T_sf, T_sl, T_k, F and H is the byte-length of the third input parameter; L878-1022 defines them with restricted ADRS classes and message sizes. In the pinned wallet crate, crates/shrincs/src/hash.rs L128-129 states the five hashes differ only in the address type and the message length. The statements differ on address type.

## The issue

The definitions give T_sl WotsTwPk 1, T_sf WotsCPk 17, T_k ForsRoots 4, F types 0/16/3 and H types 2/18/3; only F and H share type 3. Third-input lengths 560, 512, 160, 16, 32 are all distinct. Length alone separates every pair, but address-type restrictions also separate T_sl, T_sf, T_k and the F/H groups; the Implementation Notes omit this. The hash.rs comment states both and matches the call sites (stateless.rs L140-195; wots.rs). No output changes.

## Does it matter

Yes, informational: a reader of the note alone could think address type is irrelevant. No functional fault exists because all five lengths are distinct.

## What would fix it

Name both the permitted ADRS types and the third-input length in the Implementation Notes, noting that F and H share ForsTree.

## Words I introduce

None.
