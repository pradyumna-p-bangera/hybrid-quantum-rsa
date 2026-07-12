# Hybrid Quantum-Classical Cryptographic Architecture: QRNG-Seeded RSA Protocol

An implementation of a hybrid cryptographic framework that mitigates the deterministic vulnerabilities of classical Public Key Infrastructure (PKI) by injecting quantum mechanical principles into key generation and transmission masking using IBM's Qiskit SDK.

## 🔥 Key Features
* **Quantum Seed Injection:** Replaces algorithmic Pseudo-Random Number Generators (PRNGs) with a Hadamard-derived Quantum Random Number Generator (QRNG) yielding an experimental Shannon entropy of $H \approx 0.9906$.
* **Physical-Layer Obfuscation:** Encodes classical RSA ciphertext into quantum basis states and applies a comprehensive Hadamard transformation layer, making intercepted transmission mathematically indistinguishable from random noise ($P \approx 0.5$) under standard basis measurements.
* **Double-Hadamard Integrity:** Zero-loss data restoration using the self-adjoint properties of the Hadamard operator ($H \cdot H = I$).

## 🛠️ Architecture Overview
1. **Entropy Pool:** Qubits are put into equal superposition via Hadamard gates and collapsed via computational basis measurements to create truly non-deterministic primes $p$ and $q$.
2. **Classical RSA Layer:** Standard RSA keys are generated using the quantum seed, and message text is converted via modular exponentiation: $C = M^e \pmod n$.
3. **Quantum Masking:** The ciphertext bits are converted via Basis Encoding into $|0\rangle$ and $|1\rangle$, rotated into the X-basis via $H^{\otimes k}$, and transmitted securely.
4. **Decryption/Unmasking:** The receiver applies the inverse rotation ($H^{\dagger}$) to realign the system to the Z-basis before measurement and standard modular private key decryption.

## 🚀 Getting Started

### Prerequisites
* Python 3.8+
* IBM Qiskit SDK

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/hybrid-quantum-rsa.git](https://github.com/YOUR-USERNAME/hybrid-quantum-rsa.git)
   cd hybrid-quantum-rsa