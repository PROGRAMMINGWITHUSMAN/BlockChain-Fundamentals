# Blockchain Fundamentals

A collection of learning notes covering the core concepts of blockchain, Bitcoin, and Ethereum. This repository documents the fundamentals studied before moving into Solidity and smart contract development.

## Table of Contents

- [1. Introduction to Blockchain](#1-introduction-to-blockchain)
- [2. Nodes and Block Validation](#2-nodes-and-block-validation)
- [3. Bitcoin Transaction Lifecycle](#3-bitcoin-transaction-lifecycle)
- [4. Bitcoin UTXO Model](#4-bitcoin-utxo-model)
- [5. Types of Bitcoin Nodes](#5-types-of-bitcoin-nodes)
- [6. Miners and Their Role](#6-miners-and-their-role)
- [7. Proof of Work](#7-proof-of-work-pow)
- [8. Bitcoin Block Structure](#8-bitcoin-block-structure)
- [9. Mining Rewards](#9-mining-rewards)
- [10. Bitcoin Confirmations](#10-bitcoin-confirmations)
- [11. Ethereum Accounts](#11-ethereum-accounts)
- [12. Ethereum Gas and Transaction Fees](#12-ethereum-gas-and-transaction-fees)
- [13. Smart Contracts](#13-smart-contracts)

---

## 1. Introduction to Blockchain

A **blockchain** is a decentralized digital ledger that stores transactions in blocks. These blocks are cryptographically linked together, creating a chain of records.

### Key Terms

| Term | Meaning |
|---|---|
| **Block** | A collection of transaction records. |
| **Chain** | The cryptographic connection between blocks. |
| **Node** | A computer participating in the blockchain network. |
| **Decentralization** | A system in which no single central authority controls the entire network. |

### Important Point

Once a block is added and sufficiently confirmed, changing its data becomes extremely difficult.

---

## 2. Nodes and Block Validation

**Nodes** are computers connected to a blockchain network. They maintain blockchain data, validate transactions and blocks, and enforce the network's rules.

- **Full Node:** Stores blockchain data and independently verifies transactions and blocks.
- **Light Node:** Stores limited blockchain data and relies on full nodes for additional information.

### Transaction Validation

Nodes check whether transactions follow the network's rules before accepting them.

### Block Validation

Full nodes independently verify blocks against the blockchain's consensus rules before accepting them.

**Important:** Mining a block does not automatically make it valid. Other nodes independently validate it before accepting it.

---

## 3. Bitcoin Transaction Lifecycle

A Bitcoin transaction generally moves through the following stages:

1. **Wallet:** Creates and digitally signs a transaction.
2. **Broadcast:** Sends the transaction to the Bitcoin network.
3. **Nodes:** Validate the transaction against Bitcoin's rules.
4. **Mempool:** Holds valid, unconfirmed transactions waiting for inclusion in a block.
5. **Miners:** Select transactions and perform Proof of Work.
6. **Block:** A successfully mined block is broadcast to the network.
7. **Confirmation:** The transaction receives its first confirmation when its block is accepted into the blockchain. Each additional block adds another confirmation.

### Transaction Flow

```text
Wallet → Broadcast → Nodes → Mempool → Miner → Block → Confirmations
```

### Mempool vs. Confirmation

- **Mempool:** A waiting area for valid, unconfirmed transactions.
- **Unconfirmed Transaction:** A transaction that has not yet been included in an accepted block.
- **First Confirmation:** Received when the transaction's block is accepted into the blockchain.
- **Additional Confirmations:** Each subsequent block added on top increases the confirmation count.

> **Important:** Being in the mempool does not mean that a transaction is confirmed.

**Confirmation Count:** The number of blocks in the blockchain starting from the block containing the transaction, including that block itself.

---

## 4. Bitcoin UTXO Model

### What is UTXO?

UTXO stands for **Unspent Transaction Output**. It represents Bitcoin received from a previous transaction that has not been spent yet.

Unlike traditional bank accounts, Bitcoin does not maintain a simple account balance. Instead, it tracks unspent transaction outputs.

### Example: Receiving Bitcoin

Suppose Usman receives:

- 1 BTC from Ali.
- 2 BTC from Ahmed.

Usman now has two UTXOs.

**Total balance = 1 BTC + 2 BTC = 3 BTC**

### Spending UTXOs

Suppose Usman wants to send 2 BTC to Bilal:

- **Inputs:** 1 BTC + 2 BTC = 3 BTC.
- **Bilal receives:** 2 BTC.
- **Usman receives:** 1 BTC as change.
- **Transaction fee:** Ignored in this example.

The original UTXOs are consumed, and new transaction outputs are created.

### Important Terminology

| Term | Meaning |
|---|---|
| **UTXO** | An unspent transaction output. |
| **Input** | A reference to a previously created output being spent. |
| **Output** | A newly created transaction output. |
| **Change Output** | Remaining Bitcoin returned to the sender. |
| **Double Spending** | Attempting to spend the same output more than once. |

### Key Points

1. Wallet balance = sum of spendable UTXOs.
2. Spending a UTXO consumes that output.
3. New transactions create new outputs.
4. A UTXO can only be spent once.
5. Transaction fee = total inputs − total outputs.

---

## 5. Types of Bitcoin Nodes

### 1. Full Node

- Maintains the complete blockchain history.
- Independently validates transactions and blocks.
- Enforces Bitcoin consensus rules.
- Does not need to trust another node for consensus validation.

### 2. Light Node (SPV)

- Does not download the complete blockchain.
- Stores limited blockchain information.
- Requests relevant information from full nodes.
- Uses **Simplified Payment Verification (SPV)**.

### 3. Mining Node

- Selects transactions for a candidate block.
- Participates in Proof of Work.
- Broadcasts successfully mined blocks.
- Must follow Bitcoin consensus rules.

### Important Difference

Not every full node is a miner. A full node can validate the network without mining.

---

## 6. Miners and Their Role

Miners play an important role in Bitcoin's consensus mechanism.

### Responsibilities of Miners

1. Select transactions from the mempool.
2. Create a candidate block.
3. Perform Proof of Work (PoW).
4. Broadcast the successfully mined block.

### Why Are Miners Important?

- Help establish transaction ordering.
- Help resolve competing transaction histories.
- Contribute to Bitcoin's consensus mechanism.
- Make rewriting confirmed blockchain history computationally expensive.

### Nodes vs. Miners

| Nodes | Miners |
|---|---|
| Validate transactions. | Select transactions from the mempool. |
| Validate blocks. | Create candidate blocks. |
| Enforce consensus rules. | Perform Proof of Work. |
| Independently decide whether a block follows the rules. | Broadcast a block after finding a valid Proof of Work result. |

A successfully mined block must still pass independent node validation. **Proof of Work and block validation are two different processes.**

---

## 7. Proof of Work (PoW)

**Proof of Work** is a consensus mechanism in which miners perform computational work to find a valid block hash.

### Hashing

- Converts input data into a fixed-length hash.
- Bitcoin uses SHA-256 twice for block hashing.
- Small input changes produce very different hashes.

### Nonce

- A number included in the block header.
- Miners change the nonce to generate different hashes.

### Difficulty Target

- The generated hash must be less than or equal to the network target.
- A lower target means higher mining difficulty.

### Simplified Mining Process

1. Select transactions.
2. Create a candidate block.
3. Change nonce values.
4. Calculate block hashes.
5. Find a hash satisfying the target.
6. Broadcast the mined block.

Other nodes independently validate the block after it is broadcast.

---

## 8. Bitcoin Block Structure

### Previous Block Hash

- The current block's header contains the previous block's hash.
- It cryptographically connects blocks.
- It helps maintain blockchain integrity.

### Transactions

- Contain information about Bitcoin transfers.
- Miners select transactions from the mempool.
- Transactions are stored in a separate section of the block, not as individual fields in the block header.

### Block Header

The Bitcoin block header contains six fields:

1. Version
2. Previous Block Hash
3. Merkle Root
4. Timestamp
5. Difficulty Target (nBits)
6. Nonce

### Merkle Root

A **Merkle Root** is a single hash representing all transactions in a block.

- Every transaction has its own hash.
- Transaction hashes are combined using a Merkle Tree.
- The hashes are repeatedly combined and hashed until one final hash remains.
- This final hash is called the Merkle Root.
- The Merkle Root is stored in the block header.
- Changing a transaction changes its hash, which affects the Merkle Root.

---

## 9. Mining Rewards

A **mining reward** is the reward a successful miner receives for mining a valid block.

### Two Parts of the Mining Reward

1. **Block Subsidy:** Newly created bitcoins given to the miner.
2. **Transaction Fees:** Fees paid by users for their transactions.

### Coinbase Transaction

The **coinbase transaction** is the first transaction in a Bitcoin block. It allows the miner to claim the block subsidy and the transaction fees included in that block.

### Bitcoin Halving

The block subsidy is reduced by 50% after every **210,000 blocks**.

---

## 10. Bitcoin Confirmations

A **confirmation** is counted when a transaction is included in a block and additional blocks are added after it.

- **1 confirmation:** The transaction is included in a block.
- **2 confirmations:** One additional block has been added after the transaction's block.
- **3 confirmations:** Two additional blocks have been added after the transaction's block.
- **6 confirmations:** Five additional blocks have been added after the transaction's block.

### Why Do Confirmations Matter?

- More confirmations increase confidence in a transaction's finality.
- More confirmations make reversing a transaction increasingly difficult.
- Six confirmations are commonly considered strong confirmation for Bitcoin transactions, although the appropriate number can depend on the situation.

---

## 11. Ethereum Accounts

Ethereum has two main account types:

### 1. Externally Owned Account (EOA)

- Controlled by a private key.
- Can initiate transactions.
- Commonly represented by a user's wallet.

### 2. Contract Account

- Associated with deployed smart contract code.
- Executes code when triggered by a transaction or another contract call.

### Key Points

1. Ethereum has two account types: EOA and Contract Account.
2. An EOA is controlled by a private key.
3. An EOA can initiate transactions.
4. A Contract Account contains deployed smart contract code.
5. A Contract Account executes code when triggered.
6. Both account types have unique Ethereum addresses.
7. Both account types can hold ETH.

### EOA vs. Contract Account

| EOA | Contract Account |
|---|---|
| Controlled by a private key. | Controlled by its contract code and rules. |
| Can initiate transactions. | Executes code when called or triggered. |
| Commonly a user wallet. | Represents a deployed smart contract. |

---

## 12. Ethereum Gas and Transaction Fees

### 1. Gas

- Gas measures the computational work required to perform operations on Ethereum.
- Gas is not a currency.
- A simple transaction usually consumes less gas.
- Complex smart contract operations usually consume more gas.

### 2. Gas Fee

A **gas fee** is the amount paid for executing a transaction.

**Formula:**

```text
Gas Fee = Gas Used × Effective Gas Price
```

### 3. Gas Limit

The maximum amount of gas a user allows a transaction to consume.

### 4. Gas Used

The amount of gas actually consumed while executing a transaction.

**Example:**

- Gas Limit = 100,000
- Gas Used = 30,000
- Unused Gas = 70,000

Unused gas is not charged as gas used.

### 5. Gas Price

The price paid per unit of gas. Ethereum commonly expresses gas prices in **Gwei**.

```text
1 Gwei = 0.000000001 ETH
```

### 6. Base Fee

- The protocol-determined fee per unit of gas.
- The base fee is burned, removing that ETH from circulation.

### 7. Priority Fee

- An additional tip for the validator.
- Helps give a transaction priority for inclusion.

### 8. EIP-1559

EIP-1559 introduced Ethereum's fee mechanism using a base fee and an optional priority fee. Users can also specify a maximum fee they are willing to pay per unit of gas.

### 9. Max Fee

The maximum amount per unit of gas that a user is willing to pay. The actual effective gas price does not necessarily equal the max fee.

### 10. Effective Gas Price

The effective gas price is limited by the user's max fee and is based on the base fee plus the priority fee.

```text
Effective Gas Price = min(Max Fee, Base Fee + Priority Fee)
```

The max fee must be high enough to cover the base fee; otherwise, the transaction cannot be included under those fee settings.

---

## 13. Smart Contracts

### What is a Smart Contract?

A **smart contract** is a program or code deployed on a blockchain. It contains predefined rules and conditions and executes its programmed logic when triggered. Ethereum smart contracts are commonly written in Solidity.

### Example: Voting Application

- Each registered person can vote only once.
- A vote is recorded on the blockchain.
- An attempt to vote again can be rejected by the contract's rules.

### Smart Contract Development Workflow

1. **Write Code:** Write the contract in Solidity.
2. **Compile:** Compile the source code into bytecode.
3. **Deploy:** Deploy the contract to the Ethereum blockchain.
4. **Contract Account:** The deployed contract has an associated account and address.
5. **Execute:** Users call the contract's functions.

```text
Solidity Code → Compile → Deploy → Contract Account → Execute
```

### Smart Contract Gas

- State-changing smart contract operations consume gas.
- Gas measures computational work.
- Successful state-changing transactions require a gas fee.
- Failed transactions can also consume gas because computation was performed before the failure.

### Read vs. Write Operations

| Operation | Transaction Fee? |
|---|---|
| Reading a balance through a `view` function using an ordinary off-chain call | No on-chain transaction fee |
| Submitting a vote | Yes, when sent as an on-chain transaction |
| Updating stored contract data | Yes, when sent as an on-chain transaction |

`view` and `pure` functions normally do not require an on-chain transaction fee when called off-chain. Calling them as part of an on-chain transaction can still consume gas.

### Smart Contract Immutability

**Immutability** means that deployed contract code normally cannot be directly modified or replaced at its deployed address.

- Deployed code is generally immutable.
- A normal deployment does not allow the source code to be directly edited on-chain.
- Upgradeable designs, such as the **Upgradeable Proxy Pattern**, can allow the implementation logic to be changed through a separate upgrade mechanism.

### Smart Contract Code vs. Data

- **Code:** The instructions and rules written in Solidity.
- **Data:** The information stored by the smart contract on the blockchain.
- **State:** The contract's currently stored data.

Example:

```solidity
uint public totalVotes = 0;

function vote() public {
    totalVotes++;
}
```

| Element | Meaning |
|---|---|
| `vote()` | Code / function |
| `totalVotes` | Data / state variable |
| `totalVotes++` | Instruction that updates the data |

**Important:** Contract code can remain unchanged while the data stored by the contract is updated.

### Important Keywords

| Keyword | Meaning |
|---|---|
| **Smart Contract** | A program deployed on a blockchain. |
| **Solidity** | A programming language commonly used for Ethereum smart contracts. |
| **Deploy** | Publish a smart contract to a blockchain. |
| **Execute** | Run the contract's programmed instructions. |
| **Immutability** | The property that deployed code normally cannot be directly changed. |
| **Contract Account** | An Ethereum account associated with deployed smart contract code. |
| **Gas** | A measurement of computational work on Ethereum. |
| **State** | The data currently stored by a contract. |

---

## Summary

These notes cover the foundational concepts of blockchain technology, Bitcoin's transaction and mining model, and Ethereum's accounts, gas mechanism, and smart contracts. They provide the conceptual foundation for further study of Solidity and smart contract development.

---

*Learning notes compiled for the Blockchain Fundamentals assignment.*
