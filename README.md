<p align="center">
  <img src="./assets/ceres_hero.png" alt="The Ceres Protocol — $ATRC Economic & Escrow Specification" width="100%">
</p>

# The Ceres Protocol (`$ATRC`) — Reference Economic & Clearing Specification

Reference TypeScript specification and verification suite for **ASTRORACE**'s finalized fixed-supply token economy (`$ATRC`, Post-Seed Round, December 2026), `M11` peer-to-peer module marketplace clearing split, and Pseudo-Random Distribution (`PRD`) container pity guarantees.

- **Official Website / Play (Desktop & Mobile):** [https://astrorace.app](https://astrorace.app) · [https://play.astrorace.app](https://play.astrorace.app)
- **Token Network:** `BNB Chain (BEP-20)` (Pre-TGE)
- **Seed Round ($3M Closed, Dec 2026):** [Announcement](https://x.com/cexaidfunding/status/2130231519138472053) · [RootData](https://www.rootdata.com/projects/detail/ASTRORACE?k=MjY0MDU%3D)
- **Verified Season 1 Pioneer NFTs (219,513 Claims):** [BscScan](https://bscscan.com/token/0xaEeCFa967136f85e850F2b28c1aBC709F46AFa35) · [Element](https://element.market/collections/astrorace-season-1-pioneer)
- **Full Whitepaper & Docs:** [https://astrorace.gitbook.io/astrorace-docs/](https://astrorace.gitbook.io/astrorace-docs/) · [https://astrorace.app/docs/](https://astrorace.app/docs/)

---

## Key Invariants Verified in This Repository

1. **Finalized Supply & TGE Breakdown (`src/allocation.ts`):**
   - `ATRC_MAX_SUPPLY = 200,000,000` (`Minting Disabled` permanently; `0%` gameplay emission).
   - `ATRC_INITIAL_CIRCULATING_SUPPLY = 20,600,000` (`10.30%` at TGE: `10.0M` Community Airdrop + `5.0M` Liquidity & MM + `4.0M` Community & Ecosystem + `1.6M` Seed & Strategic Investors).
   - `Seed & Strategic Investors` (`8%` = `16M ATRC`): `10%` (`1.6M`) at TGE, `3-month` cliff, `18-month` linear vesting.
   - `0%` TGE unlock for Core Team (`15%`, `12-month` cliff + `36-month` linear), Treasury (`20%`, `6-month` cliff + `36-month` linear), Advisors (`4%`, `6-month` cliff), and Bug Bounty (`3%`).
2. **Atomic `M11` P2P Marketplace Clearing (`src/clearing.ts`):**
   - **95.0%** (`9500 bps`) instant settlement to Seller.
   - **2.5%** (`250 bps`) permanently burned on every transaction.
   - **2.5%** (`250 bps`) routed to the Seasonal Syndicate Championship Vault.
   - Exponential anti-wash-trading capital decay: $C_N = C_0 \times 0.95^N$ (`> 51.2%` principal lost after 14 wash round-trips).
3. **Transparent `PRD` Container Pity (`src/pity.ts`):**
   - Base Legendary rate `2.5%`, linear Soft Pity escalation starting at container `41` (`+4.875%` per step), and deterministic `100%` Hard Pity guarantee at container `60`.

<p align="center">
  <img src="./assets/tokenomics_banner.jpg" alt="$ATRC Supply Allocation & Clearing Architecture" width="100%">
</p>

## Running the Invariant Verification Suite

Requires Node.js `>= 22.6`:

```bash
npm test
```
