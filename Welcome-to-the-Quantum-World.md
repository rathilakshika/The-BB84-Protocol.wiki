## **Introduction**
Cryptography is the art of hiding information in a string of bits meaningless to any unauthorized party. To achieve this goal, a message is combined according to an algorithm with some additional secret information which is the key to produce a cryptogram. In the traditional terminology, Alice is the party encrypting and transmitting the message, Bob the one receiving it, and Eve the malevolent eavesdropper. For a crypto-system to be considered secure, it should be impossible to unlock the cryptogram without owning the key.

The modern-day protocols can be broken down by efficient Quantum computers.To resolve this, we have two ways :
- **Quantum Cryptography** - Using Quantum principles for cryptography
- **Post-Quantum Cryptography** - Using Quantum-proof protocols

We are implementing [BB84](https://en.wikipedia.org/wiki/BB84) - the first Quantum Cryptography protocol for Qunatum Key Distribution.It was proposed by Bennett and Brassard in 1984. It is a method for producing a private key to be further used in one-time pad encryption.

## **BB84 Protocol**
The BB84 protocol like any other protocol of quantum cryptography is based on two principal phases: a quantum phase via a one-way physical quantum channel and a public phase using an authenticated two-way classic ideal channel. [Here](https://gitlab.com/ShreyaIlindra/quantum-computing/-/wikis/The-Protocol) are the details steps of the protocol.

![](https://github.com/rathilakshika/The-BB84-Protocol/blob/master/Images/mermaid-diagram-20200825112236.png)


## **Technology Stack** 
- Qiskit - a SDK for creating and manipulating Quantum programs
- IBM Quantum Experience - to simulate on real quantum computers
- Python Libraries


## **Resources**

##### The Protocol
- Quantum Mechanics and Quantum Computation - an edX course by the University of Berkeley
- Quantum Cryptography - an edX course by Caltech University
- Dancing with Qubits - A book by Robert S.Tutor
- [Original Paper](https://researcher.watson.ibm.com/researcher/files/us-bennetc/BB84highest.pdf) on BB84
- Lecture Notes by Univerity of Berkeley
##### LDPC codes 
- Alan Mink and Anastase Nakassis, ”Practical Strategies for QKD Key Production”
- P.Venkateshwari and M.Anbuselvi, ”Decoding performance of binary and non-binary LDPC codes”
- Mario Milicevic et al., ”Key Reconciliation with LDPC Codes for Long-Distance Quantum Cryptography”
##### Privacy Amplification 
- H. F. Chau et al., ”Practical issues in quantum key-distribution post-processing”
##### Eavesdropping 
- John Smolin et al., ”Experimental Quantum Cryptography”