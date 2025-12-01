https://codehawks.cyfrin.io/c/2024-08-tadle/s/579

# User will lose rewards from rebasing tokens

**Severity:** Medium  
**Status:** Valid  
**Submitted by:** izcoser

## Summary

When users deposit a rebasing token to the capital pool, their balances are stored in a userTokenBalanceMap which will not accrue the daily rewards of tokens like stETH and AMPL.

## Vulnerability Details

Suppose a user deposits an offer with a collateral of 1 stETH. The offer stays open for two months, but there are no takers and the owner closes the offer and withdraws his stETH. The withdrawn amount will have missed 2 months of staking rewards.

The staking rewards will still be available inside the capital pool, but they won't reflect on the user's claimable balance.

I am aware that Tadle works with a whitelist, however because tokens such as wstETH are so present in financial contracts, the administrator might mistakenly whitelist it when despite his code not supporting rebases.

## Impact

Users will lose money on this, funds are directly at risk.

## Tools Used

n/a

## Recommendations

Either implement a function to be run daily reflecting token accruals to claimable balances and collaterals of offerings, or explicitly do not support them.