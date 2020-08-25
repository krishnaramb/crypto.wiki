### Introduction to cryptography
![pointer](pictures/fig0.png)
* **Encryption is the original goal of cryptography.** :broken_heart: The generic setting is shown in Figure 2.1

* **How can Alice and Bob communicate without Eve learning everything?**


* To prevent Eve from understanding the conversation that Alice and Bob are having, **they use encryption as shown in Figure 2.2.**

* Alice and Bob first agree on a secret key **K<sub>e</sub>**. They have to do this via some communication channel that Eve cannot eavesdrop on


![pointer](pictures/general.png)

### Kerckhoffs’ Principle
*  _**An important rule is Kerckhoffs’ principle:**_ **the security of the encryption scheme must depend only on the secrecy of the key K<sub>e</sub>, and not on the secrecy of the algorithm.** :punch: :punch:



### Authentication
![Authentication](pictures/fig1.png)

* Alice and Bob have another problem in Figure 2.1 i.e. **Eve could change the message in some way**

* Consider the point in the process where Bob has just received a message. **Why should Bob believe the message came from Alice?**.  If he doesn’t know who sent the message, **then the message is pretty useless**.


* **To resolve this problem, we introduce authentication**.

* **Like encryption, authentication uses a secret key that Alice and Bob both know**

* We’ll call the authentication key **K<sub>a</sub>** to distinguish it from the encryption key **K<sub>e</sub>**

* Figure 2.4 shows the process of authenticating a message m.

![Authentication](pictures/fig4.png)

* When Alice sends the message **m**, she computes a **message authentication code**, or **MAC**.

* Alice computes the MAC **a** as **a := h(K<sub>a</sub>, m)**, where **h** is the **MAC function** and **K<sub>a</sub>** is the authentication key. Alice now sends both **m** and **a** to Bob.

*  When Bob receives **m** and **a**, he recomputes what **a** should have been, using the key **K<sub>a</sub>,** and checks that the **a** he receives is correct

* If Eve simply replaces **m** with **m<sup>'</sup>**, Bob will still compute **h(K<sub>a</sub>, m<sup>'</sup>)** and compare it to **a**.

* **But a good MAC function will not give the same result for two different messages**, so Bob will recognize that the message is not correct.

* **Even Eve does not know the authentication key, she can record messages and their MACs, and then replay them by sending them to Bob at any later time.**  what is the sol??

* **Eve can still delete messages that Alice sends. She can also repeat old messages or change the message order**

* **Therefore, authentication is almost always combined with a numbering scheme to number the messages sequentially**

* :fire: **Encrypting a message doesn’t stop manipulation of its contents, and authenticating a message doesn’t keep the message secret.** :punch: :punch:


### Public-Key Encryption
* The problem of distributing and managing keys is one of the really difficult parts of cryptography

* If Alice and Bob are part of a group of 20 friends that like to communicate with each other, then each member of the group would have to exchange a total of 19 keys. **What is the total number of the keys that the group has to handle?**

* **Establishing cryptographic keys is an age-old problem, and one important contribution to the solution is _public-key cryptography_**.


* We left Eve out of this diagram; from now on, just assume that all communications are always accessible to an enemy like Eve

* This is the significant idea behind publickey cryptography—**the key to encrypt a message is different from the key to decrypt that message**

![publickey](pictures/fig2.png)

* To set things up, Bob first generates a pair of keys (**S<sub>Bob</sub>**, **P<sub>Bob</sub>**) using a special algorithm.

* The two keys are the **secret key** **S<sub>Bob</sub>** and the **public key** **P<sub>Bob</sub>**.

* Bob  then publishes **P<sub>Bob</sub>** as his public key. This act makes Bob’s public key **P<sub>Bob</sub>** universally accessible to everyone, including both Alice and Eve


* Alice encrypts the message **m** with the public key **P<sub>Bob</sub>** to get the ciphertext **c**, and sends **c** to Bob. Bob uses his secret key **S<sub>Bob</sub>**  and the decryption algorithm to decrypt the message and get the message **m**.

* **D(S<sub>Bob</sub>, E(P<sub>Bob</sub>, m)) = m** must hold for all possible messages **m**

* Not only are the two keys that Alice and Bob use different, but the encryption and decryption algorithms can also be very different

* All public-key encryption schemes depend heavily on mathematics- it should not be possible to compute the secret key form corresponding public key

* This type of encryption is called asymmetric-key encryption, or publickey encryption, as opposed to the symmetric-key encryption or secret-key
encryption.

* **Public-key cryptography makes the problem of distributing keys a lot simpler.**

* Now Bob only has to distribute a single public key that everybody can use. Alice publishes her public key in the same way, and now Alice and Bob can communicate securely


