## Table of Contents

  - [adapters/aave/AaveAssetAdapter](#aaveassetadapter-is-protocoladapter)
  - [adapters/aave/AaveDebtAdapter](#aavedebtadapter-is-protocoladapter)
  - [adapters/aave/AaveTokenAdapter](#aavetokenadapter-is-tokenadapter)
  - [adapters/balancer/BalancerAdapter](#balanceradapter-is-protocoladapter)
  - [adapters/balancer/BalancerTokenAdapter](#balancertokenadapter-is-tokenadapter)
  - [adapters/bancor/BancorAdapter](#bancoradapter-is-protocoladapter)
  - [adapters/bancor/BancorTokenAdapter](#bancortokenadapter-is-tokenadapter)
  - [adapters/compound/CompoundAssetAdapter](#compoundassetadapter-is-protocoladapter)
  - [adapters/compound/CompoundDebtAdapter](#compounddebtadapter-is-protocoladapter)
  - [adapters/compound/CompoundTokenAdapter](#compoundtokenadapter-is-tokenadapter)
  - [adapters/curve/CurveAdapter](#curveadapter-is-protocoladapter)
  - [adapters/curve/CurveTokenAdapter](#curvetokenadapter-is-tokenadapter)
  - [adapters/dmm/DmmAssetAdapter](#dmmassetadapter-is-protocoladapter)
  - [adapters/dmm/DmmTokenAdapter](#dmmtokenadapter-is-tokenadapter)
  - [adapters/dydx/DyDxAssetAdapter](#dydxassetadapter-is-protocoladapter)
  - [adapters/dydx/DyDxDebtAdapter](#dydxdebtadapter-is-protocoladapter)
  - [adapters/idle/IdleAdapter](#idleadapter-is-protocoladapter)
  - [adapters/idle/IearnTokenAdapter](#iearntokenadapter-is-tokenadapter)
  - [adapters/iearn/IearnAdapter](#iearnadapter-is-protocoladapter)
  - [adapters/iearn/IearnTokenAdapter](#iearntokenadapter-is-tokenadapter)
  - [adapters/maker/ChaiAdapter](#chaiadapter-is-protocoladapter)
  - [adapters/maker/DSRAdapter](#dsradapter-is-protocoladapter)
  - [adapters/maker/MCDAssetAdapter](#mcdassetadapter-is-protocoladapter-mkradapter-abstract-contract)
  - [adapters/maker/MCDDebtAdapter](#mcddebtadapter-is-protocoladapter-mkradapter-abstract-contract)
  - [adapters/maker/MKRAdapter (abstract contract)](#mkradapter-abstract-contract)
  - [adapters/pieDAO/PieDAOPieAdapter](#piedaopieadapter-is-protocoladapter)
  - [adapters/pieDAO/PieDAOPieTokenAdapter](#piedaopietokenadapter-is-tokenadapter)
  - [adapters/poolTogether/PoolTogetherAdapter](#pooltogetheradapter-is-protocoladapter)
  - [adapters/poolTogether/PoolTogetherTokenAdapter](#pooltogethertokenadapter-is-tokenadapter)
  - [adapters/synthetix/SynthetixAssetAdapter](#synthetixassetadapter-is-protocoladapter)
  - [adapters/synthetix/SynthetixDebtAdapter](#synthetixdebtadapter-is-protocoladapter)
  - [adapters/tokenSets/TokenSetsAdapter](#tokensetsadapter-is-protocoladapter)
  - [adapters/tokenSets/TokenSetsTokenAdapter](#tokensetstokenadapter-is-tokenadapter)
  - [adapters/uniswap/UniswapV1Adapter](#uniswapv1adapter-is-protocoladapter)
  - [adapters/uniswap/UniswapV1TokenAdapter](#uniswapv1tokenadapter-is-tokenadapter)
  - [adapters/uniswap/UniswapV2Adapter](#uniswapv2adapter-is-protocoladapter)
  - [adapters/uniswap/UniswapV2TokenAdapter](#uniswapv2tokenadapter-is-tokenadapter)
  - [adapters/zrx/ZrxAdapter](#zrxadapter-is-protocoladapter)
  - [adapters/ProtocolAdapter (interface)](#protocoladapter-interface)
  - [adapters/TokenAdapter (interface)](#tokenadapter-interface)

## AaveAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for Aave protocol.

## AaveDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for Aave protocol.

## AaveTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for ATokens.

## BalancerAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for Balancer protocol.

## BalancerTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for Balancer pool tokens.

## BancorAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for Bancor pools. Address of SmartToken should be passed.

## BancorTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for SmartTokens. Works with Converters of version 11 and higher.

## CompoundAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for Compound protocol.

## CompoundDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for Compound protocol.

## CompoundTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for CTokens.

## CurveAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for [curve.fi](https://curve.fi/) protocol.

## CurveTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for Curve pool tokens. Supports only Compound, Y, bUSD, and sUSDC pools.

## DmmAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for DeFi Money Market.
DMM doesn't have a notion of on-chain debt/borrowing (for now).
Therefore, there's no debt-related adapter in here and it was left out on purpose!

## DmmTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for MTokens.

## DyDxAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for dYdX protocol.

## DyDxDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for dYdX protocol.

## IdleAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for [idle.finance](https://idle.finance/) protocol.

## IdleTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for IdleTokens.

## IearnAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for [iearn.finance](https://iearn.finance/) protocol.
Deployed twice for v2 and v3 versions of the protocol.

## IearnTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for YTokens.

## ChaiAdapter is [ProtocolAdapter](#protocoladapter-interface), [MKRAdapter](#mkradapter-abstract-contract)

Adapter for Chai protocol.

## DSRAdapter is [ProtocolAdapter](#protocoladapter-interface), [MKRAdapter](#mkradapter-abstract-contract)

Adapter for Dai Savings Rate protocol.

## MCDAssetAdapter is [ProtocolAdapter](#protocoladapter-interface), [MKRAdapter](#mkradapter-abstract-contract)

Asset adapter for Multi-Collateral Dai vaults.

## MCDDebtAdapter is [ProtocolAdapter](#protocoladapter-interface), [MKRAdapter](#mkradapter-abstract-contract)

Debt adapter for Multi-Collateral Dai vaults.

## MKRAdapter (abstract contract)

Base contract for Maker adapters.
Includes all the required constants and `pure` functions with calculations.

## PieDAOPieAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for PieDAO protocol. Supports BTC++ only.

## PieDAOPieTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Adapter for PieDAO protocol. Supports BTC++ only.

## PoolTogetherAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for PoolTogether protocol. Supports SAI, DAI, and USDC pools.

## PoolTogetherTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for PoolTogether pools.

## SynthetixAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for Synthetix protocol.
Returns SNX collateral (SNX tokens + escrowed rewards), against which synths can be issued.
## SynthetixDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for Synthetix protocol.
Returns sUSD debt to the protocol.

## TokenSetsAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for TokenSets.

## TokenSetsTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for SetTokens.

## UniswapV1Adapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for Uniswap V1 protocol.

## UniswapV1TokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for Uniswap V1 pool tokens.

## UniswapV2Adapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for Uniswap V2 protocol.

## UniswapV2TokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for Uniswap V2 pool tokens (pairs).

## ZrxAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for 0x Staking protocol.

## ProtocolAdapter (interface)

Interface for protocol adapters.
Includes all the functions required to be implemented.
> **NOTE**: Adapters inheriting this interface MUST be stateless.
Only `internal constant` state variables MUST be used.
Only `internal` functions SHOULD be used.

### `view` functions

--- 
```solidity
adapterType() returns (string)
```

MUST return "Asset" or "Debt".

--- 
```solidity
tokenType() returns (string)
```

MUST return token type (default is "ERC20").
Currently supported token types are: "ERC20", "AToken", "Balancer pool token", "CToken", "Curve pool token", "IdleToken", "YToken", "Chai token", "PoolTogether pool", "SetToken", and "Uniswap V1 pool token.

--- 
```solidity
function getBalance(address token, address account) returns (uint256)
```

MUST return amount of the given token locked on the protocol or owed to the protocol by the given account.

## TokenAdapter (interface)

Interface for token adapters.
Includes all the functions required to be implemented.
> **NOTE**: Adapters inheriting this interface MUST be stateless.
Only `internal constant` state variables MUST be used.
Only `internal` functions SHOULD be used.

### `view` functions
--- 
```solidity
function getMetadata(address token) returns (TokenMetadata)
```

MUST return `TokenMetadata` struct with ERC20-style token info.

--- 
```solidity
function getComponents(address token) returns (Component[])
```

MUST return array of `Component` structs with underlying tokens rates for the given token.