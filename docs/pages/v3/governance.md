---
layout: docs-content
title: Compound III Docs | Governance
permalink: /governance/
docs_namespace: v3

## Element ID: In-page Heading
sidebar_nav_data:
  governance: Governance
  how-a-proposal-works: How a Proposal Works
  asset-list: Asset List
  deploy-implementations: Deploy Implementations
  upgrade-comet: Upgrade Comet
  upgrade-the-asset-list: Upgrade the Asset List
  governance-setters: Governance Setters
  set-comet-factory: Set Comet Factory
  set-asset-list-factory: Set Asset List Factory
  set-governor: Set Governor
  set-pause-guardian: Set Pause Guardian
  set-extension-delegate: Set Extension Delegate
  set-configuration: Set Configuration
  transfer-governor: Transfer Governor
  comet-parameter-setters: Comet Parameter Setters
  set-base-token-price-feed: Set Base Token Price Feed
  set-borrow-kink: Set Borrow Kink
  set-borrow-interest-rate-slope-low: Set Borrow Interest Rate Slope (Low)
  set-borrow-interest-rate-slope-high: Set Borrow Interest Rate Slope (High)
  set-borrow-interest-rate-slope-base: Set Borrow Interest Rate Slope (Base)
  set-supply-kink: Set Supply Kink
  set-supply-interest-rate-slope-low: Set Supply Interest Rate Slope (Low)
  set-supply-interest-rate-slope-high: Set Supply Interest Rate Slope (High)
  set-supply-interest-rate-slope-base: Set Supply Interest Rate Slope (Base)
  set-store-front-price-factor: Set Store Front Price Factor
  set-base-tracking-supply-speed: Set Base Tracking Supply Speed
  set-base-tracking-borrow-speed: Set Base Tracking Borrow Speed
  set-base-minimum-for-rewards: Set Base Minimum For Rewards
  set-borrow-minimum: Set Borrow Minimum
  set-target-reserves: Set Target Reserves
  set-maximum-supported-utilization: Set Maximum Supported Utilization
  asset-list-setters: Asset List Setters
  order-of-factor-updates: Order of Factor Updates
  add-a-new-asset: Add a New Asset
  update-asset-price-feed: Update Asset Price Feed
  update-borrow-collateral-factor: Update Borrow Collateral Factor
  update-liquidation-collateral-factor: Update Liquidation Collateral Factor
  update-liquidation-factor: Update Liquidation Factor
  set-asset-supply-cap: Set Asset Supply Cap
  pause-protocol-functionality: Pause Protocol Functionality
  general-pause: General Pause
  base-asset-pauses: Base Asset Pauses
  all-collateral-pauses: All Collateral Pauses
  single-collateral-asset-pauses: Single Collateral Asset Pauses
  collateral-deactivation: Collateral Deactivation
  pause-status: Pause Status
  erc-20-approve-manager-address: ERC-20 Approve Manager Address
  withdraw-reserves: Withdraw Reserves


---

# Governance

Compound III is a decentralized protocol that is governed by holders and delegates of COMP. Governance allows the community to propose, vote, and implement changes through the administrative smart contract functions of the Compound III protocol. For more information on the Governor and Timelock see the original [governance](/v2/governance) section.

All instances of Compound III are controlled by the Timelock contract which is the same administrator of the Compound v2 protocol. The governance system has control over each *proxy*, the *Configurator implementation*, the *Comet factory*, and the *Comet implementation*.

Each time an immutable parameter is set via governance proposal, a new Comet implementation must be deployed by the Comet factory. If the proposal is approved by the community, the proxy will point to the new implementation upon execution.

To set specific protocol parameters in a proposal, the Timelock must call all of the relevant set methods on the *Configurator* contract, followed by `deployAndUpgradeTo` on the *CometProxyAdmin* contract.

## Multi-chain Governance

