# Overview
This article documents how to deploy a smart contract through Python after implementing and testing it in Remix.   Remix IDE is useful in terms of implementing and testing smart contracts, but ultimately, you will want to deploy the smart contract to a blockchain.   

There are a few ways to deploy smart contracts to blockchains, including: 

* Using `truffle compile`
* Using Python

In this document, we will go over how to deploy a "Hello World" smart contract using Python.  This consists of the following steps: 

1. The `Hello World` Smart Contract
2. Compile Smart Contract with Python
3. Copy ABI into Python
4. Copy Bytecode into Python
5. Deploy Smart Contract with Python
6. Call Smart Contract from Python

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

# Compile Smart Contract with Remix
Now that you have the solidity code for the smart contract, we want to either create a new smart contract or upload this one into Remix.  Your Remix IDE should now look something like this: 

<img width="1721" alt="image" src="https://user-images.githubusercontent.com/107500431/202920578-3773577a-b65a-4726-8587-c1eac07b1c04.png">

The next step is to compile the smart contract using Remix.  This will generate the ABI and bytecode that we will need in deploying the smart contract with Python.  To compile the smart contract, do the following: 

1. Click on the `Compile` tab in Remix.
2. Select the `Greeter.sol` contract.
3. Click on the `Compile Greeter.sol` button.  If all is fine with your smart contract, you should now see the following: 

<img width="1721" alt="image" src="https://user-images.githubusercontent.com/107500431/202920757-570b2751-abb8-40ce-af4f-fc01c0664c53.png">

Your smart contract is now compiled.


# Copy ABI into your Python File
Now that your smart contract is compiled, you need to copy the ABI and Bytecode values and put it into your Python code. 

To copy the ABI value, do the following: 
1. Click on the "Compilation Details" button.

<img width="1722" alt="image" src="https://user-images.githubusercontent.com/107500431/202920891-ad477fa4-660c-41f4-b629-507c69b9f950.png">


2. Expand the "WEB3DEPLOY" item.

<img width="498" alt="image" src="https://user-images.githubusercontent.com/107500431/202920922-3e6d7fb5-015f-45fe-9b64-0db24376e417.png">


3. Copy the line that begins with `var greeterContract`.

4. Paste into your Python file.   You should see something like this: 

<img width="1170" alt="image" src="https://user-images.githubusercontent.com/107500431/202920985-7cd6fe20-0cd3-4d13-a8bd-c2f82400f09b.png">

5. Remove the javascript code so that you only have the JSON like so: 

```
[{"constant":false,"inputs":[{"name":"_greeting","type":"string"}],"name":"setGreeting","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"greet","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"greeting","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"}]
```

6. Assign it to a variable in Python: 

```
abi = json.loads('[{"constant":false,"inputs":[{"name":"_greeting","type":"string"}],"name":"setGreeting","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"greet","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"greeting","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"}]');
``` 


# Copy ABI into your Python File
Now that your smart contract is compiled, you need to copy the ABI and Bytecode values and put it into your Python code. 

To copy the bytecode value, do the following: 
1. Click on the "Copy Bytecode" button.  This is located below the "Compilation Details" button.

<img width="311" alt="image" src="https://user-images.githubusercontent.com/107500431/202921279-b08d13c7-4d0d-4547-8acc-fc78eac91c7e.png">

2. Paste into your Python file.   You should see something like this: 

<img width="1447" alt="image" src="https://user-images.githubusercontent.com/107500431/202921330-e94776a3-2fd5-447b-87a8-8bd8bb364e16.png">

3. Copy the value of `object` and paste into `bytecode` variable.   You should see something like this: 

```
<img width="1456" alt="image" src="https://user-images.githubusercontent.com/107500431/202921412-c3c85b89-d8e2-4ece-93c8-991eef1cda47.png">

```

You are now ready to deploy the smart contract.

# Deploying Smart Contract with Python

# Calling Smart Contract from Python