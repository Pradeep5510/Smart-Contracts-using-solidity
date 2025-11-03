# 🎲 Lottery Smart Contract

A simple **Lottery DApp smart contract** built using Solidity.  
This contract allows participants to enter a lottery by sending Ether, and the manager can randomly select a winner who receives the entire balance of the contract.

---

## 🧠 Overview

The **Lottery Contract** demonstrates core smart contract concepts such as:
- `payable` functions
- Ether handling
- Random number generation using on-chain data
- Access control with a contract manager
- Resetting state after each lottery round

---

## ⚙️ Smart Contract Details

### Contract Name
`Lottery.sol`

### Compiler Version
`pragma solidity ^0.8.30;`

### License
`SPDX-License-Identifier: MIT`

---

## 🔍 Functionalities

| Function | Type | Description |
|-----------|------|-------------|
| `receive()` | payable | Accepts Ether (≥ 2 ETH) and registers the sender as a participant. |
| `getBalance()` | view | Returns the contract’s current balance (only accessible by the manager). |
| `random()` | view | Generates a pseudo-random number using block parameters. |
| `selectWinner()` | public | Selects a random winner and transfers the total balance to them (only manager can call). |

---

## 📜 Key Features

- **Minimum Entry Fee:** 2 ETH required to join the lottery.
- **Manager-only Functions:** Only the contract deployer (manager) can:
  - View the total balance.
  - Select the winner.
- **Random Winner Selection:** Uses block properties (`prevrandao`, `timestamp`) and participants list for randomness.
- **Automatic Reset:** After selecting a winner, the participant list resets for the next round.

---

## 💡 Example Flow

1. Users send ≥ 2 ETH to participate.
2. The contract records their addresses in the `participants` array.
3. The manager calls `selectWinner()`.
4. The winner receives all the Ether.
5. The list resets for a new lottery round.

---

## 🧪 How to Test

You can test this contract in **Remix IDE**:

1. Open [Remix](https://remix.ethereum.org/).
2. Paste the contract code into a new file `Lottery.sol`.
3. Compile using **Solidity 0.8.30**.
4. Deploy the contract.
5. Use **Injected Web3** (MetaMask) for sending ETH.
6. Call `selectWinner()` as the manager once at least 3 participants join.

---

## ⚠️ Disclaimer

> This contract is built **for educational purposes only**.  
> Randomness using block properties is **not secure for production**.  
> Do not use with real funds on mainnet.

---

## 🧑‍💻 Author

**Pradeep Pathak**  
Blockchain Developer | Smart Contract Engineer  









# 🎟️ Event Ticketing Smart Contract

A **blockchain-based event management system** built using Solidity.  
This contract allows organizers to create events, sell tickets, and enable ticket transfers securely on-chain.

---

## 🧠 Overview

The **EventContract** demonstrates decentralized event management using Ethereum smart contracts.  
It allows:
- Event creation by organizers
- Ticket purchase using Ether
- On-chain ticket transfer between users

---

## ⚙️ Smart Contract Details

### Contract Name
`eventContract.sol`

### Compiler Version
`pragma solidity ^0.8.30;`

### License
`SPDX-License-Identifier: MIT`

---

## 🔍 Functionalities

| Function | Type | Description |
|-----------|------|-------------|
| `createEvent(string name, uint date, uint price, uint ticketCount)` | external | Organizer creates a new event. |
| `buyTicket(uint id, uint quantity)` | payable | User purchases tickets by paying Ether. |
| `transferTicket(uint id, uint quantity, address to)` | external | Allows users to transfer tickets to another address. |
| `events(uint id)` | public view | Returns event details (organizer, name, date, price, etc.). |
| `tickets(address user, uint id)` | public view | Returns how many tickets a user owns for an event. |

---

## 📜 Key Features

- **Event Creation:** Any address can create an event by specifying:
  - Name
  - Future date
  - Ticket price (in wei)
  - Number of tickets available
- **On-chain Ticket Management:** All tickets are tracked via mappings.
- **Secure Payment System:** Users pay Ether directly to the contract when buying tickets.
- **Ticket Transfers:** Users can transfer tickets between addresses before the event date.
- **Multiple Events:** The contract supports multiple concurrent events with unique IDs.

---

## 💡 Example Flow

1. Organizer calls `createEvent()` with details (date > current timestamp).
2. Users buy tickets using `buyTicket()` and sending Ether equal to `price × quantity`.
3. Tickets are stored in `tickets[msg.sender][eventId]`.
4. Users can transfer tickets to others before the event date.

---

## 🧪 How to Test

You can test this contract in **Remix IDE**:

1. Open [Remix](https://remix.ethereum.org/).
2. Create a new file `eventContract.sol`.
3. Compile using Solidity **0.8.30**.
4. Deploy the contract.
5. Create an event:
   ```solidity
   createEvent("Blockchain Summit", 1738531200, 1 ether, 100)
