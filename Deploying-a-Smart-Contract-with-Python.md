# Overview
This article documents how to deploy a smart contract through Python after implementing and testing it in Remix.   Remix IDE is useful in terms of implementing and testing smart contracts, but ultimately you will want to deploy the smart contract in a production environment.  In a production application, end users will not interact with the Remix IDE.  Rather, they will use a user interface that you build specifically for your application's use cases.  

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
7. Piecing it all Together


<br/><br/>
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

<br/><br/>
# Compile Smart Contract with Remix
Now that you have the solidity code for the smart contract, we want to either create a new smart contract or upload this one into Remix.  Your Remix IDE should now look something like this: 

<img width="1721" alt="image" src="https://user-images.githubusercontent.com/107500431/202920578-3773577a-b65a-4726-8587-c1eac07b1c04.png">

The next step is to compile the smart contract using Remix.  This will generate the ABI and bytecode that we will need in deploying the smart contract with Python.  To compile the smart contract, do the following: 

1. Click on the `Compile` tab in Remix.
2. Select the `Greeter.sol` contract.
3. Click on the `Compile Greeter.sol` button.  If all is fine with your smart contract, you should now see the following: 

<img width="1721" alt="image" src="https://user-images.githubusercontent.com/107500431/202920757-570b2751-abb8-40ce-af4f-fc01c0664c53.png">

Your smart contract is now compiled.

<br/><br/>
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

<br/><br/>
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

<br/><br/>
# Deploying Smart Contract with Python
To deploy the smart contract, use the `web3.eth.contract` function.   You should enter something like this in Python: 

```
# Load smart contract 
abi = json.loads('[{"constant":false,"inputs":[{"name":"_greeting","type":"string"}],"name":"setGreeting","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"greet","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"greeting","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"}]');
bytecode = '608060405234801561001057600080fd5b506040805190810160405280600581526020017f48656c6c6f0000000000000000000000000000000000000000000000000000008152506000908051906020019061005c929190610062565b50610107565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f106100a357805160ff19168380011785556100d1565b828001600101855582156100d1579182015b828111156100d05782518255916020019190600101906100b5565b5b5090506100de91906100e2565b5090565b61010491905b808211156101005760008160009055506001016100e8565b5090565b90565b61046f806101166000396000f3fe608060405260043610610057576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff168063a41368621461005c578063cfae321714610124578063ef690cc0146101b4575b600080fd5b34801561006857600080fd5b506101226004803603602081101561007f57600080fd5b810190808035906020019064010000000081111561009c57600080fd5b8201836020820111156100ae57600080fd5b803590602001918460018302840111640100000000831117156100d057600080fd5b91908080601f016020809104026020016040519081016040528093929190818152602001838380828437600081840152601f19601f820116905080830192505050505050509192919290505050610244565b005b34801561013057600080fd5b5061013961025e565b6040518080602001828103825283818151815260200191508051906020019080838360005b8381101561017957808201518184015260208101905061015e565b50505050905090810190601f1680156101a65780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b3480156101c057600080fd5b506101c9610300565b6040518080602001828103825283818151815260200191508051906020019080838360005b838110156102095780820151818401526020810190506101ee565b50505050905090810190601f1680156102365780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b806000908051906020019061025a92919061039e565b5050565b606060008054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156102f65780601f106102cb576101008083540402835291602001916102f6565b820191906000526020600020905b8154815290600101906020018083116102d957829003601f168201915b5050505050905090565b60008054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156103965780601f1061036b57610100808354040283529160200191610396565b820191906000526020600020905b81548152906001019060200180831161037957829003601f168201915b505050505081565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f106103df57805160ff191683800117855561040d565b8280016001018555821561040d579182015b8281111561040c5782518255916020019190600101906103f1565b5b50905061041a919061041e565b5090565b61044091905b8082111561043c576000816000905550600101610424565b5090565b9056fea165627a7a72305820280206cc425ea4191575111dd13cb9ade1ceab18c35ab84ffe67740e06ecab790029'
Greeter = web3.eth.contract(abi=abi, bytecode=bytecode)
```
You can now call the contract's constructor and get a reference to the smart contract: 

