## Xocolatl System

El "sistema Xocolatl" se refiere al colectivo de contratos inteligentes que permiten la funcionalidad de $XOC como stablecoin. Éstos incluyen el token ERC20, las casas de reserva donde se resguarda el colateral que respalda el $XOC en circulación. El contrato "contador" donde se mantiene registro de todos los balances de los usuarios, y la casa de la moneda donde se permite la acción de acuñado de $XOC. Dicho sistema consiste de los siguientes contratos:

--------------------------

The "Xocolatl system" refers to the collective of smart contracts that enable the functionality of $XOC as a stablecoin. These include the ERC20 token, the reserve houses where the collateral that backs circulating $XOC is kept. The accountant contract where a record of all user balances is kept, and the mint house where the minting of $XOC is allowed. This system consists of the following contracts:
   
contracts/   
├── AccountLiquidator.sol   
├── AssetsAccountant.sol   
├── HouseOfCoin.sol   
├── HouseOfReserve.sol   
├── Xocolatl.sol    
├── abstract   
│   └── OracleHouse.sol   
├── interfaces   
│   ├── IAssetsAccountant.sol   
│   ├── IERC20Extension.sol   
│   ├── IHouseOfCoin.sol   
│   ├── IHouseOfReserve.sol   
│   ├── IOracle.sol   
│   ├── IWETH.sol    
│   ├── chainlink   
│   │   └── IAggregatorV3.sol   
│   └── uma   
│       ├── IAddressWhitelist.sol   
│       ├── IOptimisticOracleV2.sol   
│       ├── IUMAFinder.sol   
│       └── IdentifierWhitelistInterface.sol   
└── utils   
    ├── chainlink   
    │   └── ChainlinkComputedOracle.sol   
    ├── redstone   
    │   └── PriceAware.sol   
    └── uma   
        ├── UMAOracleHelper.sol   
        └── UMAOracleInterfaces.sol   

## Diagram
   
![Xocolatl_system_architecture_](https://github.com/La-DAO/xocolatl-contracts/assets/32775237/d19adce0-fa67-4b87-985d-0bb84bc7c4a7)


