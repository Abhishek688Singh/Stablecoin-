# Decentralized StableCoin (SanaC) Protocol

Welcome to the **SanaC (`SANA`)** Protocol repository. This document serves as a comprehensive guide to understanding, deploying, interacting with, testing, and auditing the Decentralized StableCoin system.

**SanaC** is a minimal, exogenously collateralized, USD-pegged, algorithmically stable cryptocurrency built with [Foundry](https://getfoundry.sh/) (`Solc 0.8.20`). Heavily inspired by MakerDAO's DSS system and stripped down to its bare essentials, the protocol pairs a strictly `Ownable` ERC-20 token (`DecentralizedStableCoin`) with an algorithmic collateral/debt engine (`DSCEngine`) backed by **WETH** and **WBTC**, priced via **Chainlink Price Feeds** with a 3-hour stale-oracle circuit breaker (`OracleLib`).

---

## Table of Contents

1. [Protocol Specification](#1-protocol-specification)
2. [User Documentation](#2-user-documentation)
3. [Developer Documentation](#3-developer-documentation)
4. [Architecture Guide](#4-architecture-guide)
5. [Security Reference](#5-security-reference)
6. [Auditor Documentation](#6-auditor-documentation)
7. [Testing Guide & Verified Metrics](#7-testing-guide--verified-metrics)
8. [Educational Resource](#8-educational-resource)
9. [License](#9-license)

---

## 1. Protocol Specification

### Key Characteristics

| Parameter | Constant / Value in Code | Description |
| :--- | :--- | :--- |
| **Token Name / Symbol** | `"SanaC"` / `"SANA"` | Exogenous ERC-20 burnable stablecoin (`18` decimals) |
| **Collateral Types** | `WETH`, `WBTC` | Wrapped Ethereum and Wrapped Bitcoin (`HelperConfig.s.sol`) |
| **Peg** | Algorithmic soft-peg to `$1.00 USD` | Backed by overcollateralized exogenous crypto reserves |
| **Collateralization Ratio** | `200%` | Collateral USD value must stay at least `2x` minted SANA debt |
| **Liquidation Threshold** | `LIQUIDATION_THRESHOLD = 50` (`LIQUIDATION_PRECISION = 100`) | `50%` of collateral USD value counts toward debt capacity |
| **Min Health Factor** | `MIN_HEALTH_FACTOR = 1e18` (`PRECISION = 1e18`) | Positions below `1.0` (`1e18`) are liquidatable |
| **Liquidation Bonus** | `LIQUIDATION_BONUS = 10` (`10%`) | Liquidators earn a `10%` collateral bonus on covered debt |
| **Oracle Precision** | `ADDITIONAL_FEED_PRECISION = 1e10` | Scales 8-decimal Chainlink feeds (`1e8`) to `1e18` WAD precision |
| **Oracle Staleness Timeout** | `TIMEOUT = 3 hours` | Reverts with `OracleLib__StalePrice()` if `block.timestamp - updatedAt > 3 hours` |

### Core Solvency Formula

$$\text{Health Factor} = \frac{\left(\frac{\text{Collateral Value in USD} \times \text{LIQUIDATION\_THRESHOLD}}{\text{LIQUIDATION\_PRECISION}}\right) \times \text{PRECISION}}{\text{Total SANA Minted}}$$

## 2. User Documentation

### Core Concepts

* **Collateral:** To mint `SANA`, you must deposit `WETH` or `WBTC` into `DSCEngine`.
* **Overcollateralization:** For every `$1` of `SANA` you mint, you must maintain at least `$2` worth of collateral (`200%` ratio). If your collateral value drops below the threshold, your position becomes eligible for liquidation.
* **Health Factor:** A `1e18`-scaled metric determining position safety. A Health Factor `< 1.0` (`< 1e18`) means the position is undercollateralized and vulnerable to liquidation.

### How to Use the Protocol

1. **Deposit Collateral:** Supply `WETH` or `WBTC` via `depositCollateral(token, amount)`.
2. **Mint SANA:** Borrow `SANA` against deposited collateral via `mintDsc(amount)`, or combine steps 1 and 2 in a single transaction with `depositCollateralAndMintDsc(token, amountCollateral, amountDscToMint)`.
3. **Burn SANA:** Repay minted debt via `burnDsc(amount)`.
4. **Redeem Collateral:** Withdraw collateral via `redeemCollateral(token, amount)`, or burn `SANA` and withdraw simultaneously using `redeemCollateralForDsc(token, amountCollateral, amountDscToBurn)`.
5. **Liquidate:** Any external actor can liquidate a position with Health Factor `< 1e18` via `liquidate(collateral, user, debtToCover)`, burning `SANA` to cover debt and seizing equivalent collateral plus a `10%` bonus.

---

## 3. Developer Documentation

### Prerequisites & Setup

The project uses [Foundry](https://getfoundry.sh/) (`Solc 0.8.20`):

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

Clone with submodules (or initialize after cloning):

```bash
git clone --recurse-submodules https://github.com/Abhishek688Singh/SANA_Stablecoin.git
cd SANA_Stablecoin
# or: git submodule update --init --recursive
```

Dependencies in `lib/`: `chainlink-brownie-contracts`, `forge-std`, `openzeppelin-contracts`.

### Build, Format & Gas Commands

```bash
forge build                 # Compile contracts (Solc 0.8.20)
forge test -vvv             # Run unit + stateful invariant tests
forge coverage --report summary  # Generate coverage summary
forge test --gas-report     # Generate per-function gas usage table
forge fmt                   # Format Solidity sources
```

### Deployment Scripts & Networks (`script/DeployDSC.s.sol` & `script/HelperConfig.s.sol`)

`DeployDSC.s.sol` deterministically wires the protocol:
1. Initializes `HelperConfig` to select network-specific Price Feeds, token addresses, and deployer key by `block.chainid`.
2. Deploys `DecentralizedStableCoin`.
3. Deploys `DSCEngine` with permitted collateral tokens (`[weth, wbtc]`), Chainlink feeds (`[wethUsdPriceFeed, wbtcUsdPriceFeed]`), and the `DecentralizedStableCoin` address.
4. Transfers ownership of `DecentralizedStableCoin` to `DSCEngine` so only the engine can mint/burn `SANA`.

**Supported Networks:**
* **Sepolia Testnet (`chainid == 11155111`):**
  * `WETH`: `0xdd13E55209Fd76AfE204dBda4007C227904f0a81` | `WETH/USD Feed`: `0x694AA1769357215DE4FAC081bf1f309aDC325306`
  * `WBTC`: `0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063` | `WBTC/USD Feed`: `0x1b44F3514812d835EB1BDB0acB33d3fA3351Ee43`
  * Reads `PRIVATE_KEY` via `vm.envUint("PRIVATE_KEY")`.
* **Local Anvil (fallback):** Dynamically deploys `MockV3Aggregator` (`8` decimals, `$2,000` ETH / `$1,000` BTC) and `ERC20Mock` contracts for WETH/WBTC.

```bash
forge script script/DeployDSC.s.sol:DeployDSC \
  --rpc-url "$SEPOLIA_RPC_URL" \
  --broadcast --verify --etherscan-api-key "$ETHERSCAN_API_KEY"
```

---

## 4. Architecture Guide

```mermaid
flowchart LR
    U["User / Liquidator"] -->|"depositCollateral / mintDsc<br/>burnDsc / redeemCollateral / liquidate"| E["DSCEngine<br/>src/DSCEngine.sol"]
    E -->|"mint / burn (onlyOwner)"| T["DecentralizedStableCoin (SANA)<br/>src/DecentralizedStableCoin.sol"]
    E -->|"transferFrom / transfer"| C["Collateral ERC-20s<br/>WETH & WBTC"]
    E -->|"latestRoundData / staleCheckLarestRoundData"| O["OracleLib + Chainlink Price Feeds<br/>src/libraries/OracleLib.sol"]
```

### Core Contracts & Libraries

1. **`DecentralizedStableCoin.sol` (`src/DecentralizedStableCoin.sol`):**
   * Extends `ERC20`, `ERC20Burnable`, and `Ownable` with token name `"SanaC"` and symbol `"SANA"`.
   * Restricts `mint()` and `burn()` via `onlyOwner` (owned by `DSCEngine` post-deployment).
   * Custom errors (`3`): `DecentralizedStableCoin_MustBeMoreThenZero`, `DecentralizedStableCoin_BurnAmountExceedsBalance`, `DecentralizedStableCoin_NotZeroAddress`.
2. **`DSCEngine.sol` (`src/DSCEngine.sol`):**
   * Core vault manager and solvency engine inheriting `ReentrancyGuard`.
   * Tracks per-user collateral (`sCollateralDeposited`), minted debt (`sDscMinted`), allowed token price feeds (`sPriceFeed`), and collateral token list (`sCollateralTokens`).
   * Emits `CollateralDeposited` and `CollateralRedeemed`.
   * Custom errors (`8`): `DSCEngine__NeedsMoreThenZero`, `DSCEngine__TokenAddressLengthAndPriceFeedAddressLengthMustBeSame`, `DSCEngine__NotAllowedToken`, `DSCEngine__TransferFailed`, `DSCEngine__BreakHealthFactor(uint256)`, `DSCEngine__MintFailed`, `DSCEngine__HealthFactorOk`, `DSCEngine__HealthFactorNotImproved`.
   * State-mutating functions: `depositCollateralAndMintDsc`, `depositCollateral`, `redeemCollateralForDsc`, `redeemCollateral`, `mintDsc`, `burnDsc`, `liquidate`.
   * View/pure functions: `getTokenAmountFromUsd`, `getAccountCollateralValue`, `getUsdValue`, `getAccountInformation`, `getHealthFactor`, `calculateHealthFactor`, `getCollateralTokens`, `getCollateralBalanceOfUser`, `getCollateralTokenPriceFeed`, `getPrecision`, `getLiquidationThreshold`, `getLiquidationPrecision`, `getMinHealthFactor`, `getLiquidationBonus`.
3. **`OracleLib.sol` (`src/libraries/OracleLib.sol`):**
   * Extends Chainlink's `AggregatorV3Interface` with `staleCheckLarestRoundData()` (`TIMEOUT = 3 hours`, error `OracleLib__StalePrice()`). Acts as a circuit breaker if Chainlink feeds stop updating.

### Repository Structure

```text
SANA_Stablecoin/
├── .github/workflows/test.yml                 # CI: forge fmt, forge build, forge test -vvv
├── script/
│   ├── DeployDSC.s.sol                        # Deploys DecentralizedStableCoin + DSCEngine & transfers ownership
│   └── HelperConfig.s.sol                     # Sepolia (11155111) feeds/tokens + local Anvil mocks
├── src/
│   ├── DecentralizedStableCoin.sol            # Ownable ERC20Burnable token ("SanaC" / "SANA")
│   ├── DSCEngine.sol                          # Collateral, mint/burn, health factor, liquidation engine
│   └── libraries/OracleLib.sol                # 3-hour Chainlink stale-price check library
├── test/
│   ├── fuzz/
│   │   ├── failingOnRevert/
│   │   │   ├── StopOnRevertHandler.t.sol      # Active handler (depositCollateral, redeemCollateral)
│   │   │   └── StopOnRevertInvariants.t.sol   # Active invariants (128 runs x 128 depth)
│   │   ├── continueOnRevert/                  # Commented-out experimental handler/invariants
│   │   ├── Handler.t.sol                      # Commented-out draft handler
│   │   ├── Invariants.t.sol                   # Commented-out draft invariants
│   │   └── OpenInvariantsTests.t.sol          # Commented-out stateless open invariants
│   ├── mocks/                                 # DecentralizedStableCoinMock, DSCEngineMock, ERC20Mock, MockV3Aggregator
│   └── unit/DSCEngine.t.sol                   # 12 unit tests (constructor, price, deposit, mint boundaries)
├── .gas-snapshot                              # 2 baseline test snapshots
├── foundry.toml                               # Solc 0.8.20, invariant runs=128 depth=128 fail_on_revert=true
└── STOP_VS_CONTINUE_ON_REVERT.md              # Notes on StopOnRevert vs ContinueOnRevert invariant handlers
```

---

## 5. Security Reference

### Access Control & Reentrancy
* **`DecentralizedStableCoin`:** `mint()` and `burn()` are restricted by `onlyOwner`, transferred to `DSCEngine` by `DeployDSC.s.sol`.
* **`DSCEngine`:** Inherits `ReentrancyGuard`. `depositCollateral`, `redeemCollateral`, and `mintDsc` (along with composite helpers `depositCollateralAndMintDsc` and `redeemCollateralForDsc`) are guarded by `nonReentrant`. *(Note: `burnDsc` and `liquidate` do not carry `nonReentrant` in the current version.)*

### Oracle Security
* `OracleLib.staleCheckLarestRoundData()` reverts with `OracleLib__StalePrice()` when `block.timestamp - updatedAt > 3 hours`, protecting `getTokenAmountFromUsd()` (and `liquidate()`, which invokes it) against frozen Chainlink feeds.

### Solvency
* The `50%` liquidation threshold (`200%` overcollateralization) and `10%` liquidation bonus incentivize external liquidators to repay bad debt before positions become insolvent. *(Note: Automated Chainlink Keepers are not implemented; liquidations are triggered externally.)*

---

## 6. Auditor Documentation

If you are auditing this codebase, note these implementation details and observed findings on the current `main` branch:

* **Precision Math:** Chainlink feeds (`1e8`) are scaled to `1e18` WAD precision via `ADDITIONAL_FEED_PRECISION = 1e10`.
* **Health Factor Calculation:**
  $$\text{Health Factor} = \frac{\left(\frac{\text{Collateral Value in USD} \times \text{LIQUIDATION\_THRESHOLD}}{\text{LIQUIDATION\_PRECISION}}\right) \times \text{PRECISION}}{\text{Total SANA Minted}}$$
  Returns `type(uint256).max` when `totalDscMinted == 0` to avoid division by zero.
* **CEI & Known Audit Items:**
  1. **`DecentralizedStableCoin.sol` balance checks (`burn` & `mint`):** Lines 40 and 58 read `msg.sender.balance` (native ETH balance of `DSCEngine`) instead of `balanceOf(msg.sender)` in `burn()` and `_amount <= 0` in `mint()`. Consequently, `burn()` compares `_value` against `DSCEngine`'s ETH balance (reverting with `DecentralizedStableCoin_BurnAmountExceedsBalance()` if ETH balance `< _value`), and `mint()` checks `if (_amount < msg.sender.balance)` instead of `if (_amount <= 0)`.
  2. **Stale-Oracle Check Coverage:** `DSCEngine.getTokenAmountFromUsd()` calls `feed.staleCheckLarestRoundData()`, whereas `DSCEngine.getUsdValue()` calls `priceFeed.latestRoundData()` directly without the 3-hour staleness check.
  3. **Reentrancy & Test Scope:** `burnDsc` and `liquidate` omit `nonReentrant`, and the active test suite does not yet cover `redeemCollateral`, `burnDsc`, `liquidate`, or `OracleLib` stale-price revert paths.

---

## 7. Testing Guide & Verified Metrics

Measured with `forge Version: 1.7.1` (`Solc 0.8.20`):

### Running Tests

```bash
forge test -vvv
```

### 1. Active Test Suite (`14 passed, 0 failed, 0 skipped`)

* **Unit Tests (`test/unit/DSCEngine.t.sol` — `12` tests):**
  * Constructor validation (`testRevertIfTokenLengthDosentMatchPriceFeedLength`).
  * Price scaling & USD conversions (`testGetUsdValue`, `testGetTokenAmountFromUsd`).
  * Collateral validation & accounting (`testRevertIfCollateralZero`, `testDepositCollateralRevertsForUnsupportedToken`, `testDepositCollateralAndGetAccountInfo`).
  * Minting & Health Factor boundaries (`testCantMintWithoutDepositCollateral`, `testMintWithZeroRevertsNeedsMoreThenZero`, `testUserDepositedEnoughCollateralAndMintCorrectly`, `testMintDscAtHealthFactorBoundary`, `testMintDscJustAboveTheHealthFactorBoundaryRevertsBreakHealthFactor`, `testMintDscFailRevertsMintFailed`).
* **Stateful Fuzz / Invariant Tests (`test/fuzz/failingOnRevert/StopOnRevertInvariants.t.sol` — `2` invariants, `128` runs × `128` depth = `16,384` calls each, `0` reverts):**
  * `invariant_protocallMustHaveMoreValueThenTotalSupply`: Asserts total USD value of WETH + WBTC held by `DSCEngine` `>= dsc.totalSupply()`.
  * `invariant_gettersShouldNotBeRevert`: Asserts core protocol getter calls never revert.
  * `StopOnRevertHandler.t.sol`: Bounds `depositCollateral` and `redeemCollateral` to valid user states. *(Experimental suites `ContinueOnRevert*`, `Handler.t.sol`, `Invariants.t.sol`, and `OpenInvariantsTests.t.sol` are currently commented out.)*

### 2. Measured Coverage (`forge coverage --report summary`)

| File | % Lines | % Statements | % Branches | % Funcs |
| :--- | :--- | :--- | :--- | :--- |
| `src/DSCEngine.sol` | `75.89%` (85/112) | `71.17%` (79/111) | `45.45%` (5/11) | `84.38%` (27/32) |
| `src/DecentralizedStableCoin.sol` | `35.71%` (5/14) | `33.33%` (4/12) | `0.00%` (0/4) | `50.00%` (1/2) |
| `src/libraries/OracleLib.sol` | `100.00%` (6/6) | `85.71%` (6/7) | `0.00%` (0/1) | `100.00%` (1/1) |
| **`src/` Subtotal** | **`72.73%` (96/132)** | **`68.46%` (89/130)** | **`31.25%` (5/16)** | **`82.86%` (29/35)** |
| `script/DeployDSC.s.sol` | `100.00%` (12/12) | `100.00%` (14/14) | `100.00%` (0/0) | `100.00%` (1/1) |
| `script/HelperConfig.s.sol` | `70.59%` (12/17) | `77.78%` (14/18) | `33.33%` (1/3) | `66.67%` (2/3) |
| **Total (incl. `test/mocks/` & handler)** | **`60.76%` (209/344)** | **`61.75%` (205/332)** | **`26.47%` (9/34)** | **`59.09%` (52/88)** |

### 3. Measured Gas Report (`forge test --gas-report`)

| Contract | Function | Min | Avg | Median | Max | # Calls |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `DSCEngine` | `depositCollateral` | `22,321` | `65,520` | `65,037` | `82,185` | `16,510` |
| `DSCEngine` | `mintDsc` | `21,713` | `101,774` | `96,520` | `147,071` | `5` |
| `DSCEngine` | `redeemCollateral` | `107,853` | `112,241` | `112,665` | `112,785` | `42` |
| `DSCEngine` | `depositCollateralAndMintDsc` | `201,892` | `201,892` | `201,892` | `201,892` | `1` |
| `DSCEngine` | `getTokenAmountFromUsd` | `22,896` | `22,896` | `22,896` | `22,896` | `2` |
| `DSCEngine` | `getUsdValue` | `17,384` | `17,384` | `17,384` | `17,384` | `3` |
| `OracleLib` | `staleCheckLarestRoundData` | `15,000` | `15,000` | `15,000` | `15,000` | `2` |

---

## 8. Educational Resource

For developers studying DeFi protocol engineering, this repository demonstrates:
* **Algorithmic Stablecoin Mechanics:** Exogenous collateralization, health factor enforcement, and liquidation bonus incentives.
* **Oracle Hardening:** Scaling Chainlink `1e8` USD price feeds to `1e18` WAD math and implementing a 3-hour staleness circuit breaker (`OracleLib`).
* **Stateful Invariant Fuzzing:** Using `StopOnRevertHandler` (`128` runs × `128` depth) to assert global collateral solvency across thousands of randomized call sequences (see `STOP_VS_CONTINUE_ON_REVERT.md`).
* **Solidity Patterns:** Custom errors (`12` across `src/`), `immutable` token references, and Checks-Effects-Interactions (CEI) ordering.

---

## 9. License

MIT
