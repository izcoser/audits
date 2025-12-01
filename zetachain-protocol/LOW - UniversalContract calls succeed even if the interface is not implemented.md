https://cantina.xyz/code/80a33cf0-ad69-4163-a269-d27756aacb5e/findings/972

# Contracts not implementing UniversalContract interface do not revert

**Severity:** Low  
**Status:** Valid  
**Submitted by:** izcoser

## Description

GatewayZEVM has several functions calling

```solidity
UniversalContract(target).onCrossChainCall(context, zrc20, amount, message);
```

It is expected that `target` will always implement the UniversalContract interface and contain the function:

```solidity
function onCrossChainCall(
        zContext calldata context,
        address zrc20,
        uint256 amount,
        bytes calldata message
    )
        external
```

However, a contract may **not** implement the interface and still succeed in execution, for example:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

/// @dev Does not implement the UniversalContract interface
/// for handling cross-chain calls, but also does not revert.
contract TestBadUniversalContract {
    fallback() external payable { }
}
```

This issue affects GatewayZEVM::execute and both versions of GatewayZEVM::depositAndCall.
Similarly, GatewayZEVM::executeRevert and GatewayZEVM::depositAndRevert may also not implement `onRevert`, resulting in the same problem.

## Proof of Concept

In GatewayZEVM.t.sol, we import our bad universal contract:

`import "./utils/TestBadUniversalContract.sol";`

In `GatewayZEVMOutboundTest::setUp`, we set it up:

`testBadUniversalContract = new TestBadUniversalContract();`

Finally we test a cross chain call to the bad contract:

```solidity
function testExecuteBadUniversalContractDoesNotRevert() public {
        bytes memory message = abi.encode("hello");
        zContext memory context =
            zContext({ origin: abi.encodePacked(address(gateway)), sender: fungibleModule, chainID: 1 });

        vm.prank(fungibleModule);
        gateway.execute(context, address(zrc20), 1, address(testBadUniversalContract), message);
    }
```

```
Ran 1 test for test/GatewayZEVM.t.sol:GatewayZEVMOutboundTest
[PASS] testExecuteBadUniversalContractDoesNotRevert() (gas: 27571)
Suite result: ok. 1 passed; 0 failed; 0 skipped; finished in 1.21s (101.38µs CPU time)
```

## Recommendation

Use ERC 165's `supportsInterface` to verify that any given `target` does indeed support the UniversalContract interface.

If they don't support, we can revert the execution immediately and proceed with a revert outbound tx on the source chain.