https://codehawks.cyfrin.io/c/2024-08-tadle/s/250

# Anyone can approve tokens on the capital pool

**Severity:** Low  
**Status:** Valid  
**Submitted by:** izcoser

## Summary

The capital pool has a method "approve", which gives permission for the TokenManager to spend a token held by it.

The documentation says it can only be called by the Token Manager, but anyone can call the function.

## Vulnerability Details

Anyone can call capitalPool.approve(randomToken). It does not put user funds at risk now, but might in future upgrades.

## Impact

No funds are at risk because although it's a free approval, it only approves a trusted spender. Because it seems to go against the documentation and the protocol rules, I am reporting it as LOW.

## Tools Used

Forge.

## Recommendations

Add the onlyRelatedContracts modifier to the approve function, with TokenManager as the allowed contract.