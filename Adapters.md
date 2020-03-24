## Table of Contents

  - [AdapterRegistry](#adapterregistry-is-protocolmanager-tokenadaptermanager)
  - [ProtocolManager (abstract contract)](#protocolmanager-is-ownable-abstract-contract)
  - [TokenAdapterManager (abstract contract)](#tokenadaptermanager-is-ownable-abstract-contract)
  - [Ownable](#ownable)
  - [adapters/aave/AaveAssetAdapter](#aaveassetadapter-is-protocoladapter)
  - [adapters/aave/AaveDebtAdapter](#aavedebtadapter-is-protocoladapter)
  - [adapters/aave/AaveTokenAdapter](#aavetokenadapter-is-tokenadapter)
  - [adapters/compound/CompoundAssetAdapter](#compoundassetadapter-is-protocoladapter)
  - [adapters/compound/CompoundDebtAdapter](#compounddebtadapter-is-protocoladapter)
  - [adapters/compound/CompoundTokenAdapter](#compoundtokenadapter-is-tokenadapter)
  - [adapters/curve/CurveAdapter](#curveadapter-is-protocoladapter)
  - [adapters/curve/CurveTokenAdapter](#curvetokenadapter-is-tokenadapter)
  - [adapters/dydx/DyDxAssetAdapter](#dydxassetadapter-is-protocoladapter)
  - [adapters/dydx/DyDxDebtAdapter](#dydxdebtadapter-is-protocoladapter)
  - [adapters/iearn/IearnAssetAdapter](#iearnassetadapter-is-protocoladapter)
  - [adapters/iearn/IearnDebtAdapter](#iearndebtadapter-is-protocoladapter)
  - [adapters/iearn/IearnTokenAdapter](#iearntokenadapter-is-tokenadapter)
  - [adapters/maker/ChaiAdapter](#chaiadapter-is-protocoladapter)
  - [adapters/maker/DSRAdapter](#dsradapter-is-protocoladapter)
  - [adapters/maker/MCDAssetAdapter](#mcdassetadapter-is-protocoladapter-mkradapter-abstract-contract)
  - [adapters/maker/MCDDebtAdapter](#mcddebtadapter-is-protocoladapter-mkradapter-abstract-contract)
  - [adapters/maker/MKRAdapter (abstract contract)](#mkradapter-abstract-contract)
  - [adapters/poolTogether/PoolTogetherAdapter](#pooltogetheradapter-is-protocoladapter)
  - [adapters/poolTogether/PoolTogetherTokenAdapter](#pooltogethertokenadapter-is-tokenadapter)
  - [adapters/synthetix/SynthetixAssetAdapter](#synthetixassetadapter-is-protocoladapter)
  - [adapters/synthetix/SynthetixDebtAdapter](#synthetixdebtadapter-is-protocoladapter)
  - [adapters/uniswap/UniswapV1Adapter](#uniswapv1adapter-is-protocoladapter)
  - [adapters/uniswap/UniswapV1TokenAdapter](#uniswapv1tokenadapter-is-tokenadapter)
  - [adapters/zrx/ZrxAdapter](#zrxadapter-is-protocoladapter)
  - [adapters/ProtocolAdapter (interface)](#protocoladapter-interface)
  - [adapters/TokenAdapter (interface)](#tokenadapter-interface)

## AdapterRegistry is [ProtocolManager](#protocolmanager-is-ownable-abstract-contract), [TokenAdapterManager](#tokenadaptermanager-is-ownable-abstract-contract)

Registry holding array of protocol adapters and checking balances and rates via these adapters.

### `view` functions

#### `getBalances(address account) returns (ProtocolBalance[])`

Iterates over all the supported protocols, their adapters and supported assets and appends balances.

#### `getProtocolBalances(address account, string[] protocolNames) returns (ProtocolBalance[])`

Iterates over the `protocolNames`, their adapters and supported assets and appends balances.

#### `function getAdapterBalances(address account, address[] adapters) public view returns (AdapterBalance[])`

Iterates over `adapters` and their assets and appends balances.

#### `function getFullTokenBalance(string tokenType, address token) external view returns (FullTokenBalance)`

Returns the representation of the token's full share (1e18) in the underlying tokens.
This function will show the real underlying tokens (e.g. cDAI and cUSDC for Curve Compound pool).

#### `getFinalFullTokenBalance(string tokenType, address token) external view returns (FullTokenBalance)`

Returns the representation of the token's full share (1e18) in the underlying tokens.
This function will try to recover the "deepest" underlying tokens (e.g. DAI and USDC for Curve Compound pool).

## ProtocolManager is [Ownable](#ownable) (abstract contract)

Base contract for `AdapterRegistry` contract.
Implements logic connected with `ProtocolName`s, `ProtocolAdapter`s, and their `supportedTokens` management.

### State variables

```
mapping (string => string) internal nextProtocolName;
mapping (string => ProtocolMetadata) internal protocolMetadata;
mapping (string => address[]) internal protocolAdapters;
mapping (address => address[]) internal supportedTokens;
```

### `onlyOwner` functions

#### `addProtocols()`

#### `removeProtocols()`

#### `updateProtocolMetadata()`

Increases protocol version by 1.

#### `addProtocolAdapters()`

Increases protocol version by 1.

#### `removeProtocolAdapters()`

Increases protocol version by 1.

#### `updateProtocolAdapterInfo()`

Increases protocol version by 1.

### `view` functions

#### `function getProtocolNames() public view returns (string[])`

Returns list of protocols' names.

#### `function getProtocolMetadata(string protocolName) public view returns (ProtocolMetadata)`

Returns name, description, websiteURL, iconURL and version of the protocol.

#### `function getProtocolAdapters(string protocolName) public view returns (address[])`

Returns adapters addresses.

#### `function getSupportedTokens(address adapter) public view returns (address[])`

Returns adapter's supported tokens.

#### `isValidProtocol(string protocolName) public view returns (bool)`

Returns `true` if protocol name is listed in the registry and `false` otherwise.

## TokenAdapterManager is [Ownable](#ownable) (abstract contract)

Base contract for `AdapterRegistry` contract.
Implements logic connected with `ProtocolName`s, `ProtocolAdapter`s, and their `supportedTokens` management.

### State variables

```
mapping (string => string) internal nextTokenAdapterName;
mapping (string => address) internal tokenAdapter;
```

### `onlyOwner` functions

#### `addTokenAdapters()`

#### `removeTokenAdapters()`

#### `updateTokenAdapter()`

### `view` functions

#### `getTokenAdapterNames() public view returns (string[])`

Returns list of token adapters' names.

#### `getTokenAdapter(string tokenAdapterName) public view returns (address)`

Returns token adapter address.

#### `isValidTokenAdapter(string tokenAdapterName) public view returns (bool)`

Returns `true` if token adapter name is listed in the registry and `false` otherwise.

## Ownable 

Base contract for `ProtocolManager` and `TokenAdapterManager` contracts.
Implements `Ownable` logic.
Includes `onlyOwner` modifier, `transferOwnership()` function, and public state variable `owner`. 

## AaveAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for Aave protocol.

## AaveDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for Aave protocol.

## AaveTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for ATokens.

## CompoundAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for Compound protocol.

## CompoundDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for Compound protocol.

## CompoundTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for CTokens.

## CurveAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for [curve.fi](https://curve.fi/) protocol.

## CurveTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for Curve pool tokens.

## DyDxAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for dYdX protocol.

## DyDxDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for dYdX protocol.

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

## PoolTogetherAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for PoolTogether protocol. Supports SAI, DAI, and USDC pools.

## PoolTogetherTokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for PoolTogether pools.

## SynthetixAssetAdapter is [ProtocolAdapter](#protocoladapter-interface)

Asset adapter for Synthetix protocol.
Returns amount of SNX tokens locked by minting sUSD tokens.

## SynthetixDebtAdapter is [ProtocolAdapter](#protocoladapter-interface)

Debt adapter for Synthetix protocol.
Returns amount of sUSD tokens that should be burned to unlock SNX tokens.

## UniswapV1Adapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for Uniswap V1 protocol.

## UniswapV1TokenAdapter is [TokenAdapter](#tokenadapter-interface)

Token adapter for Uniswap V1 pool tokens.

## ZrxAdapter is [ProtocolAdapter](#protocoladapter-interface)

Adapter for 0x Staking protocol.

## ProtocolAdapter (interface)

Interface for protocol adapters.
Includes all the functions required to be implemented.
Adapters inheriting this interface MUST be stateless.
Only `internal constant` state variables MUST be used.
Only `internal` functions SHOULD be used.

### Functions

#### `adapterType() external pure returns (string)`

MUST return "Asset" or "Debt".

#### `tokenType() external pure returns (string)`

MUST return token type (default is "ERC20").

#### `function getBalance(address token, address account) external view returns (uint256)`

MUST return amount of the given token locked on the protocol or owed to the protocol by the given account.

## TokenAdapter (interface)

Interface for token adapters.
Includes all the functions required to be implemented.
Adapters inheriting this interface MUST be stateless.
Only `internal constant` state variables MUST be used.
Only `internal` functions SHOULD be used.

### Functions

#### `function getMetadata(address token) external view returns (TokenMetadata)`

MUST return TokenMetadata struct with ERC20-style token info.

#### `function getComponents(address token) external view returns (Component[])`

MUST return array of Component structs with underlying tokens rates for the given token.