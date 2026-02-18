# Storage, Memory, and Data Location in Solidity

## Where Are Structs, Mappings, and Arrays Stored?

### State Variables (Contract Level)

When declared at the contract level, all three are stored in **storage** by default:

```solidity
contract Example {
    // All stored in storage (persistent on blockchain)
    mapping(address => uint256) public balances;
    uint256[] public numbers;
    
    struct User {
        string name;
        uint256 balance;
    }
    User public owner;
}
```

**Storage** is:
- Persistent between function calls and transactions
- Stored on the blockchain (expensive to write, cheap to read)
- Organized in 32-byte slots

### Local Variables (Inside Functions)

- **Arrays and Structs**: You must explicitly specify `memory` or `storage`
- **Mappings**: Can only exist in storage (more on this below)

```solidity
function example() public {
    // Reference to storage (modifies state)
    User storage userRef = owner;
    
    // Copy to memory (temporary, doesn't modify state)
    User memory userCopy = owner;
    
    // Memory array (temporary)
    uint256[] memory tempArray = new uint256[](10);
}
```

---

## How Do They Behave When Executed or Called?

### Storage Behavior

```solidity
function updateStorage() public {
    // Direct modification - writes to blockchain
    balances[msg.sender] = 100;  // ~20,000 gas for new slot
    numbers.push(42);            // Modifies storage array
    
    // Storage reference - changes persist
    User storage user = owner;
    user.balance = 500;  // This DOES modify owner.balance
}
```

### Memory Behavior

```solidity
function useMemory() public view returns (string memory) {
    // Copy from storage to memory
    User memory tempUser = owner;
    tempUser.balance = 999;  // Does NOT affect storage
    
    // Memory only exists during function execution
    return tempUser.name;
}
```

### Key Behavioral Differences

| Aspect | Storage | Memory |
|--------|---------|--------|
| Persistence | Permanent | Function scope only |
| Gas cost (write) | High (~20,000 for new) | Low (~3) |
| Gas cost (read) | ~200 | ~3 |
| Assignment | Creates reference | Creates copy |

---

## Why Don't Mappings Require Memory or Storage Keywords?

This is a crucial distinction that comes down to **how mappings work internally**.

### Mappings Cannot Exist in Memory

```solidity
// This is ILLEGAL - won't compile
function broken() public {
    mapping(address => uint) memory tempMap;  // ERROR!
}
```

### The Technical Reason

Mappings don't actually store their keys—they use a hash-based lookup:

```
storage_slot = keccak256(key . mapping_slot)
```

This means:
1. **No iteration** - You can't enumerate a mapping because keys aren't stored
2. **No size** - A mapping doesn't know how many entries it has
3. **No copying** - You can't copy a mapping because there's nothing to iterate over

Memory requires knowing the size and being able to copy data. Mappings violate both requirements.

### Mappings Are Always Storage References

```solidity
contract MappingBehavior {
    mapping(address => uint256) public balances;
    
    function update() public {
        // No keyword needed - mappings are ALWAYS storage
        balances[msg.sender] = 100;
    }
    
    function passMapping(mapping(address => uint256) storage _map) internal {
        // When passing mappings, you CAN use 'storage' keyword
        // to be explicit, but it's the only option anyway
        _map[msg.sender] = 200;
    }
}
```

### Summary: Why No Keyword Required

| Type | Memory Possible? | Storage Possible? | Keyword Required? |
|------|------------------|-------------------|-------------------|
| Mapping | No | Yes (only option) | No (implicit) |
| Array | Yes | Yes | Yes (ambiguous) |
| Struct | Yes | Yes | Yes (ambiguous) |

Since mappings can *only* be storage, the compiler doesn't need you to specify. Arrays and structs can be either, so you must disambiguate.

---

## Quick Reference: When to Use What

```solidity
contract DataLocations {
    mapping(address => uint256) balances;  // Storage (only option)
    uint256[] numbers;                      // Storage
    
    // Storage reference - modify state
    function modifyState() public {
        uint256[] storage nums = numbers;
        nums.push(1);  // Affects contract state
    }
    
    // Memory copy - temporary work
    function readOnly() public view returns (uint256) {
        uint256[] memory copy = numbers;
        return copy.length;  // Working with copy
    }
    
    // Calldata - read-only, cheapest for external inputs
    function processInput(uint256[] calldata data) external pure returns (uint256) {
        return data[0];
    }
}
```