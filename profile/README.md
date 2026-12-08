<img src="https://zcashswap.app/assets/logo/mark-192.png" alt="zcash swap" width="64" height="64">

# zcash swap

[zcashswap.app](https://zcashswap.app) swaps crypto with no KYC and no account. Pick two coins, enter the amount and your own receiving address, and you get a one-time deposit address. Once your coins arrive there, the other coin is paid to your wallet, usually within minutes.

More than 600 coins and tokens on 69 networks can be swapped in any pair: BTC to ETH, USDT on Tron to SOL, ETH to XMR, USDC on Base to USDT on Ethereum. Sending a token on one chain and receiving it on another is a swap like any other, so the site doubles as a bridge. It began with Zcash, and every coin in the catalog can be swapped to and from ZEC.

![How we work: you choose the coins, give your address and send one deposit; zcash swap lists routes and minimums, quotes, checks addresses, creates the swap and answers support; an exchange partner issues the deposit address, converts and sends the payout. Your coins never sit with zcash swap.](how-we-work.png)

## For AI agents

[**Crypto Swap No KYC: MCP Server and Agent Skill**](https://github.com/zcashswap/crypto-swap-no-kyc-mcp) lets an agent run a swap from start to end. It finds the coin and its network, reads the minimum, quotes the amount, checks the address, creates the swap and follows it until the payout lands.

![How it works for agents: connect the MCP server, ask, create the swap, then send from your own wallet and follow it until the payout lands.](how-it-works.png)

The MCP server needs no key and nothing installed. Add this address to ChatGPT, Claude, Cursor, VS Code, Windsurf, Codex, Gemini CLI or any client that takes a remote server:

```
https://zcashswap.app/mcp
```

Agents without MCP can use the [agent skill](https://zcashswap.app/skill.md), which runs the same swap over the plain HTTP API:

```
npx skills add zcashswap/crypto-swap-no-kyc-mcp
```

The server holds no keys and moves no funds. Creating a swap only opens a deposit address; the coins leave the person's own wallet, or their agent's wallet after they say yes.

## Guides for ZEC pairs

Each guide has the swap form, the current rates and answers to common questions.

| Coin | To Zcash | From Zcash |
|---|---|---|
| Bitcoin | [BTC to ZEC](https://zcashswap.app/btc) | [ZEC to BTC](https://zcashswap.app/zec-to-btc) |
| Ethereum | [ETH to ZEC](https://zcashswap.app/eth) | [ZEC to ETH](https://zcashswap.app/zec-to-eth) |
| Solana | [SOL to ZEC](https://zcashswap.app/sol) | [ZEC to SOL](https://zcashswap.app/zec-to-sol) |
| Tether | [USDT to ZEC](https://zcashswap.app/usdt) | [ZEC to USDT](https://zcashswap.app/zec-to-usdt) |
| USD Coin | [USDC to ZEC](https://zcashswap.app/usdc) | [ZEC to USDC](https://zcashswap.app/zec-to-usdc) |
| BNB | [BNB to ZEC](https://zcashswap.app/bnb) | [ZEC to BNB](https://zcashswap.app/zec-to-bnb) |
| Monero | [XMR to ZEC](https://zcashswap.app/xmr) | [ZEC to XMR](https://zcashswap.app/zec-to-xmr) |
| XRP | [XRP to ZEC](https://zcashswap.app/xrp) | [ZEC to XRP](https://zcashswap.app/zec-to-xrp) |
| Litecoin | [LTC to ZEC](https://zcashswap.app/ltc) | [ZEC to LTC](https://zcashswap.app/zec-to-ltc) |
| Dogecoin | [DOGE to ZEC](https://zcashswap.app/doge) | [ZEC to DOGE](https://zcashswap.app/zec-to-doge) |
| TRON | [TRX to ZEC](https://zcashswap.app/trx) | [ZEC to TRX](https://zcashswap.app/zec-to-trx) |
| Cardano | [ADA to ZEC](https://zcashswap.app/ada) | [ZEC to ADA](https://zcashswap.app/zec-to-ada) |

Any other pair starts from the form on the [main page](https://zcashswap.app).

## Contact

Questions about a swap go to [support@zcashswap.app](mailto:support@zcashswap.app). A summary of the site for AI assistants is at [zcashswap.app/llms.txt](https://zcashswap.app/llms.txt).
