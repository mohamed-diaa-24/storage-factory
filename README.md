# 🏭 Storage Factory — Project #2

> **Solidity & Blockchain Smart Contract Development Journey**

---

## 📌 Project Overview

This project demonstrates **3 core Solidity concepts** through 3 interconnected contracts:

| Contract         | Role                                                                 |
| ---------------- | -------------------------------------------------------------------- |
| `SimpleStorage`  | The base contract — stores a favorite number and a list of people    |
| `StorageFactory` | The factory — deploys and manages multiple `SimpleStorage` instances |
| `AddFiveStorage` | The child — inherits `SimpleStorage` and overrides its behavior      |

---

## 📂 File Structure

```
project/
├── SimpleStorage.sol     ← Base contract
├── StorageFactory.sol    ← Factory that deploys contracts
└── AddFiveStorage.sol    ← Inherited contract
```

---

## 🔍 Contract Breakdown

### 1️⃣ SimpleStorage.sol — The Base Contract

**Purpose:** Stores a favorite number, and a list of people mapped to their favorite numbers.

```solidity
contract SimpleStorage {
    uint256 myFavoriteNumber;          // state variable
    struct Person { ... }              // custom data type
    Person[] public listOfPeople;      // dynamic array
    mapping(string => uint256) ...     // name → number lookup
}
```

**Concepts covered:**

- `struct` to define a custom data type
- Dynamic `array` to store a list of people
- `mapping` for fast name-based lookup
- `store`, `retrieve`, and `addPerson` functions
- `virtual` keyword on `store` to allow child contracts to override it

---

### 2️⃣ StorageFactory.sol — The Factory

**Purpose:** Deploys new `SimpleStorage` contracts, stores references to them, and interacts with them.

```solidity
contract StorageFactory {
    SimpleStorage[] public listOfSimpleStorageContracts;

    function createSimpleStorageContract() public { ... }       // deploys a new contract
    function sfStore(index, number) public { ... }              // stores a number in a specific contract
    function sfGet(index) public view returns (uint256) { ... } // retrieves the number
}
```

**Concepts covered:**

- **Contract deploying Contract** — using the `new` keyword
- Storing an array of contract references
- Calling functions on an external contract instance

---

### 3️⃣ AddFiveStorage.sol — The Child Contract

**Purpose:** Inherits `SimpleStorage` but always adds 5 to any number stored.

```solidity
contract AddFiveStorage is SimpleStorage {
    function store(uint256 _favoriteNumber) public override {
        myFavoriteNumber = _favoriteNumber + 5; // always adds 5!
    }
}
```

**Concepts covered:**

- **Inheritance** using the `is` keyword
- **Function overriding** with `override`
- The `virtual` + `override` pattern

---

## 🧠 New Concepts Learned in This Project

```
✅ Structs
✅ Arrays (Static & Dynamic)
✅ Mappings
✅ Memory vs Storage (data locations)
✅ Importing contracts
✅ Deploying contracts from contracts (Factory Pattern)
✅ Interacting with external contracts
✅ Inheritance (is)
✅ Function Overriding (virtual / override)
```

---

## 🚀 How to Run

1. Open [Remix IDE](https://remix.ethereum.org)
2. Upload all 3 files
3. Compile all 3 (start with `SimpleStorage` first)
4. Deploy `StorageFactory`
5. Call `createSimpleStorageContract()` to deploy a new instance
6. Try `sfStore(0, 10)` then `sfGet(0)` — should return `10`
7. Deploy `AddFiveStorage` separately — try `store(10)` then `retrieve()` — should return `15`

---

## 📚 Useful Resources

- [Solidity Docs](https://docs.soliditylang.org)
- [Cyfrin Updraft](https://updraft.cyfrin.io) — the go-to course for smart contract development
- [Remix IDE](https://remix.ethereum.org)
