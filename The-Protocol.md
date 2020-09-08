#### What is a Protocol?
It is a system of rules known to and followed by the senders and receivers, that allows us to transmit information from one system to another.

#### The BB84 Protocol
It is one of the widely used QKD protocol that provides a way to share an unconditionally secure key in the presence of an eavesdropper.
![](https://github.com/rathilakshika/The-BB84-Protocol/blob/master/Images/2020-08-25.png)
##### Here is how it Alice and Bob work it out :

-  For a small real-valued parameter h &lt;&lt; 1, and a large integer n &gt; &gt; 1, Alice chooses a string
x = x<sub>1</sub>, ... , x<sub>N</sub> &isin; {0, 1}<sup>N</sup> uniformly at random where N = (4+h)n. She also chooses a
basis string &theta = &theta;<sub>1</sub>, ..., &theta;<sub>N</sub> uniformly at random. She sends to Bob each bit x<sub>j</sub> by encoding
it in a quantum state according to the basis &theta;<sub>j</sub> : H<sup>&theta;<sub>j</sub></sup>|x<sub>j</sub>&rang;.
-  Bob chooses a basis string $`\tilde{\theta} = \tilde{\theta_1}, ..., \tilde{\theta_N}`$ uniformly at random. He measures qubit $`j`$ in
the basis $`\tilde{\theta_j}`$ to obtain outcome $`\tilde{x_j}`$. This gives him a string $`\tilde{x} = \tilde{x_1}, ..., \tilde{x_N}`$.
-  Bob tells Alice over the CAC that he has received and measured all the qubits.
-  Alice and Bob tell each other over the CAC their basis strings $`\theta`$ and $`\tilde{\theta}`$ respectively.
- Alice and Bob discard all rounds $`j`$ in which they didn’t measure in the same basis. Let
$`S = \{j|\theta_j = \tilde{\theta_j}\}`$ denote the indices of the rounds in which they measured in the same
basis. Since Alice and Bob chose $`\theta, \tilde{\theta}`$ at random, for large values of $`n`$, they throw away
roughly $`N/2 \approx 2n`$ bits.
-  Alice picks a random subseta $`T \subseteq S`$ for testing and tells Bob $`T`$ over the CAC. That is,
Alice and Bob test roughly $`|T| \approx N/4 \approx n`$ bits.
-  Alice and Bob announce $`x_T`$ and $`\tilde{x_T}`$ to each other over the CAC, where we denote by $`x_T`$
the substring of $`x`$ corresponding to the indices in the test set $`T`$. They compute the error
rate $`\delta = W/|T|`$, where $`W = |\{ j \in T | x_j \neq \tilde{x_j}\}|`$ is the number of errors when Alice and
Bob did measure in the same basis.
-  If the error rate is larger than a certain threshold $`\delta > \delta_t`$ , Alice and Bob abort the protocol.
Otherwise, they proceed to denote $`x_{remain} = x_{S/T}`$ and $`\tilde{x_{remain}} = \tilde{x_{S/T}}`$ as the remaining bits,
i.e., the bits where Alice and Bob measured in the same basis, but which they did not use
for testing.
-  Alice and Bob perform information reconciliation: Alice sends some error correcting
information C across the classical authenticated channel to Bob, and Bob corrects the
errors in his string $`x_{remain}`$, so that he can obtain $`x_{remain}`$ from the process as well.
-  Alice and Bob perform privacy amplification: Alice picks a random $`r`$, and computes
$`k = Ext(X_{remain}, r)`$. She sends $`r`$ to Bob, who computes $`k = Ext( \tilde{x_{remain}}, r)`$.