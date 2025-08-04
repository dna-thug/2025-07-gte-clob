## Impact

The `internalTransfer()` function in the `AccountManager` contract lacks access control, allowing any external user to arbitrarily transfer funds from any address.

Using this, an attacker can fabricate token transfers from accounts that do not own the tokens or even exist, such as `0x0000000000000000000000000000000000000001`, and credit themselves tokens they did not earn.

## Proof of Concept

A PoC is provided in `test/c4-poc/PoC.t.sol`. It calls `internalTransfer()` to transfer 1000 tokens from a fake address to the attacker.

```solidity
accountManager.internalTransfer(fakeSender, attacker, token, 1000 ether);
