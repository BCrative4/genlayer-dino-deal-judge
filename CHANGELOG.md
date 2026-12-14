# Changelog

All notable changes to DinoDealJudge are documented here.

## v0.2.0 (unreleased, redeploy pending)

Prepared 2026-12-14. Source and packaging only, not yet deployed.

- Contract header is now exactly two lines: `# v0.2.0` on line 1 and the
  pinned dependency
  `# { "Depends": "py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0" }`
  on line 2.
- Contract logic unchanged from v0.1.0: `judge_deal` plus
  `get_last_judgment`, same verdict labels, same prompt-injection guard
  (listing text is data, never instructions).
- README rewritten with architecture, verdict format, example input and
  output, live v0.1.0 deployment proof, and a read-only state example.
- Added `LICENSE` (MIT), this `CHANGELOG.md`, and
  `RELEASE_NOTES_v0.2.0.md`.
- Pending before this version can be called live: redeploy on Studio Next
  (chain 61997), run one sample `judge_deal` call, read back state with
  `get_last_judgment()`, then record the new contract address and tx hashes
  here and in the README.

## v0.1.0

First deployed version, before the version header was added.

- Studio Next (chain 61997):
  contract `0x15810F5DBF02F260e72D546b6170d722493a9f07`,
  deploy tx `0x271d8cddb71a1da4884725efdabd4de3bd52cca54c83d7ab2688792236a6c1bd`.
- Studio (chain 61999):
  contract `0x723bC5fc28440DC1a318a95f2d853d1F52543370`,
  deploy tx `0x849156d736a91bb5e66356559963b7bc9ea5320434ed749970e7a84fec741c5e`.
- First verified judgment on Studio Next: used 8GB/256GB Android phone at
  Rp1500000 with 86 percent battery health returned `FAIR_DEAL`,
  call tx `0x50d94477f61c906e31a2041080bb51ff999b0082364bb76a87a57a0586593aa3`.
- Owner wallet `0x999999c23e0a302ea4d365884e2276e2b41fce7c`.
- Repo published at github.com/BCrative4/genlayer-dino-deal-judge with
  README, `contracts/`, and `index.html`.
