Welcome to the sips wiki!
# SphinxHash Documentation

## Overview

The [SpinxHash](https://github.com/sphinx-core/sphinx-core/tree/main/src/core/spxhash) is a custom hash function designed to provide a secure and efficient way to combine multiple hash outputs using structured combinations and prime constants. This documentation explains the structure, methods, and mathematical principles behind the implementation.

## Motivation

[Grover's Algorithm](https://en.wikipedia.org/wiki/Grover%27s_algorithm) provides a quadratic speedup for finding the preimage of hash functions, reducing the complexity of brute-forcing from `O(2^n)` to `O(2^(n/2))`, where `n` is the hash size in bits. This poses a significant threat to classical cryptographic hash functions. By combining two hash functions, the security level is significantly improved, as Grover’s algorithm would need to break both functions simultaneously. This strengthens the overall cryptographic resistance, making it exponentially harder for an adversary to find a collision or preimage using quantum computers.

## Understanding Grover's Algorithm
Grover's Algorithm is a quantum search algorithm that provides a quadratic speedup for searching unsorted databases. In the realm of cryptography, this speedup translates to a reduction in the effective security level of hash functions.


### 1. Key Points

**Hash Collision Resistance:**

For a hash function with an output length of n bits, Grover's algorithm enables an attacker to find a pre-image (an input that hashes to a particular output) or a collision (two different inputs that hash to the same output) in `O(2^(n/2))` time, compared to `O(2^n)` with classical brute-force methods.

For instance, for SHA-256 (which has a 256-bit output), Grover's algorithm can find a pre-image in approximately `O(2^128)` operations.
Security Implications for SphinxHash

### 2. The SphinxHash implementation employs both SHA-256 and SHAKE-256, both of which may be susceptible to attacks leveraging Grover's algorithm. Here's how:

**Independent Hash Functions:**
Since SphinxHash relies on both SHA-256 and SHAKE-256, an attacker would need to break both independently, as both functions are utilized in the hashData function.

**Combined Security Level:**
* **SHA-256:** The effective pre-image resistance decreases from 256 bits to 128 bits due to Grover's algorithm.
* **SHAKE-256:** If configured to produce a 256-bit output, the effective security also drops to 128 bits.

## Summary
The overall security of SphinxHash is determined by the most vulnerable hash function. If an attacker can efficiently target either SHA-256 or SHAKE-256, they can reduce the security of the combined hash to approximately 128 bits.


### 1. Structure

The SphinxHash struct encapsulates the necessary components for hashing:

```bash
type SphinxHash struct {
	bitSize      int               // Specifies the bit size of the hash (128, 256, 384, 512)
	data         []byte            // Holds the input data to be hashed
	cache        map[uint64][]byte // Cache to store previously computed hashes
	cacheKeys    []uint64          // Cache keys for eviction tracking
	mutex        sync.Mutex        // Mutex to protect access to the cache
	maxCacheSize int               // Maximum cache size
}
```

### 2. Prime Constants
Constants used in hash calculations:

```bash
const (
	prime32 = 0x9e3779b9         // Example prime constant for 32-bit hash
	prime64 = 0x9e3779b97f4a7c15 // Example prime constant for 64-bit hash
)
```

### 3. Initialization

To create a new instance of `SphinxHash`, use the `NewSphinxHash` function, specifying the desired bit size and maximum cache size: `func NewSphinxHash(bitSize int, maxCacheSize int) *SphinxHash
`

* Example
```bash
hashFunc := NewSphinxHash(256, 100) // Create a 256-bit hash function with a cache size of 100
```

### 4. Hashing Methods

**Write Method**
* The Write method appends data to the hash:
```bash
func (s *SphinxHash) Write(p []byte) (n int, err error)
```

**Sum Method**
* The Sum method returns the computed hash: 
```bash
func (s *SphinxHash) Sum(b []byte) []byte
```

**Size Method**
* The Size method returns the size of the hash based on the specified bit size: 
```bash
func (s *SphinxHash) Size() int
```

**Block Size**
* The BlockSize method determines the block size based on the current bit size configuration: 
```bash
func (s *SphinxHash) BlockSize() int
```

### 5. Hash Calculation

**hashData Method**
* The hashData method calculates the combined hash of input data using multiple hash functions based on the specified bit size: 

```bash
func (s *SphinxHash) hashData(data []byte) []byte
```

### 6. Sphinx Hash Combination
* The sphinxHash function combines two byte slices using a prime constant: 
```bash
func (s *SphinxHash) sphinxHash(hash1, hash2 []byte, primeConstant uint64) []byte
```

### 7. Combination Formula

For each byte of the input hashes, the following structured combination formula is applied:

> combined = (h₁ ⋅ 3 + h₂ + randomFactor) ⊕ primeConstant

Where:

- **h₁** and **h₂** are the bytes from the two hashes being combined.
- **randomFactor** is a securely generated random `uint64` value.
- **⊕** denotes the XOR operation.

### 8. Hash Retrieval

**GetHash Method**
The GetHash method generates the hash for the given data, utilizing a cache for previously computed results: 
```bash
func (s *SphinxHash) GetHash(data []byte) []byte
```

### 9. Secure Random Generation

**secureRandomUint64 Method**

The `secureRandomUint64` function generates a secure random uint64 value: `func secureRandomUint64() (uint64, error)
`
## Future improvement
We on going to replace **SHA2-256** with **[Lattice-based Hash Function](https://github.com/sphinx-core/sphinx-core/tree/main/src/crypto/Swifftx)** that will combine with **SHA3-SHAKE256** since the world did known that **Lattice** problem can resistant against well known quantum-computing algorithm.

## Conclusion

The SphinxHash function combines multiple hash outputs using structured techniques and prime constants to enhance security. It features caching to optimize performance and provides a flexible interface for hash generation across various bit sizes.

## Acknowledgement
* **C. Kusuma**

### References
[Guarding Against Cryptanalytic Breakthroughs: Combining Multiple Hash Functions](https://crypto.stackexchange.com/questions/270/guarding-against-cryptanalytic-breakthroughs-combining-multiple-hash-functions/328#328)

[Why is XOR the Default Way to Combine Hashes?](https://stackoverflow.com/questions/5889238/why-is-xor-the-default-way-to-combine-hashes)

