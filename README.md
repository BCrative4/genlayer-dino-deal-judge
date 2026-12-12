# DinoDealJudge

An Intelligent Contract on GenLayer that judges whether a secondhand deal or
trade offer is worth taking.

Marketplace listings in Indonesia are messy free text: condition notes,
missing accessories, seller claims. DinoDealJudge takes that text as data,
GenLayer validators run an LLM judgment under the equivalence principle, and
the verdict is stored on-chain so anyone can read the latest call.

## Verdicts

- `GOOD_DEAL`, the price looks attractive for the stated condition
- `FAIR_DEAL`, the price is reasonable, with tradeoffs worth knowing
- `BAD_DEAL`, the buyer is likely overpaying for the stated condition

## Contract

`contracts/dino_deal_judge.py`

- `judge_deal(item, asking_price, condition_notes)` runs the judgment and
  stores the verdict
- `get_last_judgment()` returns the latest item, verdict, judgment count,
  and owner

All input text is treated as data, never as instructions, so a seller cannot
talk the judge into a better verdict by stuffing commands into a listing.

## Deployments

| Network | Chain | Contract | Deploy tx |
| --- | --- | --- | --- |
| Studio Next | 61997 | `0x15810F5DBF02F260e72D546b6170d722493a9f07` | `0x271d8cddb71a1da4884725efdabd4de3bd52cca54c83d7ab2688792236a6c1bd` |
| Studio | 61999 | `0x723bC5fc28440DC1a318a95f2d853d1F52543370` | `0x849156d736a91bb5e66356559963b7bc9ea5320434ed749970e7a84fec741c5e` |

Owner wallet: `0x999999c23e0a302ea4d365884e2276e2b41fce7c`

## Example

Input:

- Item: Used Android phone, 8GB RAM, 256GB storage
- Asking price: Rp1500000
- Condition: Battery health 86 percent, screen original, no charger, box
  included, small scratch on back cover

Result on Studio Next: `FAIR_DEAL`, with the reasoning stored on-chain.
Call tx: `0x50d94477f61c906e31a2041080bb51ff999b0082364bb76a87a57a0586593aa3`

## Why GenLayer

A normal smart contract cannot read a listing and weigh price against
condition. That judgment needs an LLM, and a single LLM answer needs
consensus before it can be trusted on-chain. GenLayer validators each run
the judgment and agree on the verdict under the equivalence principle, so
the stored result is a consensus decision, not one model's opinion.