* _**So why do we bother with secret-key encryption if public-key encryption
is so much easier**_  

* **Because public-key encryption is much less efficient, by several orders of magnitude.** :broken_heart: :sparkling_heart: :four_leaf_clover: _Using it for everything is simply too expensive_ :punch:


* **In practical systems that use public-key cryptography, you almost always see
a mixture of public-key and secret-key algorithms.** :cupid::hibiscus:

* **The public-key algorithms are used to establish a secret key, which in turn is used to encrypt the actual data**.:sparkling_heart: _**This combines the flexibility of public-key cryptography with the efficiency of symmetric-key cryptography.**_


### Digital Signatures

* **Digital signatures are the public-key equivalent of message authentication codes** :hibiscus: :four_leaf_clover::broken_heart:
![publickey](pictures/fig5.png)

* _**This time, it is Alice who uses a key generation algorithm to generate a key pair**_ (**S<sub>Alice</sub>**, **P<sub>Alice</sub>**) _**and publishes her public key**_ **P<sub>Alice</sub>**. :fire::boom:


* When she wants to send a signed message **m** to Bob, she computes a signature **s := σ(S<sub>Alice</sub>, m)** and sends **m** and **s** to Bob.

* Bob uses a verification algorithm **v(P<sub>Alice</sub>, m, s)** that _**uses Alice’s public key**_ :cupid: to verify the signature

* _**The signature works just like a MAC, except that Bob can verify it with the public key, whereas the secret key is required to create a new signature**_ :punch::punch:

* **Bob only needs to have _Alice’s public key_ to verify that the message came from Alice.**

* Interestingly enough, anybody else can get Alice’s public key and verify that the message came from Alice. This is why we generally call **s** a digital signature.



### PKI (Public Key infrastructure)
* **Public-key cryptography makes key management simpler, but Alice still as to find Bob’s public key**.

* _**How can she be sure it is Bob’s key, and not somebody else’s?**_ :hibiscus: :four_leaf_clover: Maybe Eve created a key pair and published the key while impersonating Bob

* The general solution is to use a **PKI, or p_ublic key infrastructure_.**

* **The main idea is to have a central authority called the _certificate authority_, or CA.** :revolving_hearts: :sparkling_heart: :cupid:


*  Each user takes his public key to the **CA** and identifies himself to the CA.

*  **The CA then signs the user’s public key using a digital signature.**

* The signed message, or certificate, states: "I, the CA, have verified that public key **P<sub>Bob</sub>** belongs to Bob".

* The certificate will often include an expiration date and other useful information

* Using certificates, it is much easier for Alice to find Bob’s key. We will assume that Alice has the CA’s public key, and has verified that this is the correct key.

* Alice can now retrieve Bob’s key from a database, or Bob can e-mail his key to Alice. **Alice can verify the certificate on the key, using the CA’s public key that she already has**. _**This certificate ensures that she has the correct key to communicate with Bob**_.

* **In a PKI, each participant only has to have the CA certify his public key, and know the CA’s public key so that he can verify the certificates of other participants**. :punch: :punch:

* For practical reasons, **a PKI is often set up with multiple levels of CAs.**

* _**There is a top-level CA, called the root,:punch: which issues certificates on the keys of lower level CAs, which in turn certify the user keys.**_ :hibiscus:

* The system still behaves in the same way, but now Alice has to check two certificates to verify Bob’s key

### Attacks

#### Birthday Attacks:

* **Birthday Paradox:** _If you have 23 people in a room, the chance that two of them will have the same birthday exceeds 50%_

* _**Birthday attack is an attack that depends on the fact that duplicate values, also called collisions, appear much faster than you would expect**_


* Suppose a system for secure financial transactions uses a fresh 64-bit authentication key for each transaction. (For simplicity, we assume that no encryption is used.)

* There are **2<sup>64</sup>** (=18 · 1018, or eighteen billion billion) possible key values, **so this should be quite difficult to break, right?** _**Wrong!**_ :punch: :punch:

* After seeing about **2<sup>32</sup>** (=4 · 109, or four billion) transactions, the attacker can expect that two transactions use the same key

* _**In general, if an element can take on N different values, then you can expect the first collision after choosing about √N random elements**_

* Most of the time we talk about n-bit values. As there are 2<sup>n</sup> possible values, you need almost **√(2<sup>n</sup>) = 2<sup>n/2</sup>** elements in the set before you expect a collision.

* _**We will often talk about this as the 2<sup>n/2</sup> bound, or the birthday bound.**_ :revolving_hearts:
### Exclusive or
* Exclusive or, often called ”XOR”, is a Boolean binary operator that is
true when either the first input or the second input, but not both, are
true. (**different chha bhane true hunchha** :sparkling_heart:).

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