The Compound III protocol can be deployed on any EVM chain. The deployment must have access to on-chain asset prices and governance messages passed from Ethereum Mainnet. The [Timelock](/v2/governance/#timelock) on Mainnet is the administrator of all community sanctioned instances of Compound III.

Each deployment outside of Mainnet needs to have a [Bridge Receiver](https://github.com/compound-finance/comet/blob/main/contracts/bridges/BaseBridgeReceiver.sol) and Local Timelock contract on its chain. Governance proposals executed on Mainnet must be read by the chain's bridge and published to the Bridge Receiver. Local Timelocks have an additional delay before Comet admin functions can be called via proposal execution.

Compound III instance initializations are logged on-chain using the [ENS text record system](https://docs.ens.domains/ens-improvement-proposals/ensip-5-text-records). The text record can only be modified by a Governance proposal. It can be viewed at [v3-additional-grants.compound-community-licenses.eth](https://app.ens.domains/name/v3-additional-grants.compound-community-licenses.eth/details) when the browser network is set to Ethereum Mainnet.

## How a Proposal Works

A proposal that changes the parameters of a market has two stages:

1. **Prepare the configuration.** The proposal calls set methods on the *Configurator* contract. The Configurator stores the new values for the market. Comet itself does not change yet.
2. **Upgrade Comet.** The proposal calls `deployAndUpgradeTo` on the *CometProxyAdmin* contract. It calls `deploy` on the Configurator, which creates a new Comet implementation from the stored configuration, and then points the Comet proxy to the new implementation.

Some changes do not need the second stage:

* **Collateral factors, liquidation factors, and supply caps** of listed assets take effect as soon as the set method is called.
* **New assets and asset price feeds** need an upgrade of the asset list, but not of Comet.
* **Comet's own methods**, such as pauses and reserve withdrawals, take effect immediately.

> **Note:** This page describes markets that run Service Patch 2. On these markets, `version()` called on the Comet proxy returns `1.2.2`. Some of these methods do not exist on markets that have not been upgraded, and every collateral parameter change there requires a Comet upgrade.

### Asset List

Each Comet has its own *AssetList* contract, which holds the market's collateral assets and their parameters. The asset list sits behind a proxy with a permanent address. Comet stores this address and keeps using the same asset list after every Comet upgrade.

The asset list and Comet can be upgraded separately:

* **The asset list can be upgraded without Comet.** A new AssetList implementation is placed behind the same proxy, so Comet does not need to change.
* **Comet can be upgraded without the asset list.** If no assets were added and no price feeds were changed, the new Comet implementation uses the existing asset list as it is.

The Configurator detects which case applies. Each AssetList implementation stores a hash of its asset addresses and price feeds. The `deployAssetList` method compares it to the current configuration and only deploys a new implementation if they differ.

| Change | Call after the set methods | AssetList upgrade | Comet upgrade |
| --- | --- | --- | --- |
| Collateral factors, liquidation factor, or supply cap of a listed asset | None | No | No |
| New asset or asset price feed | `deployAndUpgradeAssetListTo` | Yes | No |
| Governance or Comet parameters | `deployAndUpgradeTo` | No | Yes |
| New asset or price feed, together with governance or Comet parameters | `deployAndUpgradeTo` | Yes | Yes |

<details markdown="1">
<summary><h3 id="deploy-implementations">Deploy Implementations</h3></summary>

These functions create new implementation contracts from the configuration stored in the Configurator. Anyone can call them, because a new implementation has no effect until a proxy is upgraded to it. The CometProxyAdmin methods below call them automatically.

#### Configurator

```solidity
function deploy(address cometProxy) external returns (address)

function deployAssetList(address cometProxy) external returns (address assetListProxy, address newAssetListImpl)
```

* `cometProxy`: The address of the Comet proxy to deploy an implementation for.
* `RETURN`: `deploy` returns the address of the new Comet implementation. `deployAssetList` returns the address of the market's AssetList proxy and the address of the new AssetList implementation, or the zero address if a new one is not needed.

</details>

<details markdown="1">
<summary><h3 id="upgrade-comet">Upgrade Comet</h3></summary>

These functions deploy a new Comet implementation and upgrade the Comet proxy to it. The second function also calls the upgraded Comet proxy in the same transaction. They can only be called by the owner of the CometProxyAdmin, or by the market admin on networks where market updates are enabled.

Both functions check the asset list first. If the Configurator holds new assets or price feeds that are not applied yet, the asset list is upgraded too.

#### CometProxyAdmin

```solidity
function deployAndUpgradeTo(Deployable configuratorProxy, TransparentUpgradeableProxy cometProxy) public

function deployUpgradeToAndCall(Deployable configuratorProxy, TransparentUpgradeableProxy cometProxy, bytes memory data) public
```

* `configuratorProxy`: The address of the Configurator proxy.
* `cometProxy`: The address of the Comet proxy to upgrade.
* `data`: The encoded function call to make on the Comet proxy after the upgrade.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="upgrade-the-asset-list">Upgrade the Asset List</h3></summary>

This function deploys a new AssetList implementation and upgrades the market's AssetList proxy to it. The factors and supply caps of all assets are written from the Configurator in the same transaction. Comet is not upgraded. If no assets were added and no price feeds were changed, the function does nothing.

It can only be called by the owner of the CometProxyAdmin, or by the market admin on networks where market updates are enabled.

#### CometProxyAdmin

```solidity
function deployAndUpgradeAssetListTo(Deployable configuratorProxy, TransparentUpgradeableProxy cometProxy) public
```

* `configuratorProxy`: The address of the Configurator proxy.
* `cometProxy`: The address of the Comet proxy that uses the asset list.
* `RETURN`: No return, reverts on error.

</details>

## Governance Setters

These Configurator methods set who controls a market and which contracts it is built from. They can only be called by the Governor of the Configurator.

A new Governor, Pause Guardian, or extension delegate takes effect after [Comet is upgraded](#upgrade-comet). A new factory is used from the next deployment.

<details markdown="1">
<summary><h3 id="set-comet-factory">Set Comet Factory</h3></summary>

This function sets the official contract address of the Comet factory. The only acceptable caller is the Governor.

#### Configurator

```solidity
function setFactory(address cometProxy, address newFactory) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newFactory`: The address of the new Comet contract factory.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-asset-list-factory">Set Asset List Factory</h3></summary>

This function sets the factory contract that deploys new AssetList implementations for a market.

#### Configurator

```solidity
function setAssetListFactory(address cometProxy, address newAssetListFactory) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newAssetListFactory`: The address of the new asset list factory.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-governor">Set Governor</h3></summary>

This function sets the official contract address of the Compound III protocol Governor for subsequent proposals.

#### Configurator

```solidity
function setGovernor(address cometProxy, address newGovernor) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newGovernor`: The address of the new Compound III Governor.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-pause-guardian">Set Pause Guardian</h3></summary>

This function sets the official contract address of the Compound III protocol pause guardian. This address has the power to pause supply, transfer, withdraw, absorb, and buy collateral operations within Compound III. It can also use the [granular pauses](#pause-protocol-functionality) and deactivate a collateral asset.

COMP token-holders designate the Pause Guardian address, which is held by the [Community Multi-Sig](https://etherscan.io/address/0xbbf3f1421d886e9b2c5d716b5192ac998af2012c){:target="_blank"}.

#### Configurator

```solidity
function setPauseGuardian(address cometProxy, address newPauseGuardian) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newPauseGuardian`: The address of the new pause guardian.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-extension-delegate">Set Extension Delegate</h3></summary>

This function sets the official contract address of the protocol's Comet extension delegate. The methods in **CometExt.sol** are able to be called via the same proxy as **Comet.sol**.

#### Configurator

```solidity
function setExtensionDelegate(address cometProxy, address newExtensionDelegate) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newExtensionDelegate`: The address of the new extension delegate contract.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-configuration">Set Configuration</h3></summary>

This function sets the entire configuration of a market, including the address of its asset list proxy. It can only be called once per market. Afterwards, each parameter is changed with its own method. The base token, the tracking index scale, and the asset list proxy address cannot be changed again.

#### Configurator

```solidity
function setConfiguration(address cometProxy, Configuration calldata newConfiguration) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newConfiguration`: The full market configuration. The `assetList` address must not be the zero address, and each market must have its own asset list proxy.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="transfer-governor">Transfer Governor</h3></summary>

This function changes the address of the Configurator's Governor. It takes effect immediately and does not change the Governor of any Comet.

#### Configurator

```solidity
function transferGovernor(address newGovernor) external
```

* `newGovernor`: The address of the new Governor for Configurator.
* `RETURN`: No return, reverts on error.

</details>

## Comet Parameter Setters

These Configurator methods set the parameters that are stored in the Comet implementation. They take effect after [Comet is upgraded](#upgrade-comet).

They can only be called by the Governor of the Configurator. On networks where market updates are enabled, the market admin can also set the interest rate parameters, reward speeds, borrow minimum, and maximum supported utilization.

<details markdown="1">
<summary><h3 id="set-base-token-price-feed">Set Base Token Price Feed</h3></summary>

This function sets the official contract address of the price feed of the protocol base asset.

#### Configurator

```solidity
function setBaseTokenPriceFeed(address cometProxy, address newBaseTokenPriceFeed) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newBaseTokenPriceFeed`: The address of the new price feed contract.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-borrow-kink">Set Borrow Kink</h3></summary>

This function sets the borrow interest rate utilization curve kink for the Compound III base asset.

#### Configurator

```solidity
function setBorrowKink(address cometProxy, uint64 newKink) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newKink`: The new kink parameter.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-borrow-interest-rate-slope-low">Set Borrow Interest Rate Slope (Low)</h3></summary>

This function sets the borrow interest rate slope low bound in the approximate amount of seconds in one year.

#### Configurator

```solidity
function setBorrowPerYearInterestRateSlopeLow(address cometProxy, uint64 newSlope) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newSlope`: The slope low bound as an unsigned integer.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-borrow-interest-rate-slope-high">Set Borrow Interest Rate Slope (High)</h3></summary>

This function sets the borrow interest rate slope high bound in the approximate amount of seconds in one year.

#### Configurator

```solidity
function setBorrowPerYearInterestRateSlopeHigh(address cometProxy, uint64 newSlope) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newSlope`: The slope high bound as an unsigned integer.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-borrow-interest-rate-slope-base">Set Borrow Interest Rate Slope (Base)</h3></summary>

This function sets the borrow interest rate slope base in the approximate amount of seconds in one year.

#### Configurator

```solidity
function setBorrowPerYearInterestRateBase(address cometProxy, uint64 newBase) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newBase`: The slope base as an unsigned integer.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-supply-kink">Set Supply Kink</h3></summary>

This function sets the supply interest rate utilization curve kink for the Compound III base asset.

#### Configurator

```solidity
function setSupplyKink(address cometProxy, uint64 newKink) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newKink`: The new kink parameter.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-supply-interest-rate-slope-low">Set Supply Interest Rate Slope (Low)</h3></summary>

This function sets the supply interest rate slope low bound in the approximate amount of seconds in one year.

#### Configurator

```solidity
function setSupplyPerYearInterestRateSlopeLow(address cometProxy, uint64 newSlope) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newSlope`: The slope low bound as an unsigned integer.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-supply-interest-rate-slope-high">Set Supply Interest Rate Slope (High)</h3></summary>

This function sets the supply interest rate slope high bound in the approximate amount of seconds in one year.

#### Configurator

```solidity
function setSupplyPerYearInterestRateSlopeHigh(address cometProxy, uint64 newSlope) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newSlope`: The slope high bound as an unsigned integer.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-supply-interest-rate-slope-base">Set Supply Interest Rate Slope (Base)</h3></summary>

This function sets the supply interest rate slope base in the approximate amount of seconds in one year.

#### Configurator

```solidity
function setSupplyPerYearInterestRateBase(address cometProxy, uint64 newBase) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newBase`: The slope base as an unsigned integer.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-store-front-price-factor">Set Store Front Price Factor</h3></summary>

This function sets the fraction of the liquidation penalty that goes to buyers of collateral instead of the protocol. This factor is used to calculate the discount rate of collateral for sale as part of the account absorption process. The rate is a decimal scaled up by `10 ^ 18`.

#### Configurator

```solidity
function setStoreFrontPriceFactor(address cometProxy, uint64 newStoreFrontPriceFactor) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newStoreFrontPriceFactor`: The new price factor as an unsigned integer expressed as a decimal scaled up by `10 ^ 18`.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-base-tracking-supply-speed">Set Base Tracking Supply Speed</h3></summary>

This function sets the rate at which base asset supplier accounts accrue rewards.

#### Configurator

```solidity
function setBaseTrackingSupplySpeed(address cometProxy, uint64 newBaseTrackingSupplySpeed) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newBaseTrackingSupplySpeed`: The rate as an APR expressed as a decimal scaled up by `10 ^ 18`.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-base-tracking-borrow-speed">Set Base Tracking Borrow Speed</h3></summary>

This function sets the rate at which base asset borrower accounts accrue rewards.

#### Configurator

```solidity
function setBaseTrackingBorrowSpeed(address cometProxy, uint64 newBaseTrackingBorrowSpeed) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newBaseTrackingBorrowSpeed`: The rate as an APR expressed as a decimal scaled up by `10 ^ 18`.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-base-minimum-for-rewards">Set Base Minimum For Rewards</h3></summary>

This function sets the minimum amount of base asset supplied to the protocol in order for accounts to accrue rewards.

#### Configurator

```solidity
function setBaseMinForRewards(address cometProxy, uint104 newBaseMinForRewards) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newBaseMinForRewards`: The amount of base asset scaled up by 10 to the "decimals" integer in the base asset's contract.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-borrow-minimum">Set Borrow Minimum</h3></summary>

This function sets the minimum amount of base token that is allowed to be borrowed.

#### Configurator

```solidity
function setBaseBorrowMin(address cometProxy, uint104 newBaseBorrowMin) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newBaseBorrowMin`: The minimum borrow as an unsigned integer scaled up by 10 to the "decimals" integer in the base asset's contract.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-target-reserves">Set Target Reserves</h3></summary>

This function sets the target reserves amount. Once the protocol reaches this amount of reserves of base asset, liquidators cannot buy collateral from the protocol.

#### Configurator

```solidity
function setTargetReserves(address cometProxy, uint104 newTargetReserves) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newTargetReserves`: The amount of reserves of base asset as an unsigned integer scaled up by 10 to the "decimals" integer in the base asset's contract.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-maximum-supported-utilization">Set Maximum Supported Utilization</h3></summary>

This function sets the highest utilization that a base asset withdrawal, borrow, or transfer can leave the market at. Transactions that would end above this value revert.

#### Configurator

```solidity
function setMaxSupportedUtilization(address cometProxy, uint64 newMaxSupportedUtilization) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `newMaxSupportedUtilization`: The maximum utilization as a decimal scaled up by `10 ^ 18`. For example, `1e18` is 100%.
* `RETURN`: No return, reverts on error.

</details>

## Asset List Setters

These Configurator methods set the collateral assets of a market and their parameters.

**Changing a collateral factor, a liquidation factor, or a supply cap does not require an upgrade of Comet or of the asset list.** The Configurator stores the new value and writes it to the market's asset list in the same call. If the asset was added with `addAsset` but the asset list has not been upgraded yet, the value is only stored, and it is applied with that upgrade.

New assets and price feeds take effect after [the asset list is upgraded](#upgrade-the-asset-list).

These methods can only be called by the Governor of the Configurator. On networks where market updates are enabled, the market admin can also update the factors and supply caps.

There is no method that overwrites an asset's full configuration. The earlier `updateAsset` method was removed from the Configurator.

### Order of Factor Updates

The three factors of an asset depend on each other. Every update is checked against the asset's other two current factors and reverts if this order is broken:

`borrow collateral factor < liquidation collateral factor < liquidation factor <= 1e18`

When a proposal changes more than one factor, the order of the calls matters:

* **To raise the factors**, update the liquidation factor first, then the liquidation collateral factor, then the borrow collateral factor.
* **To lower the factors**, update the borrow collateral factor first, then the liquidation collateral factor, then the liquidation factor.

To delist an asset, factors can be set to `0` in the same order as when lowering them. The liquidation collateral factor can only be `0` if the borrow collateral factor is `0`, and the liquidation factor can only be `0` if both collateral factors are `0`.

Supply caps do not depend on the factors and can be updated at any point.

<details markdown="1">
<summary><h3 id="add-a-new-asset">Add a New Asset</h3></summary>

This function adds a collateral asset to the end of a market's asset configurations. The asset becomes available after [the asset list is upgraded](#upgrade-the-asset-list). Comet does not need to be upgraded.

The function reverts in these cases:

| Case | Error |
| --- | --- |
| The Comet proxy address is the zero address | `ZeroCometProxyAddress` |
| The asset address is the zero address | `InvalidAddress` |
| The asset is the base token of the market | `BaseTokenAsCollateral` |
| The asset is already in the market's configuration | `AssetAlreadyExists` |

The other values are not checked until the asset list is upgraded. The upgrade reverts if any of these requirements is not met:

* The price feed is not the zero address and has 8 decimals.
* The asset has 19 decimals or fewer.
* The market has 24 assets or fewer.
* The factors follow the [required order](#order-of-factor-updates).

#### Configurator

```solidity
struct AssetConfig {
    address asset;
    address priceFeed;
    uint64 borrowCollateralFactor;
    uint64 liquidateCollateralFactor;
    uint64 liquidationFactor;
    uint128 supplyCap;
}

function addAsset(address cometProxy, AssetConfig calldata assetConfig) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `assetConfig`: The configuration that is added to the array of protocol asset configurations. It no longer has a `decimals` field, because the decimals are read from the asset's contract.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="update-asset-price-feed">Update Asset Price Feed</h3></summary>

This function updates the price feed contract address for a specific asset. The new price feed takes effect after [the asset list is upgraded](#upgrade-the-asset-list). Comet does not need to be upgraded.

#### Configurator

```solidity
function updateAssetPriceFeed(address cometProxy, address asset, address newPriceFeed) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `asset`: The address of the underlying asset smart contract.
* `newPriceFeed`: The address of the new price feed smart contract.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="update-borrow-collateral-factor">Update Borrow Collateral Factor</h3></summary>

This function updates the borrow collateral factor for an asset in the protocol. It takes effect immediately. Neither Comet nor the asset list needs to be upgraded.

The new value must be lower than the current liquidation collateral factor, or `0`. See [Order of Factor Updates](#order-of-factor-updates).

#### Configurator

```solidity
function updateAssetBorrowCollateralFactor(address cometProxy, address asset, uint64 newBorrowCF) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `asset`: The address of the underlying asset smart contract.
* `newBorrowCF`: The collateral factor as an integer that represents the decimal value scaled up by `10 ^ 18`.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="update-liquidation-collateral-factor">Update Liquidation Collateral Factor</h3></summary>

This function updates the liquidation collateral factor for an asset in the protocol. It takes effect immediately. Neither Comet nor the asset list needs to be upgraded.

The new value must be higher than the current borrow collateral factor and lower than the current liquidation factor. It can be `0` if the borrow collateral factor is `0`. See [Order of Factor Updates](#order-of-factor-updates).

#### Configurator

```solidity
function updateAssetLiquidateCollateralFactor(address cometProxy, address asset, uint64 newLiquidateCF) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `asset`: The address of the underlying asset smart contract.
* `newLiquidateCF`: The collateral factor as an integer that represents the decimal value scaled up by `10 ^ 18`.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="update-liquidation-factor">Update Liquidation Factor</h3></summary>

This function updates the liquidation factor for an asset in the protocol. It takes effect immediately. Neither Comet nor the asset list needs to be upgraded.

The new value must be higher than the current liquidation collateral factor and not greater than `1e18`. It can be `0` if both collateral factors are `0`. See [Order of Factor Updates](#order-of-factor-updates).

The liquidation factor is a decimal value that is between 0 and 1 (inclusive) which determines the amount that is paid out to an underwater account upon liquidation.

The following is an example of the liquidation factor's role in a Compound III liquidation:

An underwater account has supplied $100 of WBTC as collateral. If the WBTC liquidation factor is `0.9`, the user will receive $90 of the base asset when a liquidator triggers an absorption of their account.

#### Configurator

```solidity
function updateAssetLiquidationFactor(address cometProxy, address asset, uint64 newLiquidationFactor) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `asset`: The address of the underlying asset smart contract.
* `newLiquidationFactor`: The factor as an integer that represents the decimal value scaled up by `10 ^ 18`.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="set-asset-supply-cap">Set Asset Supply Cap</h3></summary>

This function sets the maximum amount of an asset that can be supplied to the protocol. Supply transactions will revert if the total supply would be greater than this number as a result.

The new cap takes effect immediately. Neither Comet nor the asset list needs to be upgraded.

#### Configurator

```solidity
function updateAssetSupplyCap(address cometProxy, address asset, uint128 newSupplyCap) external
```

* `cometProxy`: The address of the Comet proxy to set the configuration for.
* `asset`: The address of the underlying asset smart contract.
* `newSupplyCap`: The amount of the asset as an unsigned integer scaled up by 10 to the "decimals" integer in the asset's contract.
* `RETURN`: No return, reverts on error.

</details>

## Pause Protocol Functionality

Actions can be paused in the event of an unforeseen vulnerability. The general pause stops a whole action for every account. Granular pauses stop only a part of an action, so that the response can be limited to what is at risk. For example, new borrowing can be stopped while lenders can still withdraw.

All of these methods are called on the Comet proxy and take effect immediately, with no upgrade.

| Pause | What it stops | Who can pause | Who can unpause |
| --- | --- | --- | --- |
| [General](#general-pause) | Supply, transfer, withdraw, absorb, or buy, for all accounts and assets | Governor or Pause Guardian | Governor or Pause Guardian |
| [Base asset](#base-asset-pauses) | Base supply, or base withdrawals and transfers by lenders or by borrowers | Governor or Pause Guardian | Governor or Pause Guardian |
| [All collateral](#all-collateral-pauses) | Supply, transfer, or withdrawal of every collateral asset | Governor or Pause Guardian | Governor or Pause Guardian |
| [Single collateral asset](#single-collateral-asset-pauses) | Supply, transfer, or withdrawal of one collateral asset | Governor or Pause Guardian | Governor or Pause Guardian |
| [Collateral deactivation](#collateral-deactivation) | Supply and transfer of one collateral asset, and borrowing by accounts that hold it | Pause Guardian only | Governor only |

The pauses are independent. An action succeeds only if none of the pauses that apply to it are active. For example, unpausing a single collateral asset has no effect while all collateral is paused.

Granular pauses do not stop liquidations. The `absorb` and `buyCollateral` functions can only be paused with `pause`.

Each granular pause function changes one flag and leaves the others as they are. Setting a flag to the value that it already has reverts.

<details markdown="1">
<summary><h3 id="general-pause">General Pause</h3></summary>

This function pauses or unpauses the specified protocol functionality. The only addresses that are allowed to call this function are the Governor and the Pause Guardian.

Each call overwrites all five values. To change only one of them, pass the current value for the other four.

#### Comet

```solidity
function pause(
    bool supplyPaused,
    bool transferPaused,
    bool withdrawPaused,
    bool absorbPaused,
    bool buyPaused
) override external
```

* `supplyPaused`: Enables or disables all accounts' ability to supply assets to the protocol.
* `transferPaused`: Enables or disables all account's ability to transfer assets within the protocol.
* `withdrawPaused`: Enables or disables all account's ability to withdraw assets from the protocol.
* `absorbPaused`: Enables or disables protocol absorptions.
* `buyPaused`: Enables or disables the protocol's ability to sell absorbed collateral.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="base-asset-pauses">Base Asset Pauses</h3></summary>

These functions pause or unpause base asset actions. Withdrawals and transfers have separate pauses for lenders and borrowers. The only addresses that are allowed to call these functions are the Governor and the Pause Guardian.

#### Comet

```solidity
function pauseLendersWithdraw(bool paused) external

function pauseBorrowersWithdraw(bool paused) external

function pauseLendersTransfer(bool paused) external

function pauseBorrowersTransfer(bool paused) external

function pauseBaseSupply(bool paused) external
```

* `paused`: Pass `true` to pause the action, or `false` to unpause it.
* `RETURN`: No return, reverts on error.

| Function | What it stops | Error when paused |
| --- | --- | --- |
| `pauseLendersWithdraw` | Withdrawals that use the account's supplied base balance | `LendersWithdrawPaused` |
| `pauseBorrowersWithdraw` | Withdrawals that leave the account with a borrow balance | `BorrowersWithdrawPaused` |
| `pauseLendersTransfer` | Base transfers that use the sender's supplied base balance | `LendersTransferPaused` |
| `pauseBorrowersTransfer` | Base transfers that leave the sender with a borrow balance | `BorrowersTransferPaused` |
| `pauseBaseSupply` | All base asset supply, **including repayment of borrows** | `BaseSupplyPaused` |

An account has no fixed lender or borrower role. The pauses that apply depend on the account's base balance before and after the action. A single action can be subject to both. In this example, an account has supplied 1,000 USDC:

| Withdrawal | Balance after | Stopped by |
| --- | --- | --- |
| 400 USDC | 600 USDC supplied | `pauseLendersWithdraw` |
| 1,500 USDC | 500 USDC borrowed | `pauseLendersWithdraw` or `pauseBorrowersWithdraw` |

If the account had no supplied balance, only `pauseBorrowersWithdraw` would stop the withdrawal. Transfers follow the same rules. Only the sender's balance is checked, not the recipient's.

While base supply is paused, borrowers cannot repay with `supply`, but interest continues to accrue and accounts can still be liquidated.

</details>

<details markdown="1">
<summary><h3 id="all-collateral-pauses">All Collateral Pauses</h3></summary>

These functions pause or unpause an action for every collateral asset in the market. Base asset actions are not affected. The only addresses that are allowed to call these functions are the Governor and the Pause Guardian.

#### Comet

```solidity
function pauseCollateralSupply(bool paused) external

function pauseCollateralTransfer(bool paused) external

function pauseCollateralWithdraw(bool paused) external
```

* `paused`: Pass `true` to pause the action, or `false` to unpause it.
* `RETURN`: No return, reverts on error.

| Function | What it stops | Error when paused |
| --- | --- | --- |
| `pauseCollateralSupply` | Supply of any collateral asset | `CollateralSupplyPaused` |
| `pauseCollateralTransfer` | Transfer of any collateral asset | `CollateralTransferPaused` |
| `pauseCollateralWithdraw` | Withdrawal of any collateral asset | `CollateralWithdrawPaused` |

</details>

<details markdown="1">
<summary><h3 id="single-collateral-asset-pauses">Single Collateral Asset Pauses</h3></summary>

These functions pause or unpause an action for one collateral asset. The only addresses that are allowed to call these functions are the Governor and the Pause Guardian.

#### Comet

```solidity
function pauseCollateralAssetSupply(uint24 assetIndex, bool paused) external

function pauseCollateralAssetTransfer(uint24 assetIndex, bool paused) external

function pauseCollateralAssetWithdraw(uint24 assetIndex, bool paused) external
```

* `assetIndex`: The index of the collateral asset. This is the `offset` value returned by [`getAssetInfoByAddress`](../helper-functions/#get-asset-info-by-address).
* `paused`: Pass `true` to pause the action, or `false` to unpause it.
* `RETURN`: No return, reverts on error.

| Function | What it stops | Error when paused |
| --- | --- | --- |
| `pauseCollateralAssetSupply` | Supply of the asset | `CollateralAssetSupplyPaused` |
| `pauseCollateralAssetTransfer` | Transfer of the asset | `CollateralAssetTransferPaused` |
| `pauseCollateralAssetWithdraw` | Withdrawal of the asset | `CollateralAssetWithdrawPaused` |

Supply and transfer of a deactivated asset cannot be unpaused with these functions. The asset must be [activated](#collateral-deactivation) instead.

</details>

<details markdown="1">
<summary><h3 id="collateral-deactivation">Collateral Deactivation</h3></summary>

`deactivateCollateral` takes a collateral asset out of use in an emergency, such as a depeg or an exploit of the asset. It can only be called by the Pause Guardian, so it does not need to wait for a governance vote.

Deactivation pauses supply and transfer of the asset. It does not pause withdrawal. The effect on an account depends on its position:

* **Holds the asset with no borrow:** The account can withdraw the asset.
* **Holds the asset with an open borrow:** Borrowing, withdrawing collateral, and transferring revert with `TokenIsDeactivated` when the account's collateral check reaches the asset. The account can repay its borrow, or withdraw its full balance of the asset if its other collateral covers the borrow.
* **Does not hold the asset:** The account is not affected.

Accounts that hold a deactivated asset can still be liquidated. The asset continues to count toward the liquidation threshold according to its liquidation collateral factor.

`activateCollateral` returns a deactivated collateral asset to use. It can only be called by the Governor.

Activation also unpauses supply and transfer of the asset, even if they were paused separately before the asset was deactivated.

#### Comet

```solidity
function deactivateCollateral(uint24 assetIndex) external

function activateCollateral(uint24 assetIndex) external
```

* `assetIndex`: The index of the collateral asset. This is the `offset` value returned by [`getAssetInfoByAddress`](../helper-functions/#get-asset-info-by-address).
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h3 id="pause-status">Pause Status</h3></summary>

<span id="is-supply-paused"></span><span id="is-transfer-paused"></span><span id="is-withdraw-paused"></span><span id="is-absorb-paused"></span><span id="is-buy-paused"></span>

These functions return whether or not each pause is active.

#### Comet

```solidity
function isSupplyPaused() public view returns (bool)

function isTransferPaused() public view returns (bool)

function isWithdrawPaused() public view returns (bool)

function isAbsorbPaused() public view returns (bool)

function isBuyPaused() public view returns (bool)

function isLendersWithdrawPaused() public view returns (bool)

function isBorrowersWithdrawPaused() public view returns (bool)

function isLendersTransferPaused() public view returns (bool)

function isBorrowersTransferPaused() public view returns (bool)

function isBaseSupplyPaused() public view returns (bool)

function isCollateralSupplyPaused() public view returns (bool)

function isCollateralTransferPaused() public view returns (bool)

function isCollateralWithdrawPaused() public view returns (bool)

function isCollateralAssetSupplyPaused(uint24 assetIndex) public view returns (bool)

function isCollateralAssetTransferPaused(uint24 assetIndex) public view returns (bool)

function isCollateralAssetWithdrawPaused(uint24 assetIndex) public view returns (bool)

function isCollateralDeactivated(uint24 assetIndex) public view returns (bool)
```

* `assetIndex`: The index of the collateral asset.
* `RETURN`: A boolean value of whether or not the pause or deactivation is active.

Each function reports only its own flag. To find out if an action is available, also check the broader pauses that apply to it. For example, supply of a collateral asset requires `isSupplyPaused`, `isCollateralSupplyPaused`, and `isCollateralAssetSupplyPaused` to all return `false`.

</details>

<details markdown="1">
<summary><h2 id="erc-20-approve-manager-address">ERC-20 Approve Manager Address</h2></summary>

This function sets the Comet contract's ERC-20 allowance of an asset for a manager address. It can only be called by the Governor.

In the event of a governance attack, an attacker could create a proposal that leverages this function to give themselves permissions to freely transfer all ERC-20 tokens out of the Comet contract.

Hypothetically, the attacker would need to either acquire supreme voting weight or add a malicious step in an otherwise innocuous and popular proposal and the community would fail to detect before approving.

#### Comet

```solidity
function approveThis(address manager, address asset, uint amount) override external
```

* `manager`: The address of a manager account that has its allowance modified.
* `asset`: The address of the asset's smart contract.
* `amount`: The amount of the asset approved for the manager expressed as an integer.
* `RETURN`: No return, reverts on error.

</details>

<details markdown="1">
<summary><h2 id="withdraw-reserves">Withdraw Reserves</h2></summary>

This function allows governance to withdraw base token reserves from the protocol and send them to a specified address. Only the Governor address may call this function.

#### Comet

```solidity
function withdrawReserves(address to, uint amount) external
```

* `to`: The address of the recipient of the base asset tokens.
* `amount`: The amount of the base asset to send scaled up by 10 to the "decimals" integer in the base asset's contract.
* `RETURN`: No return, reverts on error.

</details>
