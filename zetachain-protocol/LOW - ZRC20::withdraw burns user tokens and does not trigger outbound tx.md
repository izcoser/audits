https://cantina.xyz/code/80a33cf0-ad69-4163-a269-d27756aacb5e/findings/729

# Withdraw function burns user's token.

**Severity:** Low  
**Status:** Valid  
**Submitted by:** izcoser

## Description

The ZRC20 token implementation has a withdraw function that burns the user's token and emits an event.

```solidity
function withdraw(bytes memory to, uint256 amount) external override returns (bool) {
    (address gasZRC20, uint256 gasFee) = withdrawGasFee();
    if (!IZRC20(gasZRC20).transferFrom(msg.sender, FUNGIBLE_MODULE_ADDRESS, gasFee)) {
        revert GasFeeTransferFailed();
    }
    _burn(msg.sender, amount);
    emit Withdrawal(msg.sender, to, amount, gasFee, PROTOCOL_FLAT_FEE);
    return true;
}
```

This, however, is not compatible with the v2 protocol design and will not trigger a token withdrawal on a connected chain.

From the sponsor's provided material, such as the overview video and the [Notion notes](https://zetachain.notion.site/Cantina-August-Competition-Docs-666ab33dd9214223b49be99f184d0965), we know that users must interact with the protocol through GatewayZEVM, specifically the functions withdraw, withdrawAndCall and call.

As seen above, there is **NO** valid protocol interaction in calling `ZRC20::withdraw`.

This bug slip through because the ZRC20 contract is mostly a copy of the v1 implementation.

The incompatibility of this function with the protocol v2 is also evident from the fact that the emitted event is:

```solidity
event Withdrawal(address indexed from, bytes to, uint256 value, uint256 gasFee, uint256 protocolFlatFee);
```

and does not contain revert options or calldata, as opposed to the correct event emitted by GatewayZEVM:

```solidity
event Withdrawn(
    address indexed sender,
    uint256 indexed chainId,
    bytes receiver,
    address zrc20,
    uint256 value...
```