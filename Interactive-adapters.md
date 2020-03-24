In this section, further plans are described.

## Table of Contents
  - [Planned architecture](#planned-architecture)
  - [Logic](#logic)
  - [TokenSpender](#tokenspender)
  - [interactiveAdapters/InteractiveAdapter (interface)](#interactiveadapter-is-adapter-interface)
  - [Use-cases for Logic contract](#use-cases-for-logic-contract)
    * [Swap cDAI to DSR (Chai)](#swap-cdai-to-dsr-chai)

## Planned architecture

- **InteractiveAdapter** is a special contract for every protocol. Its main purpose is to wrap all the protocol interactions, namely "withdraw" and "deposit". Withdraw is the action when tokens are transferred from the protocol (withdraw deposit, borrow debt, use flash loan). Deposit is the action when tokens are transferred to the protocol (lend tokens, repay debt, return flash loan).
- **Logic** contract is the main contract for all the interactions. It checks signatures, transfers tokens via **TokenSpender**, and interacts with the protocols.
- **TokenSpender** is the contract holding all the tokens' approvals. **Logic** contract calls it after signature verification.

## Logic

0. (optional) Verifies the supplied signature and extracts the address of spender from it.
1. Iterates over array of actions, checks adapter in **AdapterRegistry**, and delegatecalls corresponding InteractiveAdapter with assets, amounts, and additional data as arguments (deposit, or withdraw).
2. Returns all the resulting tokens back to the account.

```javascript
function executeActions(Action[] actions) payable
function executeActions(Action[] actions, Approval[] approvals, bytes signature) payable
```

## TokenSpender

Sends all the assets under the request of Logic contract. Adds all the transferred assets to the list of withdrawable/toBeWithdrawn/resulting tokens.

```javascript
function transferApprovedAssets(Approval[] approvals) external returns (address[])
```

## InteractiveAdapter is [ProtocolAdapter](#Protocoladapter-interface) (interface)

Interface for protocol wrappers.
Includes all the functions required to be implemented.
Should be stateless.
Only `internal constant` state variables may be used.

### Functions

--- 
```solidity
deposit(address, uint256, bytes memory) external payable virtual returns (address[] memory)
```

Deposits assets to the lending/borrow/swap/liquidity.
MUST return addresses of the assets sent back to the `msg.sender`.

--- 
```solidity
withdraw(address, uint256, bytes memory) external payable virtual returns (address[] memory)
```

Withdraws assets from the lending/borrow/liquidity.
MUST return addresses of the assets sent back to the `msg.sender`.