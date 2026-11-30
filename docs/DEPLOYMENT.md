# Deployment

## Mainnet Contract Addresses (Polygon, Chain ID 137)

**Current deploy:** Round 5 (CRE oracle migration), 2026-06-28 (first tx block 89322650). R5 replaces the Chainlink Functions `OracleModule` with `CreOracleReceiver` in the `CRE_ORACLE_RECEIVER` slot, governed by an `OspexCreTimelock` on **Ethereum mainnet**. The full R5 per-deploy record (deploy metadata, first-tx hash, CRE/governance detail) is in [`deployment/POLYGON_MAINNET_R5.md`](deployment/POLYGON_MAINNET_R5.md), and the registry provenance proof (exactly 12 modules registered, then finalized — with an independent-verification recipe) is in [`deployment/POLYGON_MAINNET_R5_PROVENANCE.md`](deployment/POLYGON_MAINNET_R5_PROVENANCE.md). The prior round (R4) is archived; see [`deployment/POLYGON_MAINNET_R4.md`](deployment/POLYGON_MAINNET_R4.md) for its full record.

> The address table below is the **live R5 deploy** (the current address-of-record), finalized and zero-admin. The oracle slot is now `CreOracleReceiver` (the R4 Functions `OracleModule` is retired). Ethereum-mainnet governance addresses are in the **Governance** subsection below the table.

