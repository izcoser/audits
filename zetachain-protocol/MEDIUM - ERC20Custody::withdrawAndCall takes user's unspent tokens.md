https://cantina.xyz/code/80a33cf0-ad69-4163-a269-d27756aacb5e/findings/1025

# Users lose unspent tokens in executeWithERC20

**Severity:** Medium  
**Status:** Valid  
**Submitted by:** izcoser

## Description

ERC20Custody::withdrawAndCall transfers tokens to the gateway.
Then, GatewayEVM::executeWithERC20 is initiated.
It gives an allowance of ERC20 tokens to the destination contract and expects it to spend the allowance.

However, if the user does not spend all his tokens, or worse, does not spend anything, the remaining tokens will be transferred back to the asset handler, effectively robbing the user of his assets.

As seen in GatewayEVM.sol, function executeWithERC20:

```solidity
uint256 remainingBalance = IERC20(token).balanceOf(address(this));
        if (remainingBalance > 0) {
            transferToAssetHandler(token, remainingBalance);
        }
```

## Impact

Users will lose unspent tokens which will be gobbled by the protocol.

## Proof of concept

A test demonstrating this issue is already included in the test suite, in ERC20Custody.t.sol::testForwardCallToReceiveERC20PartialThroughCustody.

```solidity
// Verify that the remaining tokens were refunded to the Custody contract
        uint256 balanceAfterCustody = token.balanceOf(address(custody));
        assertEq(balanceAfterCustody, balanceBeforeCustody - amount / 2);
```

It does not make sense to take user funds and "refund" them into Custody.

## Recommendation

Either keep track of a user's unspent tokens, revert the execution if tokens are left unspent, or send them all to the destination contract. Taking user funds does not seem normal or expected.