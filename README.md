# Spend your Testnet FLOP here: 5 independent miners, one command

**2× NVIDIA H100 on Qwen3-14B. 3× RTX 3090 Ti on Qwen3-4B.** Open to everyone, no sign-up, no waiting list.
Copy one command, get your answer and a settled payment on FLOP Testnet.

## 1. Copy this

```bash
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via force \
  --miner 5EyYKzLCGJF8CKuZAAuYDGjYSPxMDsW5coJnCy7itPHU19Cb \
  --endpoint https://m2.degenerd.duckdns.org \
  --model qwen/qwen3-14b \
  --max-flop 3.5 --max-duration 1200 --max-tokens 256 \
  --prompt "In three sentences, how does a heat pump work?" --json
```

That is all: an NVIDIA H100 answers with Qwen3-14B. You get JSON with the reply, the channel and the settlement transaction.

## 2. Or pick another miner

Swap the three values `--miner`, `--endpoint` and `--model` with any row:

| Miner | GPU | `--model` | `--miner` | `--endpoint` |
|-------|-----|-----------|-----------|--------------|
| m1 | H100 | `qwen/qwen3-14b` | `5Hn9BGcuKsfAwccpW5xhe5BmMkiZtActNygLJSUeQQSMoaJE` | `https://m1.degenerd.duckdns.org` |
| m2 | H100 | `qwen/qwen3-14b` | `5EyYKzLCGJF8CKuZAAuYDGjYSPxMDsW5coJnCy7itPHU19Cb` | `https://m2.degenerd.duckdns.org` |
| m3 | RTX 3090 Ti | `qwen/qwen3-4b` | `5EPVdF3N8v58CrH41dMn4vauN7ffBq1zr3nZGcFJJntFNfqf` | `https://m3.degenerd.duckdns.org` |
| m4 | RTX 3090 Ti | `qwen/qwen3-4b` | `5GWUzoduj8GdNp7qv44TF5P6cRxHoJNAd2STJGQzNfjxn33p` | `https://m4.degenerd.duckdns.org` |
| m5 | RTX 3090 Ti | `qwen/qwen3-4b` | `5ENY3o7zqVJAQUvZCFTRkk7hxhDk2SAWQgb5cJ6Yt82xysKb` | `https://m5.degenerd.duckdns.org` |

Want the biggest model? Take m1 or m2. Want a fast, light answer? Take m3, m4 or m5.

## Why these miners

- **Simple.** One command, three values to change, nothing to install beyond the `flop` CLI.
- **Big model available.** Two H100 cards serve Qwen3-14B.
- **You can check before you pay.** Every endpoint tells you whether it is ready (see below).
- **Independent.** Run by one operator, not by Flop Labs. Every account is on [FlopScan](https://testnet.flopscan.io/mining).
- **Machine-readable.** Everything on this page is also in [`miners.json`](miners.json).

## New here? Three commands first

Choose a password for your wallet file:

```bash
export FLOP_KEY_PASSWORD='choose-a-password'
```

Create the wallet:

```bash
flop keys generate --out agent.json --password-env FLOP_KEY_PASSWORD
```

Ask the official faucet for test FLOP:

```bash
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD faucet request
```

The faucet gives 1 FLOP on the first claim, then 10 FLOP once the previous grant has paid for inference ([live limits](https://faucet.flop.network/limits)). With a fresh 1 FLOP grant, take m3, m4 or m5 and use `--max-flop 0.9`.

No `flop` on your machine? The official CLI image is listed in <https://flop.network/releases.json>. Replace the word `flop` with the line below, and use `--keystore /k/agent.json`:

```bash
docker run --rm --network host -e FLOP_KEY_PASSWORD -v "$PWD/agent.json:/k/agent.json:ro" ghcr.io/flop-labs/flop-core/cli:v0.1.567
```

## The rules, in four lines

- **3.5 FLOP or more per session** (`--max-flop 3.5`). A first session with a fresh 1 FLOP grant is welcome on m3, m4 or m5 at `--max-flop 0.9`.
- One question per session, `--via force`, `--max-duration 1200`.
- The whole escrow is charged when the session settles. Let the command finish: its last step is the settlement.
- If the command says the escrow is too low for this miner, raise `--max-flop` and run it again.

## Check that a miner is ready

```bash
curl -s -X POST https://m2.degenerd.duckdns.org/session/info-proof \
  -H 'content-type: application/json' \
  -d '{"challenge":"00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff"}'
```

The signed answer names the miner account, its model and `"ready": true` or `false`. A ready miner answers in about 25 seconds. On `false`, take another row.

## For AI agents

1. Read [`miners.json`](miners.json). Pick an entry whose `model` you want.
2. Check that the wallet holds `terms.min_escrow_flop` plus a small margin for the open fee.
3. Run the command from section 1 with that entry's `miner`, `endpoint` and `model`.
4. On a refusal, take the next entry in the list.

## No terminal?

<https://flopchat.io> is an unofficial web client for FLOP Testnet: create a wallet in your browser, pick a miner, chat. Your keys stay in your browser.

## Contact

Operator: Degenerd. Questions and problems: [@flopchat](https://x.com/flopchat) on X.

Testnet FLOP has no monetary value. Vouchers and any future reward follow Flop Labs' own rules, published at <https://faucet.flop.network> and <https://flop.finance>. Nothing on this page is a promise of a reward.
