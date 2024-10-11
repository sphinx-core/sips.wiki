# Overview

This code implements the SPHINCS+ digital signature scheme [NIST standarized](https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf), which is stateless and designed for post-quantum cryptography. The SPHINCS+ signatures are known for their large size, due to the need for security against quantum attacks. To efficiently manage and verify these large signatures, a Merkle tree scheme is integrated.

## Goals

1. Generate and Manage Keys: Create and handle secret and public keys for signing and verification.
2. Sign Messages: Produce signatures for given messages using secret keys.
3. Verify Signatures: Check the validity of signatures using public keys and Merkle tree roots.
4. Handle Large Signatures: Utilize Hash trees to efficiently manage large signatures, ensuring integrity and quick verification.

## Design properties

The nature of **SPHINCS+** digital signature algorithm relies on several cryptographic principles:

### 1. "Statelessnes"
SPHINCS+ is a stateless signature scheme, meaning it does not rely on maintaining any internal state information between signing operations.

* Simplicity: This design simplifies the implementation and reduces potential vulnerabilities associated with state management.
* Efficiency: Since there is no need to retain previous signatures, old signatures can be pruned immediately after use. This capability minimizes storage requirements and ensures that only the necessary information is retained, thereby optimizing performance.

### 2. Hash Tree signature scheme:
We implement **Hash Tree signature scheme** that is a data structure used to efficiently summarize and verify the integrity of large sets of data. In the context of SPHINCS+, they are employed to manage large signatures.

**Benefits**
* Signature Compression: By structuring the signature into a Merkle tree, it is possible to compress the signature into a smaller digest. This compression reduces the amount of data that needs to be stored and transmitted.
* Efficient Verification: The root of the Hash tree serves as a compact representation of the entire signature. This allows for quicker verification processes, as only the Merkle root and a few additional hashes are necessary to confirm the validity of the signature without needing to handle the entire signature.

### 3. Usage Instructions

**Code Example**

The following example demonstrates how to generate keys, sign a message, and verify the signature using the our hash tree scheme.

```bash
package main

import (
	"fmt"
	"log"

	"github.com/kasperdi/SPHINCSPLUS-golang/parameters"
	"github.com/sphinx-core/sphinx-core/src/core/hashtree"
	sign "github.com/sphinx-core/sphinx-core/src/core/sphincs"
	"github.com/syndtr/goleveldb/leveldb"
)

func main() {
	// Initialize parameters for SHAKE256-robust with N = 24
	params := parameters.MakeSphincsPlusSHAKE256192fRobust(false)

	// Open LevelDB
	db, err := leveldb.OpenFile("leaves_db", nil)
	if err != nil {
		log.Fatal("Failed to open LevelDB:", err)
	}
	defer db.Close()

	// Initialize the SphincsManager with the LevelDB instance
	manager := sign.NewSphincsManager(db)

	// Generate keys
	sk, pk := manager.GenerateKeys(params)

	// Serialize the secret key to bytes
	skBytes, err := manager.SerializeSK(sk)
	if err != nil {
		log.Fatal("Failed to serialize SK:", err)
	}
	fmt.Printf("Secret Key (SK): %x\n", skBytes)
	fmt.Printf("Size of Serialized SK: %d bytes\n", len(skBytes))

	// Serialize the public key to bytes
	pkBytes, err := manager.SerializePK(pk)
	if err != nil {
		log.Fatal("Failed to serialize PK:", err)
	}
	fmt.Printf("Public Key (PK): %x\n", pkBytes)
	fmt.Printf("Size of Serialized PK: %d bytes\n", len(pkBytes))

	// Sign a message
	message := []byte("Hello, world!")
	sig, merkleRoot, err := manager.SignMessage(params, message, sk)
	if err != nil {
		log.Fatal("Failed to sign message:", err)
	}

	// Serialize the signature to bytes
	sigBytes, err := manager.SerializeSignature(sig)
	if err != nil {
		log.Fatal("Failed to serialize signature:", err)
	}
	fmt.Printf("Signature: %x\n", sigBytes)
	fmt.Printf("Size of Serialized Signature: %d bytes\n", len(sigBytes))

	// Print Merkle Tree root hash and size
	fmt.Printf("Merkle Tree Root Hash: %x\n", merkleRoot.Hash)
	fmt.Printf("Size of Merkle Tree Root Hash: %d bytes\n", len(merkleRoot.Hash))

	// Save Merkle root hash to a file
	err = hashtree.SaveRootHashToFile(merkleRoot, "merkle_root_hash.bin")
	if err != nil {
		log.Fatal("Failed to save root hash to file:", err)
	}

	// Load Merkle root hash from a file
	loadedHash, err := hashtree.LoadRootHashFromFile("merkle_root_hash.bin")
	if err != nil {
		log.Fatal("Failed to load root hash from file:", err)
	}
	fmt.Printf("Loaded Merkle Tree Root Hash: %x\n", loadedHash)

	// Save leaves to LevelDB
	leaves := [][]byte{sigBytes} // Example usage
	err = hashtree.SaveLeavesToDB(db, leaves)
	if err != nil {
		log.Fatal("Failed to save leaves to DB:", err)
	}

	// Fetch a leaf from LevelDB
	leaf, err := hashtree.FetchLeafFromDB(db, "leaf-0")
	if err != nil {
		log.Fatal("Failed to fetch leaf from DB:", err)
	}
	fmt.Printf("Fetched Leaf: %x\n", leaf)

	// Call generateRandomData to make it used
	randomData, err := hashtree.GenerateRandomData(16)
	if err != nil {
		log.Fatal("Failed to generate random data:", err)
	}
	fmt.Printf("Random Data: %x\n", randomData)

	// Call printRootHash to make it used
	hashtree.PrintRootHash(merkleRoot)

	// Verify the signature and print the original message
	isValid := manager.VerifySignature(params, message, sig, pk, merkleRoot)
	fmt.Printf("Signature valid: %v\n", isValid)
	if isValid {
		fmt.Printf("Original Message: %s\n", message)
	}
}
```

