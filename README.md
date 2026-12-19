<p align="center">
  <img src="assets/hero-banner.png" alt="ATM — The Holder Machine" width="100%">
</p>

<p align="center">
  <img src="assets/logo.png" alt="ATM logo" width="160">
</p>

<h1 align="center">ATM — The Holder Machine</h1>

<p align="center"><strong>The ATM on Robinhood Chain. Every fee goes in. Every 72 hours it pays its holders.<br>
Untouched by everyone. Paid to holders only — directly.</strong></p>

---

## What it is

ATM is a fee machine, not a promise. Every trade pays a 4% fee. Part of it goes to the launch platform. The rest goes into the machine in ETH — and the machine pays it back out to holders, in full, every 72 hours.

No team wallet skims the pot. No one can reach inside. What goes in is what holders take out.

## The split

| Fee | Where it goes |
| --- | --- |
| 4% on every trade | Collected at the trade |
| 1% | Pons (launch platform) |
| 3% | Into the machine, in ETH, untouched |
| 0% | The team |

## The epoch

- One epoch = **72 hours**.
- When the epoch closes, a **snapshot** of holders is taken.
- The pot is split **pro-rata** across the snapshot and paid out.
- **Unclaimed shares roll into the next epoch.** Nothing is kept, nothing expires into a team wallet.

<p align="center">
  <img src="assets/scene-day.jpg" alt="The machine on its terrace, golden hour" width="100%">
</p>

## Watch it pay

The machine below is the real preview page, paying out end to end — sample data, simulated wallet:

<p align="center">
  <img src="assets/atm-paying.gif" alt="The ATM dispensing a payout and printing the receipt" width="720">
</p>

One gold **WITHDRAW** button. It carries the countdown to the next payout, and it is the only way money leaves the machine.

<p align="center">
  <img src="assets/scene-night.jpg" alt="The machine at night" width="100%">
</p>

## Audit it yourself

ATM ships with a read-only **audit API** and an **MCP server**, so any holder — or any agent — can recompute the machine's math instead of trusting the page: live pot, fee flow, epoch history, per-wallet entitlement, and a full audit bundle. Details in the project repo.

## Status

> **Concept preview — not yet live.** The machine and the full payout flow are built and run end to end with a simulated wallet and sample data. There is no token and no contract address yet. Anything claiming otherwise is not ATM.

Building in public:

- X: [@the_atm_pays](https://x.com/the_atm_pays)
- Chain: Robinhood Chain (4663)