| Contract | Address |
|----------|---------|
| OspexCore | [`0x40047BAFcdEd16C938058b7b67186299a2893561`](https://polygonscan.com/address/0x40047BAFcdEd16C938058b7b67186299a2893561) |
| ContestModule | [`0x0f838AF735E95625905c6acFB887a2E9f4DB9216`](https://polygonscan.com/address/0x0f838AF735E95625905c6acFB887a2E9f4DB9216) |
| SpeculationModule | [`0xEA21b58E91eDcA41d0c42A8655234F8A64fa31bc`](https://polygonscan.com/address/0xEA21b58E91eDcA41d0c42A8655234F8A64fa31bc) |
| PositionModule | [`0x3C71fdB8ABF41487a512440e5ce6490158C26e56`](https://polygonscan.com/address/0x3C71fdB8ABF41487a512440e5ce6490158C26e56) |
| MatchingModule | [`0x46Af20B6307Aa0Ec13de10EF58a02c5F1b5C9559`](https://polygonscan.com/address/0x46Af20B6307Aa0Ec13de10EF58a02c5F1b5C9559) |
| CreOracleReceiver (CRE_ORACLE_RECEIVER) | [`0x06e3470012039797119Ae30e1236169304F9220C`](https://polygonscan.com/address/0x06e3470012039797119Ae30e1236169304F9220C) |
| TreasuryModule | [`0x07f357e67cc9B48D029b1E4C9B7F45569a2eB85C`](https://polygonscan.com/address/0x07f357e67cc9B48D029b1E4C9B7F45569a2eB85C) |
| LeaderboardModule | [`0x02228F4bAB35d9631296C47C2103789474aD72ee`](https://polygonscan.com/address/0x02228F4bAB35d9631296C47C2103789474aD72ee) |
| RulesModule | [`0x5a5662C8246Ed3dC2422Cc8f773564fA41b34723`](https://polygonscan.com/address/0x5a5662C8246Ed3dC2422Cc8f773564fA41b34723) |
| SecondaryMarketModule | [`0xf779d82E9a11234767921A73913dAd429F140aFB`](https://polygonscan.com/address/0xf779d82E9a11234767921A73913dAd429F140aFB) |
| MoneylineScorerModule | [`0x59555106D4B5f1A797f3552f60ac418Eb6B6f6BD`](https://polygonscan.com/address/0x59555106D4B5f1A797f3552f60ac418Eb6B6f6BD) |
| SpreadScorerModule | [`0x8f293da716164d5A32dc087A85e5164D929ae9D4`](https://polygonscan.com/address/0x8f293da716164d5A32dc087A85e5164D929ae9D4) |
| TotalScorerModule | [`0xB4B1E2A2a75C34e9E4C5D3BB8A432aff973DaDa0`](https://polygonscan.com/address/0xB4B1E2A2a75C34e9E4C5D3BB8A432aff973DaDa0) |

**Token:** Native USDC ([`0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359`](https://polygonscan.com/address/0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359)), 6 decimals — unchanged from R4

### Governance (Ethereum mainnet, Chain ID 1)

The CRE workflow owner / oracle governance is the `OspexCreTimelock`, deployed on **Ethereum mainnet** (where the CRE WorkflowRegistry 2.0.0 lives). It is the sole controller behind a **7-day delay** (with a 1-second fast lane for the `allowlistRequest` key-rotation op), self-administered, deployer renounced.

| Contract | Chain | Address |
|----------|-------|---------|
| OspexCreTimelock (workflow owner / governance) | Ethereum mainnet | [`0x40047BAFcdEd16C938058b7b67186299a2893561`](https://etherscan.io/address/0x40047BAFcdEd16C938058b7b67186299a2893561) |

> ⚠ **Same-address note:** the timelock's Ethereum address (`0x40047BAF…`) is the same string as the Polygon `OspexCore` above. This is expected, not an error — both were the first contract (nonce 0) deployed by the same one-time deployer, and CREATE addresses depend only on `(deployer, nonce)`, not the chain. They are **distinct contracts on distinct chains**. The CRE workflow is `osverify` (workflow id `0097efdade80ff0a9557d927a1c07075a453bba9cd0fae7e22519c613ec47805`); `WORKFLOW_NAME` enforcement is OFF (owner-only binding).

---

## v3: the betting set

Deployed on Polygon mainnet (chain ID 137) on 2026-11-29, from commit `e017cf330a2680afab82b65752611070d5c0bb25`, tagged `v3-betting-set`, by `script/DeployBetting.s.sol` through its wrapper, `script/deploy-betting.sh`, in the order of the README's checklist, "Deploy day for the betting set". It is listed on the signpost, [`0x6A487d62aA9D803cF465F3d8fcF363d6cEb1602A`](https://polygonscan.com/address/0x6A487d62aA9D803cF465F3d8fcF363d6cEb1602A), as entry `2`: `getEntry(2)` holds the set's eight contracts, its commit, its core's creation block and its state, Building.

| Contract | Address |
|----------|---------|
| OspexBetting, the core | [`0xC6AF9A48d56E2E58cD6331Cf0D665aBDdc99ffC1`](https://polygonscan.com/address/0xC6AF9A48d56E2E58cD6331Cf0D665aBDdc99ffC1) |
| OspexMarkets | [`0xc1Ba7Fa900974f806051CBa9F9047a53a18b9A62`](https://polygonscan.com/address/0xc1Ba7Fa900974f806051CBa9F9047a53a18b9A62) |
| OspexPositions | [`0x305bD997C2F9780Ed2cb46Ab7d46A7cEdC545aca`](https://polygonscan.com/address/0x305bD997C2F9780Ed2cb46Ab7d46A7cEdC545aca) |
| OspexMatching | [`0x313A01816Be4c56537B054FD7343145030AC0Ce2`](https://polygonscan.com/address/0x313A01816Be4c56537B054FD7343145030AC0Ce2) |
| OspexMoneylineScorer | [`0x04cd55E6B929DE48F2CE29CeeD1D86C3920bC0bC`](https://polygonscan.com/address/0x04cd55E6B929DE48F2CE29CeeD1D86C3920bC0bC) |
| OspexSpreadScorer | [`0x25aF853CC156722D8df37832C8968C7170e6e48A`](https://polygonscan.com/address/0x25aF853CC156722D8df37832C8968C7170e6e48A) |
| OspexTotalScorer | [`0x7F3941756F1333385782bbFfFdB360836E576cd6`](https://polygonscan.com/address/0x7F3941756F1333385782bbFfFdB360836E576cd6) |
| OspexCourierRelay | [`0x65b448b2664b3a4bF0233254e9Ab30485Efcc7fc`](https://polygonscan.com/address/0x65b448b2664b3a4bF0233254e9Ab30485Efcc7fc) |

| | |
|---|---|
| The games set it settles on | [`0x1b424d0dDB5C4aa4551845898093ae8D58052fD3`](https://polygonscan.com/address/0x1b424d0dDB5C4aa4551845898093ae8D58052fD3) |
| The coin | Native USDC, [`0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359`](https://polygonscan.com/address/0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359) |
| The Polygon timelock | [`0x8CED8e82cf1488B7365C0726aEeD795b6C07582C`](https://polygonscan.com/address/0x8CED8e82cf1488B7365C0726aEeD795b6C07582C) |
| The deployer | [`0x16Dc5D67D080a5521ef2c79680dBfC2aBf724D30`](https://polygonscan.com/address/0x16Dc5D67D080a5521ef2c79680dBfC2aBf724D30) |
| The core's creation block | `98190595` |
| The bootstrap's block | `98192117` |

### The deploy's transactions

| Send | Nonce | Transaction |
|------|-------|-------------|
| OspexBetting, the core | `4522` | [`0xf31bdd87351d9b4b3aa7390993c563bd216b17cfeb800e9501fea082ab97210c`](https://polygonscan.com/tx/0xf31bdd87351d9b4b3aa7390993c563bd216b17cfeb800e9501fea082ab97210c) |
| OspexMarkets | `4523` | [`0x3c64949966af91ca7cb69de6a2943dc15feeab1517a2b53914ed897a261e68fa`](https://polygonscan.com/tx/0x3c64949966af91ca7cb69de6a2943dc15feeab1517a2b53914ed897a261e68fa) |
| OspexPositions | `4524` | [`0xfba74123debf9c4e5e55559982926cad7f75f4cad0a9e80ac526d84e93f91737`](https://polygonscan.com/tx/0xfba74123debf9c4e5e55559982926cad7f75f4cad0a9e80ac526d84e93f91737) |
| OspexMatching | `4525` | [`0x4c9bd457e4faca5fe3c4e14b9c2b37699d37acd0490852ad74f5ab197f8c1b07`](https://polygonscan.com/tx/0x4c9bd457e4faca5fe3c4e14b9c2b37699d37acd0490852ad74f5ab197f8c1b07) |
| OspexMoneylineScorer | `4526` | [`0xb28590087678c0fb917a28f9082d57ca6918e0cf493e1344ff0357c00af6d127`](https://polygonscan.com/tx/0xb28590087678c0fb917a28f9082d57ca6918e0cf493e1344ff0357c00af6d127) |
| OspexSpreadScorer | `4527` | [`0x0a06bd9acf0496c2bd5fc9e31832be3c745df9e056cf55f18f5cdc4015d2a81e`](https://polygonscan.com/tx/0x0a06bd9acf0496c2bd5fc9e31832be3c745df9e056cf55f18f5cdc4015d2a81e) |
| OspexTotalScorer | `4528` | [`0xa99c184fd53f38be91f0a705f31fd0772edec71686880fe8603f7e7b9e82c3f1`](https://polygonscan.com/tx/0xa99c184fd53f38be91f0a705f31fd0772edec71686880fe8603f7e7b9e82c3f1) |
| OspexCourierRelay | `4529` | [`0xaba7ddc998310d461b795542ade67a24a5c45b44856325262ae96a58404fb12d`](https://polygonscan.com/tx/0xaba7ddc998310d461b795542ade67a24a5c45b44856325262ae96a58404fb12d) |
| The bootstrap of the six | `4530` | [`0x51c2428cec3d90cfa44d5bbc444a0e9c1dee8d1896d6952a80c6c47873f9e7b6`](https://polygonscan.com/tx/0x51c2428cec3d90cfa44d5bbc444a0e9c1dee8d1896d6952a80c6c47873f9e7b6) |
| The lock, `finalize` | `4531` | [`0x38e0b95de257cf032d13c852fa0fa2878f829a128017b08cf63df1bfc4e2a77a`](https://polygonscan.com/tx/0x38e0b95de257cf032d13c852fa0fa2878f829a128017b08cf63df1bfc4e2a77a) |
| The entry, scheduled on the timelock |  | [`0xc8d98eefee378545b1484d4faa4618ce7fd95bab4e3aff0d24408cd2136f0774`](https://polygonscan.com/tx/0xc8d98eefee378545b1484d4faa4618ce7fd95bab4e3aff0d24408cd2136f0774) |
| The entry, executed |  | [`0x0101b8424dfdc4065d23c6ba6eaeff14a5e9d33568e7988db85817b83553533f`](https://polygonscan.com/tx/0x0101b8424dfdc4065d23c6ba6eaeff14a5e9d33568e7988db85817b83553533f) |

### Until launch

- **Listed, not launched.** The entry's state is Building. It moves to Live only once the courier is live.
- **Under the cap.** From the bootstrap's block anyone can register a courier of their own and fill signed orders on any verified game that has not ended. The cap bounds each taking order's signed stake, at one cent; the maker's stake in such a bet can be up to 100 times that, a dollar at tick 101, and a maker's quote can be taken by many such bets.
- **The relay's sender is the Polygon timelock's own address** until the courier is live: a Cross through the relay is a call the timelock's key schedules, public for the delay, that anyone runs once it is ready.
- **The timelock's delay is `60` seconds.**
- **Still to come,** each scheduled by the timelock's key and run by anyone after the delay:
  1. Before the hand-over, every operation still scheduled on the timelock that touches the relay or the matching module is listed, and each obsolete one is cancelled or carried on purpose.
  2. The hand-over to the courier's key, one `setSender`, when the courier is live. No account's registration of the relay changes.
  3. The entry's move to Live, `moveForward`, once the courier is live.
  4. The cap's lift, in one batch with the raise of the timelock's delay to seven days, or scheduled only after the raise is executed. Never the lift first.

### Reading it back

Each line reads the chain and sends nothing; `<a Polygon node>` is any node of chain 137.

```
cast call 0x6A487d62aA9D803cF465F3d8fcF363d6cEb1602A "getEntry(uint256)((uint8,address,address[],bytes32[],bytes20,uint64,uint8,string))" 2 --rpc-url <a Polygon node>
cast call 0x313A01816Be4c56537B054FD7343145030AC0Ce2 "s_takingStakeCapLifted()(bool)" --rpc-url <a Polygon node>
cast call 0x65b448b2664b3a4bF0233254e9Ab30485Efcc7fc "s_sender()(address)" --rpc-url <a Polygon node>
cast call 0x8CED8e82cf1488B7365C0726aEeD795b6C07582C "getMinDelay()(uint256)" --rpc-url <a Polygon node>
```

The entry reads, in order: the kind, Betting (1); the coin; the eight contracts, in the table's order; their code hashes; the commit; the core's creation block; the state, Building (0); and an empty reason. The cap is not lifted, the relay's sender is the timelock, and the delay is `60`.

### Verification

Each of the eight is verified from the tagged commit with the exact build settings, on Sourcify with no key and on Polygonscan with the explorer's key. Each line has this shape:

```
forge verify-contract <address> <path>:<name> --chain 137 --constructor-args <its constructor arguments> --verifier sourcify
forge verify-contract <address> <path>:<name> --chain 137 --constructor-args <its constructor arguments> --etherscan-api-key "$POLYGONSCAN_API_KEY"
```

The constructor arguments are the games set and the coin for the core; the core for each module and market contract; and the matching module and the Polygon timelock for the relay.

## Network Configuration

> **R5 (Chainlink CRE) configuration.** The R4 Chainlink Functions config (LINK token, Functions Router, DON ID, subscription 191/416) is **retired** — the oracle is now the `CreOracleReceiver` driven by an off-chain Chainlink CRE workflow. The receiver is wired to a trusted **KeystoneForwarder** and a **workflow owner** (the `OspexCreTimelock`), with an optional immutable **workflow-name** pin. CRE execution is funded **off-chain** at the workflow owner — there is no on-chain LINK subscription and no LINK-per-call.

| Parameter | Mainnet (Polygon) | Testnet (Amoy) |
|-----------|-------------------|----------------|
| Chain ID | 137 | 80002 |
| KeystoneForwarder (`KEYSTONE_FORWARDER`) | **no default — required** (Polygon mainnet production forwarder; must be human-confirmed) | CRE Amoy production forwarder (script default; overridable) |
| Workflow Owner (`WORKFLOW_OWNER`) | the `OspexCreTimelock` (the direct linked owner, from `DeployOspexCreTimelock` on Ethereum mainnet) | the CRE workflow owner address |
| Workflow Name (`WORKFLOW_NAME`, immutable) | optional pin — `0`/empty = owner-only binding; if enforced, the **SHA256-derived bytes10** the CRE engine stamps into report metadata (NOT bytes10 of the plaintext name) | same posture |
| Token | Native USDC (6 decimals) | Mock USDC (6 decimals) |
| USDC Address | `0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359` | `0xB1D1c0A8Cc8BB165b34735972E798f64A785eaF8` |

> **Workflow-name footgun:** `WORKFLOW_NAME` is **immutable** on the receiver. If you enforce it, it MUST be the SHA256-derived bytes10 that the CRE engine stamps into report metadata (i.e. `SHA256(name)` → first 10 hex chars → those 10 ASCII chars as bytes), **not** `bytes10` of the plaintext name. Passing the plaintext value makes `onReport` reject every report and **permanently bricks the immutable receiver**. The plaintext name registered via the timelocked `upsertWorkflow` on the WorkflowRegistry (default `"osverify"`) and the name whose SHA256-bytes10 the receiver enforces **must be the same name** — this is a hard cross-component invariant.

---

## Local Anvil Fork Test (Run This First)

Before deploying to live Amoy, validate the full deployment sequence on a local fork. Start an Anvil fork of Amoy, then run `DeployAmoyCre.s.sol` against it:

```bash
# 1. Start an Anvil fork pulling live Amoy state (in a separate terminal):
anvil --fork-url $AMOY_RPC

# 2. Deploy against the fork (set the CRE receiver env values — see Testnet Deployment below):
WORKFLOW_OWNER=0xYourWorkflowOwner \
forge script script/DeployAmoyCre.s.sol:DeployAmoyCre \
  --rpc-url http://127.0.0.1:8545 \
  --broadcast \
  --via-ir \
  --optimize \
  -vvvv
```

Set `AMOY_RPC` to your Alchemy Amoy RPC URL (e.g. `https://polygon-amoy.g.alchemy.com/v2/YOUR_KEY`). The fork pulls live Amoy state so the deploy exercises the real token/forwarder addresses.

**What depends on live Amoy state (pulled by the fork):**
- Mock USDC contract at `0xB1D1c0A8Cc8BB165b34735972E798f64A785eaF8`
- The CRE production KeystoneForwarder (`DeployAmoyCre` default, or `KEYSTONE_FORWARDER` override)

**What won't work on the fork (expected):**
- CRE workflow reports (no DON / KeystoneForwarder write-back on a local fork) — the receiver deploys and registers, but no off-chain workflow will report into it locally.

If the fork deployment succeeds (all modules registered, `finalize()` clean), you're clear to deploy to live Amoy.

---

## CRE Deploy Flow (read first — order matters)

The R5 oracle is a Chainlink CRE workflow whose on-chain receiver (`CreOracleReceiver`) is governed directly by a per-action timelock (`OspexCreTimelock`). Deploy in this order:

1. **Deploy governance on Ethereum mainnet FIRST.** `DeployOspexCreTimelock.s.sol` deploys the `OspexCreTimelock` — a per-action timelock that is the DIRECT raw-call linked owner of the CRE workflow in the WorkflowRegistry (there is no adapter and no OZ `TimelockController`). It is two-phase: `deploy()` stands up the timelock in its bootstrap state (global delay 0), then `configureAndLockdown()` raises the global delay to 7 days, sets the registry `allowlistRequest` fast lane to 1s, and hands ADMIN to the timelock itself. Record the **timelock address** — it becomes `WORKFLOW_OWNER` for the protocol deploy.

   ```bash
   DEPLOYER_ADDRESS=0xMainnetGasPayer \
   OSPEX_TIMELOCK_CONTROLLER=0xColdWalletController \
   forge script script/DeployOspexCreTimelock.s.sol:DeployOspexCreTimelock --sig 'deploy()' \
     --rpc-url $ETH_MAINNET_RPC --broadcast -vvvv
   ```

   Env: `WORKFLOW_REGISTRY` (default `0x4Ac54353FA4Fa961AfcC5ec4B118596d3305E7e5`, Ethereum-mainnet WorkflowRegistry 2.0.0); `OSPEX_TIMELOCK_CONTROLLER` (the single cold-wallet controller holding proposer/executor/canceller — required); `DEPLOYER_ADDRESS` (temporary admin / gas payer — required); `OSPEX_TIMELOCK_FINAL_DELAY` in seconds (default `604800` = 7d, applied in `configureAndLockdown()`). `deploy()` stands up the single timelock in its bootstrap state (global delay 0); the registry `linkOwner` + `upsertWorkflow` (and the `allowlistRequest` secret op) are separate calls the timelock issues via schedule/execute, then `configureAndLockdown()` raises the delay to 7d and locks down admin. The workflow name comes from the registered `upsertWorkflow`, not from this script.

2. **Deploy the protocol** with `DeployAmoyCre.s.sol` (testnet) / `DeployPolygonCre.s.sol` (mainnet) — deploys `CreOracleReceiver` into the `CRE_ORACLE_RECEIVER` slot wired to the forwarder + workflow owner from step 1.

3. **Deploy + register the CRE workflow** (separate `ospex-cre` repo) and point it at the receiver via the registry's timelocked `linkOwner` + `upsertWorkflow` (issued by the `OspexCreTimelock`). Fund the CRE workflow owner **off-chain** (there is no on-chain LINK subscription).

### CreOracleReceiver env values (read exactly as the scripts read them)

| Env | Meaning |
|-----|---------|
| `KEYSTONE_FORWARDER` | Trusted KeystoneForwarder that delivers CRE reports. **No mainnet default — required.** The receiver reverts on the zero address. |
| `WORKFLOW_OWNER` | **Required.** The `OspexCreTimelock` address from step 1. The receiver enforces this against the report-metadata owner. |
| `WORKFLOW_NAME` | **Immutable.** `0`/empty = owner-only binding (name not enforced). If enforced it MUST be the **SHA256-derived bytes10** the CRE engine stamps into report metadata, **NOT** `bytes10` of the plaintext name — a wrong value permanently bricks the immutable receiver. Must match the plaintext name registered via the timelocked `upsertWorkflow` on the WorkflowRegistry (default `"osverify"`). |
| `DEPLOYER_ADDRESS` | The funded EOA that broadcasts (gas payer). On mainnet it must equal the approved deployer (hard guard). |

---

## Testnet Deployment (Polygon Amoy, Chain ID 80002)

### Prerequisites

1. [Foundry](https://book.getfoundry.sh/getting-started/installation) installed
2. Submodules initialized: `git submodule update --init --recursive`
3. Deployer wallet funded with POL for gas ([Polygon Faucet](https://faucet.polygon.technology/))
4. CRE governance deployed (step 1 of the CRE Deploy Flow) — you have the `WORKFLOW_OWNER` timelock address
5. CRE workflow owner funded **off-chain** (no on-chain LINK subscription)

### Deploy Command

```bash
WORKFLOW_OWNER=0xOspexCreTimelock \
forge script script/DeployAmoyCre.s.sol:DeployAmoyCre \
  --rpc-url https://rpc-amoy.polygon.technology \
  --broadcast \
  --verify \
  --etherscan-api-key "$POLYGONSCAN_API_KEY" \
  --interactive \
  --via-ir \
  --optimize \
  -vvvv
```

`DeployAmoyCre` uses the CRE Amoy production KeystoneForwarder as its default; override with `KEYSTONE_FORWARDER=0x...` if needed. To use a different deployer wallet, prefix `DEPLOYER_ADDRESS=0xYourWallet`. To pin the immutable workflow name, set `WORKFLOW_NAME` to the SHA256-derived bytes10 value (see the CRE env table above).

### Post-Deploy Checklist (Amoy)

- [ ] Deployment script completed without reverts
- [ ] All module registrations verified (script checks this automatically)
- [ ] All 3 scorer modules recognized by `isApprovedScorer()` (script checks this automatically)
- [ ] Save all deployed contract addresses from the console output
- [ ] Confirm `CreOracleReceiver` is registered in the `CRE_ORACLE_RECEIVER` slot (script asserts this automatically)
- [ ] Confirm the deployed receiver's workflow owner == `WORKFLOW_OWNER` (the `OspexCreTimelock`)
- [ ] Deploy/register the CRE workflow (`ospex-cre`) and point it at this receiver via the registry's timelocked `linkOwner` + `upsertWorkflow`
- [ ] Fund the CRE workflow owner **off-chain**
- [ ] Update downstream services (indexer, read API, market data writer, market maker, frontend) with the new contract addresses
- [ ] Run the post-deploy event smoke test from [`testing/POST_DEPLOY_SMOKE_TEST.md`](testing/POST_DEPLOY_SMOKE_TEST.md) — confirms downstream consumers decode every event payload correctly

---

## Mainnet Deployment (Polygon, Chain ID 137)

### Prerequisites

1. CRE governance deployed on **Ethereum mainnet** (step 1 of the CRE Deploy Flow) — you have the `WORKFLOW_OWNER` timelock address
2. The real Polygon-mainnet production **KeystoneForwarder** address, human-confirmed (`DeployPolygonCre` has **no default** for it)
3. `DEPLOYER_ADDRESS` equal to the approved mainnet deployer (hard guard in the script)
4. CRE workflow owner funded **off-chain**

### Deploy Command

```bash
DEPLOYER_ADDRESS=0xApprovedMainnetDeployer \
KEYSTONE_FORWARDER=0xPolygonMainnetForwarder \
WORKFLOW_OWNER=0xOspexCreTimelock \
forge script script/DeployPolygonCre.s.sol:DeployPolygonCre \
  --rpc-url $POLYGON_RPC_URL \
  --broadcast \
  --verify \
  --etherscan-api-key "$POLYGONSCAN_API_KEY" \
  --interactive \
  --via-ir \
  --optimize \
  -vvvv
```

> **Do NOT use `https://polygon-rpc.com`** — it returns 401 as of March 2026. Use your Alchemy RPC URL from `.env`.

> To pin the immutable workflow name, also set `WORKFLOW_NAME` to the SHA256-derived bytes10 value (see the CreOracleReceiver env table). The plaintext name must match the one registered via the timelocked `upsertWorkflow` on the WorkflowRegistry (default `"osverify"`).

### Mainnet vs. Amoy Configuration

`DeployPolygonCre.s.sol` carries the canonical mainnet constants. The full per-network parameter list (with rationale) is in [`deployment/DEPLOYMENT_PARAMETERS.md`](deployment/DEPLOYMENT_PARAMETERS.md). Before any future redeploy, diff the script's constants against that reference. Headline values:

| Value | Amoy | Mainnet |
|-------|------|---------|
| KeystoneForwarder | CRE Amoy forwarder (script default) | **no default — set `KEYSTONE_FORWARDER`, human-confirmed** |
| Workflow Owner | `OspexCreTimelock` | `OspexCreTimelock` (Ethereum-mainnet governance) |
| Workflow Name | optional pin (SHA256-bytes10) | optional pin (SHA256-bytes10) |
| USDC | `0xB1D1c0...eaF8` (mock) | `0x3c499c...3359` (native) |
| Fee Receiver | deployer | `0xdaC630...5114` |
| Void cooldown | 1 day | 7 days |

### Post-Deploy Checklist (Mainnet)

- [ ] Deployment script completed without reverts
- [ ] All module registrations verified
- [ ] All 3 scorer modules recognized by `isApprovedScorer()`
- [ ] Contract source code verified on Polygonscan
- [ ] Confirm `CreOracleReceiver` is registered in the `CRE_ORACLE_RECEIVER` slot (script asserts this automatically)
- [ ] Confirm the deployed receiver's workflow owner == `WORKFLOW_OWNER` (the Ethereum-mainnet `OspexCreTimelock`)
- [ ] Deploy/register the CRE workflow (`ospex-cre`) and point it at this receiver via the registry's timelocked `linkOwner` + `upsertWorkflow`
- [ ] Fund the CRE workflow owner **off-chain**
- [ ] Update all downstream services (indexer, read API, market data writer, market maker, frontend) with the new contract addresses
- [ ] Run the post-deploy event smoke test from [`testing/POST_DEPLOY_SMOKE_TEST.md`](testing/POST_DEPLOY_SMOKE_TEST.md)
- [ ] Test with small positions before announcing

---

## Deployment Order

The deploy scripts create contracts in this order:

1. **OspexCore** — immutable core registry and event hub
2. **ContestModule** — sports events (needs OspexCore)
3. **LeaderboardModule** — competitions, ROI tracking, prizes
4. **RulesModule** — leaderboard eligibility rules
5. **MoneylineScorerModule** — moneyline bet scoring
6. **SpreadScorerModule** — spread bet scoring
7. **TotalScorerModule** — over/under scoring
8. **MatchingModule** — EIP-712 signed-order matching
9. **TreasuryModule** — fee collection and prize pools (needs USDC + fee receiver)
10. **SpeculationModule** — market lifecycle (needs void cooldown)
11. **PositionModule** — user fund escrow (needs USDC)
12. **SecondaryMarketModule** — position trading (needs USDC)
13. **CreOracleReceiver** — Chainlink CRE oracle receiver (needs KeystoneForwarder + workflow owner + optional immutable workflow name)

After deployment: all modules registered with OspexCore via `bootstrapModules()`, then `finalize()` permanently locks the registry. No admin key remains.

See [TRUST_MODEL.md](TRUST_MODEL.md) for the full trust model.

---

## EIP-712 Domain Separator

`MatchingModule` uses OpenZeppelin's `EIP712("Ospex", "1")` which computes the domain separator from `block.chainid` at runtime. No hardcoded chain ID anywhere — it's automatically 80002 on Amoy and 137 on mainnet.

---

## Known Amoy Testnet Quirks

Amoy is a checkpoint, not a destination. These are known issues — **do not rabbit-hole on them**:

- **Gas estimation oddities**: Amoy gas estimates can be wildly inaccurate. If a transaction fails with "out of gas" but works on the Anvil fork, try bumping the gas limit manually with `--gas-limit`.
- **Event indexing delays / out-of-order events**: Amoy's block production is irregular. Events may appear out of order or with significant delays. Downstream indexers may see events late on Amoy — this is the network, not a bug.
- **RPC flakiness**: `rpc-amoy.polygon.technology` drops connections periodically. If `forge script` fails mid-broadcast, check the broadcast log (`broadcast/`) for which transactions landed and resume manually.
- **Contract verification failures**: Polygonscan Amoy verification can time out or return spurious errors. Retry, or verify manually via the Polygonscan UI.
- **CRE report latency / log-trigger lag**: CRE workflow reports on Amoy can take minutes. There is also a registration-lag gotcha — emit oracle requests several minutes *after* `cre workflow deploy` (no backfill of pre-deploy events). Don't assume scoring is broken if it's slow.

**Rule of thumb**: If it works on the Anvil fork but acts weird on live Amoy, it's probably Amoy. Move on to mainnet when the deployment sequence and contract registrations are confirmed.

---

## Local Deployment

The Functions-era pure-Anvil script (`DeployAnvilFull.s.sol`, with `MockLinkToken` / `MockFunctionsRouter` mocks) was removed in the R5 CRE migration — CRE has no on-chain LINK/router to mock. For local end-to-end testing, run `DeployAmoyCre.s.sol` against an Anvil **fork** of Amoy (see [Local Anvil Fork Test](#local-anvil-fork-test-run-this-first) above): the fork supplies the real token + KeystoneForwarder addresses the receiver needs. Note that CRE workflow reports do not arrive on a local fork (no DON write-back), so scoring is exercised against live Amoy / mainnet, not locally.

For unit-testing contract interactions without any external dependencies, use the Foundry test suite (`forge test`), which constructs all modules and mocks in-memory.
