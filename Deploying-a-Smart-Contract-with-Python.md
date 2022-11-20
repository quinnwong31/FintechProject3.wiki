# Overview
This article documents how to deploy a smart contract through Python after implementing and testing it in Remix.   Remix IDE is useful in terms of implementing and testing smart contracts, but ultimately, you will want to deploy the smart contract to a blockchain.   

There are a few ways to deploy smart contracts to blockchains, including: 

* Using `truffle compile`
* Using Python

In this document, we will go over how to deploy a "Hello World" smart contract using Python.  This consists of the following steps: 

1. The `Hello World` Smart Contract
2. Compiling Smart Contract with Python
3. Copying ABI and Bytecode
4. Deploying Smart Contract with Python
5. Calling Smart Contract from Python

# The `Hello World` Smart Contract
Below is the source code for a simple `Hello World` smart contract: 

```
pragma solidity ^0.5.0;

contract Greeter {
    string public greeting;

    function Greeter() public {
        greeter = "Hello";
    }

    function setGreeting(string _greeting) public {
        greeting = _greeting;
    }

    function greet() view public returns (string) {
        return greeting;
    }
}
```

It contains a getter and setter for the greeting attribute.

# Compiling Smart Contract with Remix
In our example, we compile the smart contract using Remix and then copy the abi and bytecode. These are necessary for deploying the smart contract using our Python code:

You will need to copy and paste the abi and bytecode into your Python code.

# Copying ABI and Bytecode
TBD

# Deploying Smart Contract with Python

# Calling Smart Contract from Python