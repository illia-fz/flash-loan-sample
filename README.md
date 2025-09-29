# Flash Loan Sample

This repository contains a simple implementation of a flash loan provider and flash loan user using a Fake USDT ERC20 token. It provides example Solidity contracts and tests demonstrating how flash loans work.

## Contracts

- `IFlashLoanProvider.sol`: Interface for the flash loan provider.
- `IFlashLoanUser.sol`: Interface for the flash loan user.
- `FlashLoanProvider.sol`: Concrete implementation of a flash loan provider. Uses the FakeUSDT ERC20 token to provide an initial balance for testing.
- `FlashLoanUser.sol`: Concrete implementation of a flash loan user.
- `FakeUSDT.sol`: ERC20 token used to provide a balance to the flash loan provider.

## Test

In the `test` folder, you can find a test file (`TestFlashLoan.js`) which shows how the flash loan provider is used by a flash loan user.

## Requirements

- Truffle
- OpenZeppelin Contracts
