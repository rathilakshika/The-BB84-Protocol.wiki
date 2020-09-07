The process to clean the key from the errors is known as Information Reconciliation and is done through the classical channel. There are several methods of information reconciliation for quantum cryptography. The most employed ones are the Cascade algorithm, the Binary algorithm, the Winnow algorithm, and the Low-Density Parity-Check codes (LDPC). The Cascade and
the Binary algorithms require significantly more interaction leading to a limitation in the security of the protocol. Whereas, using LDPC codes limits the information shared publicly and thus improves the safety of the used protocol. 

Here, we implemented the Low Density Parity Check (LDPC) forward error correction algorithm.

## LDPC Algorithm
LDPC codes are a class of error correcting linear block codes that have a sparse parity check matrix. They admit
representations in terms of matrix or sparse bipartite graphs, known as Tanner graphs, with variable nodes
and check nodes. 

An algorithm based on LDPC, can be outlined as follows :
1) Bob and Alice have an estimate of the QBER for the bits to be reconciled
2) Bob and Alice choose the same appropriate $`M×N`$ Gallager matrix, $`G`$, based on the estimated QBER. Alice sends
Bob an M-bit check sum vector, $`C=GX^T`$ ($`X^T`$ is the transpose of X and the arithmetic is mod 2), and an H-bit hash value, hash(X).
3) Bob computes a check sum vector, $`D=GY^T`$. If $`C \neq D`$, we iteratively apply the LDPC belief propagation 
algorithm to obtain Y’, a new estimate of the corrected Y bits, recomputing $`D’=GY’^T`$ on each iteration, until 
$`C=D’`$ or the maximum iterations have been reached.
4) If $`C \neq D'`$, the error correction has failed; otherwise hash($`Y’`$) is compared to hash($`X`$) to verify, with great
likelihood, that $`X=Y’`$. If $`C \neq D'`$ or if the hash values do not agree, Bob sends Alice a failure message which is to
be followed by whatever failure-handling facilities are at hand; e.g., Alice and Bob can release their bit values for a post-mortem.
5) If no failure has been observed, Bob sends Alice a message indicating success which may also include a count of
the bits in error, i.e. $`|d|`$; this count can be used to update the system’s estimate of the QBER.
![](https://github.com/rathilakshika/The-BB84-Protocol/blob/master/Images/ldpc.png)
<br> *P.C. - Practical Strategies for QKD Key Production*
#### Belief Propagation Algorithm
It is an iterative message passing algorithm. The decoding procedure attempts to converge on a valid codeword by iteratively exchanging probablistic updates between variable and check nodes along the edges of the Tanner graph until the parity-check condition is satisfied or the maximum number of iterations is reached.