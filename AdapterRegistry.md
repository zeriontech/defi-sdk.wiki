## Table of Contents

  - [AdapterRegistry](#adapterregistry-is-protocolmanager-tokenadaptermanager)
  - [ProtocolManager (abstract contract)](#protocolmanager-is-ownable-abstract-contract)
  - [TokenAdapterManager (abstract contract)](#tokenadaptermanager-is-ownable-abstract-contract)
  - [Ownable](#ownable)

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
