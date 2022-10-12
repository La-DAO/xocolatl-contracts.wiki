## Sistema
Se refiere como sistema XOC, al colectivo de contratos que permiten la funcionalidad de $XOC como moneda token ERC20 respaldada por colateral. El sistema consiste de los siguientes contratos:

contracts/  
├── AssetsAccountant.sol  
├── HouseOfCoin.sol  
├── HouseOfReserve.sol  
├── Xocolatl.sol  
├── abstract  
│   └── OracleHouse.sol  
└── utils  
    ├── redstone  
    │   └── PriceAware.sol  
    └── uma  
        ├── UMAOracleHelper.sol  
        └── UMAOracleInterfaces.sol  

## Diagrama
![Xocolatl_system_diagram](https://user-images.githubusercontent.com/32775237/195336191-ff4758cd-be67-4221-a156-64d7c6eee2d0.png)

