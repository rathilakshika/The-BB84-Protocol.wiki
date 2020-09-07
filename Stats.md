We implemented the BB84 Protocol in three different scenarios.
- The ideal case (without Eve and noise)
- The environmental noise case (without Eve)
- The case where Eve and environmental noise both are present

We tested primarily for the key lengths of 50, 648 and 1000. The key lengths are fixed as the standard parity check matrices were  available for these lengths and for lengths higher than these. We couldn't include the higher lengths because of the computational speed. 

The maximum error rate that can be corrected by this implementation is 1%. The actual error rate for the LDPC algorithm is 11%.

###### A Quantum Circuit that is used in the Protocol 

![](https://github.com/rathilakshika/The-BB84-Protocol/blob/master/Images/A_Circuit.png)