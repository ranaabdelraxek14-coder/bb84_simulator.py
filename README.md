# 🛡️ BB84 Quantum Key Distribution Simulator (Python)

A Python implementation of the BB84 Quantum Key Distribution (QKD) protocol, demonstrating how cryptographic secret keys can be securely exchanged using the principles of quantum mechanics.

---

## 📖 Overview

This project simulates the BB84 protocol—the world's first quantum cryptography protocol, proposed by Charles Bennett and Gilles Brassard in 1984.

The simulation models quantum bits (qubits) sent from a sender (Alice) to a receiver (Bob). It illustrates how measuring quantum states with mismatched measurement bases collapses the quantum state and introduces randomness, enabling both parties to filter and extract a physically guaranteed Final Secret Key.

---

## 🛠️ Code Structure

The simulation consists of 4 core functions:

1. Alice's Generator (generate_alice_bits)
   - Generates a random sequence of classical bits (0 or 1).
   - Randomly selects a measurement basis for each bit:
     * Rectilinear Base (+): Represents vertical/horizontal polarization.
     * Diagonal Base (X): Represents diagonal polarization.

2. Bob's Generator (generate_bob_bases)
   - Randomly selects measurement bases (+ or X) to measure incoming photons without prior knowledge of Alice's choices.

3. Measurement & Physical Process (measure_bob_bits)
   - Matching Bases (Alice Base == Bob Base): Bob measures the original bit with 100% accuracy.
   - Mismatched Bases: The quantum state collapses, resulting in a 50/50 random chance for Bob to measure 0 or 1.

4. Key Sifting (sift_keys)
   - Alice and Bob publicly compare their chosen bases.
   - They keep only the bits where their bases matched, discarding the rest to form the final sifted secret key.

---

## 💻 How to Run

1. Make sure you have Python 3.x installed.
2. Run the script directly:
   python quantum_bb84.py

---

## 📋 Sample Output

Alice's Original Bits : [1, 0, 1, 1, 0, 1, 0, 0, 1, 0]
Alice's Bases         : ['+', 'X', '+', 'X', '+', '+', 'X', '+', 'X', '+']
Bob's Bases           : ['+', '+', '+', 'X', 'X', '+', '+', 'X', 'X', '+']
Bob's Measured Bits   : [1, 1, 1, 1, 1, 1, 0, 0, 1, 0]
--------------------------------------------------
Final Secret Key      : [1, 1, 1, 1, 1, 0]

---

## 🚀 Future Improvements

- Add an Eve (Eavesdropper) Simulation to demonstrate how eavesdropping introduces detectable errors in matched bases.
- Calculate the Bit Error Rate (BER) to trigger an eavesdropping alert.

---

✨ Developed by: Rana  
⚡ Focus: Cybersecurity & Quantum Information Science
# 🛡️ BB84 Quantum Key Distribution Simulator (Python)

A Python implementation of the BB84 Quantum Key Distribution (QKD) protocol, demonstrating how cryptographic secret keys can be securely exchanged using the principles of quantum mechanics.

---

## 📖 Overview

This project simulates the BB84 protocol—the world's first quantum cryptography protocol, proposed by Charles Bennett and Gilles Brassard in 1984.

The simulation models quantum bits (qubits) sent from a sender (Alice) to a receiver (Bob). It illustrates how measuring quantum states with mismatched measurement bases collapses the quantum state and introduces randomness, enabling both parties to filter and extract a physically guaranteed Final Secret Key.

---

## 🛠️ Code Structure

The simulation consists of 4 core functions:

1. Alice's Generator (generate_alice_bits)
   - Generates a random sequence of classical bits (0 or 1).
   - Randomly selects a measurement basis for each bit:
     * Rectilinear Base (+): Represents vertical/horizontal polarization.
     * Diagonal Base (X): Represents diagonal polarization.

2. Bob's Generator (generate_bob_bases)
   - Randomly selects measurement bases (+ or X) to measure incoming photons without prior knowledge of Alice's choices.

3. Measurement & Physical Process (measure_bob_bits)
   - Matching Bases (Alice Base == Bob Base): Bob measures the original bit with 100% accuracy.
   - Mismatched Bases: The quantum state collapses, resulting in a 50/50 random chance for Bob to measure 0 or 1.

4. Key Sifting (sift_keys)
   - Alice and Bob publicly compare their chosen bases.
   - They keep only the bits where their bases matched, discarding the rest to form the final sifted secret key.

---

## 💻 How to Run

1. Make sure you have Python 3.x installed.
2. Run the script directly:
   python quantum_bb84.py

---

## 📋 Sample Output

Alice's Original Bits : [1, 0, 1, 1, 0, 1, 0, 0, 1, 0]
Alice's Bases         : ['+', 'X', '+', 'X', '+', '+', 'X', '+', 'X', '+']
Bob's Bases           : ['+', '+', '+', 'X', 'X', '+', '+', 'X', 'X', '+']
Bob's Measured Bits   : [1, 1, 1, 1, 1, 1, 0, 0, 1, 0]
--------------------------------------------------
Final Secret Key      : [1, 1, 1, 1, 1, 0]

---

## 🚀 Future Improvements

- Add an Eve (Eavesdropper) Simulation to demonstrate how eavesdropping introduces detectable errors in matched bases.
- Calculate the Bit Error Rate (BER) to trigger an eavesdropping alert.

---

✨ Developed by: Rana  
⚡ Focus: Cybersecurity & Quantum Information Science
