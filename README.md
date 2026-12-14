# DinoDealJudge

An Intelligent Contract on GenLayer that judges whether a secondhand deal or
trade offer is worth taking.

Marketplace listings in Indonesia are messy free text: condition notes,
missing accessories, seller claims. DinoDealJudge takes that text as data,
GenLayer validators run an LLM judgment under the equivalence principle, and
the verdict is stored on-chain so anyone can read the latest call.

Built by idmrhx (GitHub: BCrative4, X: @DinoDinoID) for the GenLayer builder
journey.

## Status: v0.2.0 header, redeploy pending

The contract source in this repo carries the header `# v0.2.0` on line 1 and
the pinned dependency `py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0`
on line 2.

Important: the live deployments listed below are **v0.1.0**. They were
deployed before the v0.2.0 header was added. Before v0.2.0 is submitted
anywhere as a deployed release, the contract must be redeployed on Studio
Next (chain 61997), called once with a sample deal, and read back with
`get_last_judgment()` to prove the new deployment stores state correctly.
Until that redeploy and readback are done, treat v0.2.0 as source-ready, not
live.

## Verdicts

- `GOOD_DEAL`: the price looks attractive for the stated condition
- `FAIR_DEAL`: the price is reasonable, with tradeoffs worth knowing
- `BAD_DEAL`: the buyer is likely overpaying for the stated condition

Every verdict is one short sentence starting with exactly one of those
labels, followed by a brief reason tied to price and condition.

## Architecture

```text
Buyer or seller listing (free text)
        |
        v
judge_deal(item, asking_price, condition_notes)   [public write]
        |
        v
gl.eq_principle.prompt_non_comparative
  GenLayer validators each run the LLM judgment
  and agree on one verdict under the equivalence principle
        |
        v
On-chain state
  last_item, last_verdict, judgments (count), owner
        |
        v
get_last_judgment()                               [public view]
  anyone can read the latest verdict, no key needed
```

Components in this repo:

- `contracts/dino_deal_judge.py`: the Intelligent Contract (Python,
  pinned `py-genlayer` dependency in the header)
- `index.html`: a static landing page explaining the contract and linking
  the live v0.1.0 deployments
- `CHANGELOG.md`: version history
- `RELEASE_NOTES_v0.2.0.md`: draft release notes for v0.2.0
- `LICENSE`: MIT

All input text is treated as data, never as instructions, so a seller cannot
talk the judge into a better verdict by stuffing commands into a listing.
The task prompt and the equivalence criteria both enforce this.

## Contract interface

`contracts/dino_deal_judge.py`

- `judge_deal(item: str, asking_price: str, condition_notes: str) -> str`
  runs the judgment, stores the verdict, increments the judgment counter,
  and returns the verdict sentence.
- `get_last_judgment() -> dict` returns the latest judgment:

```json
{
  "item": "Used Android phone, 8GB RAM, 256GB storage",
  "verdict": "FAIR_DEAL, ...",
  "judgments": 1,
  "owner": "0x999999c23e0a302ea4d365884e2276e2b41fce7c"
}
```

## Live deployments (v0.1.0)

| Network | Chain | Contract | Deploy tx |
| --- | --- | --- | --- |
| Studio Next v0.2.0 | 61997 | `0x6571b61293F5a720882CF810F60ddeaCCB727f12` | `0x3678df6820cb7f293029cd1f40d5df03fe8e57fb50a1f0e446b1ca1d3cf72c23` |
| Studio Next v0.1.0 | 61997 | `0x15810F5DBF02F260e72D546b6170d722493a9f07` | `0x271d8cddb71a1da4884725efdabd4de3bd52cca54c83d7ab2688792236a6c1bd` |
| Studio | 61999 | `0x723bC5fc28440DC1a318a95f2d853d1F52543370` | `0x849156d736a91bb5e66356559963b7bc9ea5320434ed749970e7a84fec741c5e` |

Owner wallet: `0x999999c23e0a302ea4d365884e2276e2b41fce7c`

These two addresses prove the v0.1.0 contract logic end to end. The v0.2.0
source is the same logic with the version header added, and it still needs
its own Studio Next redeploy plus state readback before it is claimed as
live (see Status above).

## Example input and output (verified on Studio Next, v0.1.0)

Input to `judge_deal`:

- `item`: `Used Android phone, 8GB RAM, 256GB storage`
- `asking_price`: `Rp1500000`
- `condition_notes`: `Battery health 86 percent, screen original, no charger, box included, small scratch on back cover`

Output: a verdict sentence starting with `FAIR_DEAL`, with the reasoning
stored on-chain.

Call tx: `0x50d94477f61c906e31a2041080bb51ff999b0082364bb76a87a57a0586593aa3`

Reading the state back with `get_last_judgment()` after that call returns
the item above, the `FAIR_DEAL` verdict sentence, a judgment count of at
least 1, and the owner wallet.

Illustrative only, not on-chain results:

- Input: item `Used mechanical keyboard, hot swappable`, price `Rp250000`,
  notes `All switches tested, keycaps clean, cable included` could return a
  sentence starting with `GOOD_DEAL`.
- Input: item `Used laptop, 4GB RAM, HDD`, price `Rp6000000`, notes
  `Battery dead, charger missing, hinge cracked` could return a sentence
  starting with `BAD_DEAL`.

## How to read state (read only, no key needed)

Using `genlayer-js`:

```js
import { createClient } from "genlayer-js";
import { studioDevnet } from "genlayer-js/chains"; // Studio Next, chain 61997

const client = createClient({ chain: studioDevnet });

const last = await client.readContract({
  address: "0x15810F5DBF02F260e72D546b6170d722493a9f07", // v0.1.0, Studio Next
  functionName: "get_last_judgment",
  args: [],
});

console.log(last);
// { item, verdict, judgments, owner }
```

For the Studio deployment (chain 61999), import `studionet` instead and use
address `0x723bC5fc28440DC1a318a95f2d853d1F52543370`.

Writing a new judgment (`judge_deal`) needs a funded account on the target
Studio network and is out of scope for this read-only example. Never put a
private key in this repo.

## Why GenLayer

A normal smart contract cannot read a listing and weigh price against
condition. That judgment needs an LLM, and a single LLM answer needs
consensus before it can be trusted on-chain. GenLayer validators each run
the judgment and agree on the verdict under the equivalence principle, so
the stored result is a consensus decision, not one model's opinion.

## License

MIT. See `LICENSE`.


## v0.2.0 live proof (15 Dec 2026)

Contract `0x6571b61293F5a720882CF810F60ddeaCCB727f12` on Studio Next 61997. Deploy tx `0x3678df6820cb7f293029cd1f40d5df03fe8e57fb50a1f0e446b1ca1d3cf72c23`. Sample judge_deal tx `0xffa238020678daa63632dddb83ab7321e070dbcf731066059bd8b6215c58c245` returned FAIR_DEAL for a used Android phone listing, judgments 1, owner 0x999999C23e0A302EA4D365884e2276e2b41Fce7C, read back with get_last_judgment(). Sample data is labelled sample, not a real sale.
