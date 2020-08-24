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

* Alice and Bob have another problem in Figure 2.1 i.e. **Eve could change the message in some way**

* Consider the point in the process where Bob has just received a message. **Why should Bob believe the message came from Alice?**.  If he doesn’t know who sent the message, **then the message is pretty useless**.


* **To resolve this problem, we introduce authentication**.

* **Like encryption, authentication uses a secret key that Alice and Bob both know**

* We’ll call the authentication key **K<sub>a</sub>** to distinguish it from the encryption key **K<sub>e</sub>**

* Figure 2.4 shows the process of authenticating a message m.

* When Alice sends the message m, she computes a **message authentication code**, or **MAC**.

* Alice computes the MAC `a` as **a := h(K<sub>a</sub>, m)**, where `h` is the **MAC function** and **K<sub>a</sub>** is the
authentication key. Alice now sends both `m` and `a` to Bob.

*  When Bob receives `m` and `a`, he recomputes what `a` should have been, using the key **K<sub>a</sub>,** and checks
that the `a` he receives is correct

* If Eve simply replaces `m` with **m<sup>'</sup>**, Bob will still compute **h(K<sub>a</sub>, m<sup>'</sup>)** and compare it to `a`.

* **But a good MAC function will not give the same result for two different messages**, so Bob will recognize that the message is not correct.

* **Even Eve does not know the authentication key, she can record messages and their MACs, and then replay them by sending them to Bob at any later time.**  what is the sol??

* **Eve can still delete messages that Alice sends. She can also repeat old messages or change the message order**

* **Therefore, authentication is almost always combined with a numbering scheme to number the messages sequentially**

* :fire: **Encrypting a message doesn’t stop manipulation of its contents, and authenticating a message doesn’t keep the message secret.** :punch: :punch:


### Public-Key Encryption
* The problem of distributing and managing keys is one of the really difficult parts of cryptography

* If Alice and Bob are part of a group of 20 friends that like to communicate with each other, then each member of the group would have to exchange a total of 19 keys. **What is the total number of the keys that the group has to handle?**

* **Establishing cryptographic keys is an age-old problem, and one important contribution to the solution is _public-key cryptography_**.

![publickey](pictures/fig2.png)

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