```
# Create smart contract
tx_hash = Greeter.constructor().transact()

# Get transaction receipt
tx_receipt = web3.eth.waitForTransactionReceipt(tx_hash)
# print(tx_receipt)

# Get reference to smart contract
contract = web3.eth.contract(
    address=tx_receipt.contractAddress,
    abi=abi
)
```

<br/><br/>
# Calling Smart Contract from Python
Now that you have deployed the smart contract and you have a reference to it, you can call the smart contract's functions.  Here is an example of calling the `greet()` function: 

```
# Call 'greet()' function
print(contract.functions.greet().call())
```
<br/><br/>
# Piecing it all Together
Here is what your entire file should look like: 

```
import json
from web3 import Web3

# Connect to Ganache blockchain
ganache_url = "http://127.0.0.1:7545"
web3 = Web3(Web3.HTTPProvider(ganache_url))
# print(web3.isConnected())

# Set default account for paying gas fees 
web3.eth.defaultAccount = web3.eth.accounts[0]

# Load smart contract 
abi = json.loads('[{"constant":false,"inputs":[{"name":"_greeting","type":"string"}],"name":"setGreeting","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"greet","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"greeting","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"}]');
bytecode = '608060405234801561001057600080fd5b506040805190810160405280600581526020017f48656c6c6f0000000000000000000000000000000000000000000000000000008152506000908051906020019061005c929190610062565b50610107565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f106100a357805160ff19168380011785556100d1565b828001600101855582156100d1579182015b828111156100d05782518255916020019190600101906100b5565b5b5090506100de91906100e2565b5090565b61010491905b808211156101005760008160009055506001016100e8565b5090565b90565b61046f806101166000396000f3fe608060405260043610610057576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff168063a41368621461005c578063cfae321714610124578063ef690cc0146101b4575b600080fd5b34801561006857600080fd5b506101226004803603602081101561007f57600080fd5b810190808035906020019064010000000081111561009c57600080fd5b8201836020820111156100ae57600080fd5b803590602001918460018302840111640100000000831117156100d057600080fd5b91908080601f016020809104026020016040519081016040528093929190818152602001838380828437600081840152601f19601f820116905080830192505050505050509192919290505050610244565b005b34801561013057600080fd5b5061013961025e565b6040518080602001828103825283818151815260200191508051906020019080838360005b8381101561017957808201518184015260208101905061015e565b50505050905090810190601f1680156101a65780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b3480156101c057600080fd5b506101c9610300565b6040518080602001828103825283818151815260200191508051906020019080838360005b838110156102095780820151818401526020810190506101ee565b50505050905090810190601f1680156102365780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b806000908051906020019061025a92919061039e565b5050565b606060008054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156102f65780601f106102cb576101008083540402835291602001916102f6565b820191906000526020600020905b8154815290600101906020018083116102d957829003601f168201915b5050505050905090565b60008054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156103965780601f1061036b57610100808354040283529160200191610396565b820191906000526020600020905b81548152906001019060200180831161037957829003601f168201915b505050505081565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f106103df57805160ff191683800117855561040d565b8280016001018555821561040d579182015b8281111561040c5782518255916020019190600101906103f1565b5b50905061041a919061041e565b5090565b61044091905b8082111561043c576000816000905550600101610424565b5090565b9056fea165627a7a72305820280206cc425ea4191575111dd13cb9ade1ceab18c35ab84ffe67740e06ecab790029'
Greeter = web3.eth.contract(abi=abi, bytecode=bytecode)

# Create smart contract
tx_hash = Greeter.constructor().transact()
print(tx_hash)

# Get transaction receipt
tx_receipt = web3.eth.waitForTransactionReceipt(tx_hash)
print(tx_receipt)

# Get reference to smart contract
contract = web3.eth.contract(
    address=tx_receipt.contractAddress,
    abi=abi
)

# Call 'greet()' function
print(contract.functions.greet().call())
```

You can now execute this through the command line like so:   

```python app.py```

If all goes well, you should see something like this: 

<img width="1608" alt="image" src="https://user-images.githubusercontent.com/107500431/202921976-e148daf6-dddc-4078-becf-627b82104999.png">

We print out the `tx_hash` and `tx_receipt` so that explains the additional lines.  

The output that we are interested in is the result of the `contract.functions.greet().call()` call, which is `Hello`.  This illustrates that we can call the compiled smart contract from our Python code.

