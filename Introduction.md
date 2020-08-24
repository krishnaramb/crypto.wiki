### Introduction to cryptography
![pointer](pictures/fig0.png)
* **Encryption is the original goal of cryptography.** :broken_heart: The generic setting is shown in Figure 2.1

* **How can Alice and Bob communicate without Eve learning everything?**


* To prevent Eve from understanding the conversation that Alice and Bob are having, **they use encryption as shown in Figure 2.2.**

* Alice and Bob first agree on a secret key **K<sub>e</sub>**. They have to do this via some communication channel that Eve cannot eavesdrop on


![pointer](pictures/general.png)

### Kerckhoffs’ Principle
*  **An important rule is Kerckhoffs’ principle:** the
security of the encryption scheme must depend only on the secrecy of the key **K<sub>e</sub>**, and not on the secrecy of the algorithm.


### Authentication
![Authentication](pictures/fig1.png)






### Exclusive or
* Exclusive or, often called ”XOR”, is a Boolean binary operator that is
true when either the first input or the second input, but not both, are
true. (**different chha bhane true hunchha** :sparkling_heart:)

* Another way to think of **XOR** is as something called a ”**programmable
inverter”**: one input bit decides whether to invert the other input bit, or
to just pass it through unchanged.
* The inputs and output here are named as if we’re using **XOR** as an
encryption operation.

![pointer](figures/fig1.PNG)
* On the left, we have the plaintext bit `Pi`. The `i`
is just an index, since we’ll usually deal with more than one such bit.
* On top, we have the key bit `ki`, that decides whether or not to invert
`Pi`.
* On the right, we have the **cipher text bit, `Ci`**, which is the **result of
the XOR operation**.


### properties of XOR
- [x] `0 ^ 0 = 0;` `1 ^ 0 = 1;` `0 ^ 1 = 1;` `1 ^ 1 = 0`
- [x] You can apply XOR in any order: `a ^ (b ^ c) = (a ^ b) ^ c`
- [x] You can flip the operands around: `a ^ b = b ^ a`
- [x] Any bit XOR itself is `0`: `a ^ a = 0`. If `a` is `0`, then it’s `0 ^ 0 = 0`; if `a` is `1`, then it’s `1 ^ 1 = 0`.
- [x] Any bit `XOR` `0` is that bit again: `a ^ 0 = a`. If `a` is `0`, then it’s
`0 ^ 0 = 0;` if `a` is `1`, then it’s `1 ^ 0 = 1`.
- [x] `a ^ b ^ a = b`; **This is what encryption is.**

### Bitwise XOR
