# DinoDealJudge v0.2.0

Status: DRAFT. Do not publish this release until the Studio Next redeploy
and state readback below are done and the fields are filled with real
hashes.

## What is new

- Contract source now carries a two-line header: `# v0.2.0` plus the pinned
  `py-genlayer` dependency
  (`kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0`).
- README documents the architecture, verdict format, example input and
  output, deployment proof, and how to read state with `genlayer-js`.
- Added MIT `LICENSE` and `CHANGELOG.md`.
- Contract logic is unchanged from v0.1.0: validators judge a secondhand
  listing under the equivalence principle and store one consensus verdict
  (`GOOD_DEAL`, `FAIR_DEAL`, or `BAD_DEAL`) on-chain. Listing text is
  treated as data, never as instructions.

## Deployment proof

Previous live version (v0.1.0):

- Studio Next (61997): `0x15810F5DBF02F260e72D546b6170d722493a9f07`,
  deploy tx `0x271d8cddb71a1da4884725efdabd4de3bd52cca54c83d7ab2688792236a6c1bd`,
  sample judgment tx `0x50d94477f61c906e31a2041080bb51ff999b0082364bb76a87a57a0586593aa3`
  returned `FAIR_DEAL`.
- Studio (61999): `0x723bC5fc28440DC1a318a95f2d853d1F52543370`,
  deploy tx `0x849156d736a91bb5e66356559963b7bc9ea5320434ed749970e7a84fec741c5e`.

This version (v0.2.0), to fill after redeploy:

- Studio Next (61997) contract: `0x6571b61293F5a720882CF810F60ddeaCCB727f12`
- Deploy tx: `0x3678df6820cb7f293029cd1f40d5df03fe8e57fb50a1f0e446b1ca1d3cf72c23`
- Sample `judge_deal` tx: `0xffa238020678daa63632dddb83ab7321e070dbcf731066059bd8b6215c58c245`
- `get_last_judgment()` readback: item "Used Android phone, 8GB RAM, 256GB storage", verdict FAIR_DEAL with reason, judgments 1, owner 0x999999C23e0A302EA4D365884e2276e2b41Fce7C

Owner wallet: `0x999999c23e0a302ea4d365884e2276e2b41fce7c`

## Verify it yourself

Read the latest judgment without any key:

```js
import { createClient } from "genlayer-js";
import { studioDevnet } from "genlayer-js/chains"; // Studio Next, 61997

const client = createClient({ chain: studioDevnet });
const last = await client.readContract({
  address: "0x6571b61293F5a720882CF810F60ddeaCCB727f12",
  functionName: "get_last_judgment",
  args: [],
});
console.log(last);
```

Built by idmrhx (GitHub: BCrative4, X: @DinoDinoID). MIT licensed.
