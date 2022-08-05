## L2 dss
* [repo](https://github.com/makerdao/xdomain-dss/tree/add-end/src)

### Vat
* [solidity]()
* [cairo]()
* [certora](https://github.com/makerdao/xdomain-dss/blob/fund-eq-of-dai/certora/Vat.spec)

| rule                                 | status |
|--------------------------------------|--------|
| fundamental_equation_of_dai          | todo   |
| fundamental_equation_of_dai_init     | todo   |
| sum_of_art_per_ilk_equals_Art_of_ilk | todo   |
| fallback_revert                      | todo   |
| rely                                 | todo   |
| rely_revert                          | todo   |
| deny                                 | todo   |
| deny_revert                          | todo   |
| init                                 | todo   |
| init_revert                          | todo   |
| file                                 | todo   |
| file_revert                          | todo   |
| file_ilk                             | todo   |
| file_ilk_revert                      | todo   |
| cage                                 | todo   |
| cage_revert                          | todo   |
| ilk_getters                          | todo   |
| urn_getters                          | todo   |
| hope                                 | todo   |
| hope_revert                          | todo   |
| nope                                 | todo   |
| nope_revert                          | todo   |
| slip                                 | todo   |
| slip_revert                          | todo   |
| flux                                 | todo   |
| flux_revert                          | todo   |
| move                                 | todo   |
| move_revert                          | todo   |
| frob                                 | todo   |
| frob_revert                          | todo   |
| fork                                 | todo   |
| fork_revert                          | todo   |
| grab                                 | todo   |
| grab_revert                          | todo   |
| heal                                 | todo   |
| heal_revert                          | todo   |
| suck                                 | todo   |
| suck_revert                          | todo   |
| fold                                 | todo   |
| fold_revert                          | todo   |

### Dai
* [solidity](https://github.com/makerdao/xdomain-dss/blob/certora/src/Dai.sol)
* [cairo](https://github.com/makerdao/starknet-dss/blob/domain/contracts/dai.cairo)
* [certora](https://github.com/makerdao/xdomain/blob/master/packages/optimism-dai-bridge/certora/dai.spec)

| rule                     | status |
|--------------------------|--------|
| rely                     | todo   |
| rely_revert              | todo   |
| deny                     | todo   |
| deny_revert              | todo   |
| transfer                 | todo   |
| transfer_revert          | todo   |
| transferFrom             | todo   |
| transferFrom_revert      | todo   |
| approve                  | todo   |
| approve_revert           | todo   |
| increaseAllowance        | todo   |
| increaseAllowance_revert | todo   |
| decreaseAllowance        | todo   |
| decreaseAllowance_revert | todo   |
| mint                     | todo   |
| mint_revert              | todo   |
| burn                     | todo   |
| burn_revert              | todo   |

### DaiJoin
* [solidity](https://github.com/makerdao/xdomain-dss/blob/add-end/src/DaiJoin.sol)

### Cure
* [solidity](https://github.com/makerdao/xdomain-dss/blob/add-end/src/Cure.sol)

### End
* [solidity](https://github.com/makerdao/xdomain-dss/blob/add-end/src/End.sol)

## L2 Teleport
* repo: [dss-teleport](https://github.com/makerdao/dss-teleport)

### TeleportJoin.sol
* [solidity](https://github.com/makerdao/dss-teleport/blob/routing-v2/src/TeleportJoin.sol)
* [certora](https://github.com/makerdao/dss-teleport/blob/routing-v2/certora/TeleportJoin.spec)
* cairo in progress

| rule                       | status  |
|----------------------------|---------|
| cureCantChangeIfVatCaged   | backlog |
| fallback_revert            | backlog |
| rely                       | backlog |
| rely_revert                | backlog |
| deny                       | backlog |
| deny_revert                | backlog |
| file_address               | backlog |
| file_address_revert        | backlog |
| file_domain_address        | backlog |
| file_domain_address_revert | backlog |
| file_domain_uint256        | backlog |
| file_domain_uint256_revert | backlog |
| requestMint                | backlog |
| requestMint_revert         | backlog |
| mintPending                | backlog |
| mintPending_revert         | backlog |
| settle                     | backlog |
| settle_revert              | backlog |

### TeleportOracleAuth.sol
* [solidity](https://github.com/makerdao/dss-teleport/blob/routing-v2/src/TeleportOracleAuth.sol)
* [certora](https://github.com/makerdao/dss-teleport/blob/routing-v2/certora/TeleportOracleAuth.spec)
* cairo in progress

| rule                 | status  |
|----------------------|---------|
| fallback_revert      | backlog |
| rely                 | backlog |
| rely_revert          | backlog |
| deny                 | backlog |
| deny_revert          | backlog |
| file_uint256         | backlog |
| file_uint256_revert  | backlog |
| addSigners           | backlog |
| addSigners_revert    | backlog |
| removeSigners        | backlog |
| removeSigners_revert | backlog |
| requestMint          | backlog |
| requestMint_revert   | backlog |

### TeleportConstantFee.sol
* [solidity](https://github.com/makerdao/dss-teleport/blob/routing-v2/src/TeleportConstantFee.sol)
* [certora](https://github.com/makerdao/dss-teleport/blob/routing-v2/certora/TeleportConstantFee.spec)

| rule            | status  |
|-----------------|---------|
| fallback_revert | backlog |
| getFee          | backlog |
| getFee_revert   | backlog |

### TeleportRouter.sol
* [solidity](https://github.com/makerdao/dss-teleport/blob/routing-v2/src/TeleportRouter.sol)
* [certora](https://github.com/makerdao/dss-teleport/blob/routing-v2/certora/TeleportRouter.spec)

| rule                       | status  |
|----------------------------|---------|
| fallback_revert            | backlog |
| rely                       | backlog |
| rely_revert                | backlog |
| deny                       | backlog |
| deny_revert                | backlog |
| file_domain_address        | backlog |
| file_domain_address_revert | backlog |
| requestMint                | backlog |
| requestMint_revert         | backlog |
| settle                     | backlog |
| settle_revert              | backlog |

## DssBridge
Design not finalized yet.

* repo: [dss-bridge](https://github.com/makerdao/xdomain/tree/add-dss-support/packages/dss-bridge)