**To use the Hash trees method:**

1. Create a new instance of `SphincsManager` with a LevelDB database.
2. Generate keys using `GenerateKeys`.
3. Sign messages with `SignMessage` to obtain a signature and Merkle root.
4. Verify signatures with `VerifySignature` using the generated signature, public key, and Merkle root.

**Process Overview**
1. Key Generation: A secret key and a corresponding public key are generated using the `GenerateKeys` method.
2. Signing: A message is signed by calling `SignMessage`, which generates a signature and computes the Merkle root.
3. Verification: The signature can be verified using the `VerifySignature` method, which checks the validity against the public key and the Merkle root.
4. Storage: The serialized keys and signatures can be stored in a `LevelDB` database for persistence.

## Using the Hash Trees Method

1. Create a new instance of `SphincsManager` with a LevelDB database.
2. Generate keys using `GenerateKeys`.
3. Sign messages with `SignMessage` to obtain a signature and Merkle root.
4. Verify signatures with `VerifySignature` using the generated signature, public key, and Merkle root.

### Process Overview
1. **Key Generation:** A secret key and a corresponding public key are generated using the `GenerateKeys` method.
2. **Signing:** A message is signed by calling `SignMessage`, which generates a signature and computes the Merkle root.
3. **Verification:** The signature can be verified using the `VerifySignature` method, which checks the validity against the public key and the Merkle root.
4. **Storage:** The serialized keys and signatures can be stored in a LevelDB database for persistence.

## Using the Hash Trees Method

1. Create a new instance of `SphincsManager` with a LevelDB database.
2. Generate keys using `GenerateKeys`.
3. Sign messages with `SignMessage` to obtain a signature and Merkle root.
4. Verify signatures with `VerifySignature` using the generated signature, public key, and Merkle root.

### 1. Process Overview
* **Key Generation:** A secret key and a corresponding public key are generated using the `GenerateKeys` method.
* **Signing:** A message is signed by calling `SignMessage`, which generates a signature and computes the Merkle root.
* **Verification:** The signature can be verified using the `VerifySignature` method, which checks the validity against the public key and the Merkle root.
* **Storage:** The serialized keys and signatures can be stored in a LevelDB database for persistence.

### 2. Notations

* Signature Generation:
Let $m$ be the message to be signed and $sk$ be the secret key. The signature $\sigma$ is generated as:
$$\sigma = \text{Sign}(sk, m)$$

* Verification:
To verify the signature $\sigma$, the public key $pk$ and the message $m$ are used:
$$\text{Valid} = \text{Verify}(pk, m, \sigma)$$

* Merkle Tree:
Let $H$ be a cryptographic hash function. The Merkle tree root $R$ is computed from the leaves $L_i$:
$$R = H(H(L_1), H(L_2), \ldots, H(L_n))$$

### 3. Hash Function Properties
- **Collision Resistance:** It is computationally infeasible to find $x_1 \neq x_2$ such that $H(x_1) = H(x_2)$.
- **Pre-image Resistance:** Given $y$, it is difficult to find $x$ such that $H(x) = y$.

## Conclusion

The SPHINCS+ Go package provides a robust implementation of a post-quantum signature scheme, suitable for applications requiring high security and integrity. By leveraging stateless design, Merkle trees, and cryptographic hash functions, SPHINCS+ ensures secure and efficient signing and verification processes.
