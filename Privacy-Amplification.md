 The communication channels used expose the information exchanged between the parties to the Eavesdropper who is supposed to possess infinite powers. So to reduce this partially leaked information, we perform Privacy Amplification.

Privacy amplification is the art of distilling a highly secret key from a partially secure string by public discussion. To amplify the secrecy, we apply a random hash function. A hash function maps long strings to shorter strings, with the property that the produced output tends to be “well-distributed”. The important criterion for practical hash functions is how much randomness is required for the random seed.

The random hash functions used for this purpose are called extractors. The most widely used among the dual universal hash functions is Toeplitz matrix. Considering that the input of privacy amplification is reconciled key and the output is final secret key, we can obtain the final secret key by multiplication of the Toeplitz matrix and the reconciled key. 

![](https://github.com/rathilakshika/The-BB84-Protocol/blob/master/Images/2020-08-25%20(1).png)
<br> *P.C. - High-speed Privacy Amplification Scheme Using GMP in Quantum Key Distribution*