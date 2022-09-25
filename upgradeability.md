As described in OpenZeppelin documentation, "Smart contracts in Ethereum are immutable by default. Once you create them there is no way to alter them, effectively acting as an unbreakable contract among participants." However, upgradability can be achieved by circumventing this and making contract systems modular with state carefully planned. Another way, more commonly used is the Proxy-pattern.  

The proxy-pattern leverages on the following:
* Use of the `delegate call` opcode. This means that a contract can call a function logic in another contract while maintaining its context. In other words, the contract uses its own state variables, but uses logic from a separate contract.
* Use of an implementation contract with the desired functionality.
* Maintaining state variable order during updates.  

Upgradeability in a smart contract system has both been described as a feature and a bug. Many security researchers advocate for the minimal use of upgradeability in a smart contract system, because its use increase the surface of attack.  

In the Xocolatl-system only the main ERC20 contract has been made Upgradeable. The chosen pattern was the `proxy`, but using latest `UUPS` contracts from OpenZeppelin. The reasoning behind this decision, is that there may be in the future more functionality that could be integrated. An example of very usefull functionality in which ERC20 has been extended in the past 3 years has been; native flashloan capability, and the use of ERC2616 permits for transfer approvals.  

Xocolatl ERC20 contract should not restrict itself at this time to the available functions, and according to governance it may be desirable to add more functions in the future. 
