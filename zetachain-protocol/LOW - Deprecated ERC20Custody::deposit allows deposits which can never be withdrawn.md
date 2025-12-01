https://cantina.xyz/code/80a33cf0-ad69-4163-a269-d27756aacb5e/findings/694

# Useless and dangerous deprecated function

**Severity:** Low  
**Status:** Valid  
**Submitted by:** izcoser

**Description**

On the EVM contracts section, ERC20Custody::deposit is a deprecated function.

```solidity
function deposit(
        bytes calldata recipient,
        IERC20 asset,
        uint256 amount,
        bytes calldata message
    )
        external
        nonReentrant
        whenNotPaused
    {
        if (!supportsLegacy) revert LegacyMethodsNotSupported();
        if (!whitelisted[address(asset)]) revert NotWhitelisted();
        uint256 oldBalance = asset.balanceOf(address(this));
        asset.safeTransferFrom(msg.sender, address(this), amount);
        // In case if there is a fee on a token transfer, we might not receive a full expected amount
        // and we need to correctly process that, we subtract an old balance from a new balance, which should be an
        // actual received amount.
        emit Deposited(recipient, asset, asset.balanceOf(address(this)) - oldBalance, message);
    }
```

This function allows a user to deposit funds, specifying a destination contract and a message, as well as emitting a "Deposited" event, similarly to GatewayEVM::deposit's.

However, ERC20Custody::deposit:

1. Is **not** compliant to the protocol's v2 design (e.g. has no revert options)
2. Emits an event **not** monitored by the observer set
3. Will **not** trigger any outbound transactions
4. Does **not** allow the user to withdraw back

Essentially, ERC20Custody::deposit is **useless** and will only hurt unsuspecting users who call it, who will have their funds effectively lost to the protocol.

Because this function is so similar to GatewayEVM's correct implementations, while being completely harmful, it is unwise to keep it in the protocol.

**Impact**

Whoever calls this function, likely expecting a cross chain interaction, will lose funds.

**Recommendation**

In contracts/evm/ERC20Custody.sol, remove the deprecated function **ERC20Custody::deposit**.

It serves no purpose to the protocol, cannot do anything but harm and is likely reminiscent from v1.
