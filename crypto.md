## Table of content:
* [Introduction to crypto](#introduction-to-crypto)
* [secure socket layer (SSL) /TLS](#secure-socket-layer-ssl-tls)
* [symmetric encryption technique](#symmetric-encryption-technique)
* [Symmetric key ( one time key and many time key)](#symmetric-key--one-time-key-and-many-time-key)
* [Digital signature](#digital-signature)
* [Anonymous communication](#anonymous-communication)
* [Election](#election)
* [crypto magic](#crypto-magic)
* [zero knowledge (proof of knowledge)](#zero-knowledge-proof-of-knowledge)
* [History of criptography (all badly broken)](#history-of-criptography-all-badly-broken)
* [symmetric ciphers](#symmetric-ciphers)
### Introduction to crypto
* web traffic are protected using **https(SSL/TLS)**  => no eavesdropping and no tampering

#### secure socket layer (SSL) /TLS
  1. handshake --> establish a shared secret key using public-key encryption
  2. transmit data using the shared secret key

### symmetric encryption technique
![eqn1](crypto_figs/fig1.PNG)
* two parties alice and bob shared a screat key k
* **E**, **D**: cipher  `c = E(k,m)`    &   `D(k,c) = m`
* the algorithm **E** & **D** are publicly known (attacker also knows about it)  **and only thing that is kept secret is the public key `k`**
* **only use algo that is public and never use proprietary ciphers**
* We require that decryption “undoes” encryption; that is, **the cipher must satisfy the following
correctness property:** for all keys `k` and all messages `m`, we have `D(k, E(k, m) ) = m`
* To be slightly more formal, let us assume that K is the set of all keys (**the key space**), M is the
set of all messages (**the message space**), and that C is the set of all ciphertexts (**the ciphertext
space**). With this notation, we can write:
![eqn1](crypto_figs/eqn1.gif)


#### Symmetric key ( one time key and many time key)
* **one time padding:** single use key-> every key is used to encrypt only one message
* **many time padding:** same key is used to encrypt multiple messages

#### Digital signature
* **How analog signature is different from digital signature??**
* **In physical world you write the same signature all the time in all the docs**
* In digital world, this can't simply work. **So in digital world, its not possible to have the same signature for all docs that I want to sign**. Attacker can simply copy-paste the digital signature and use it.
* Just to give you a hint, **by making digital signature be a function of the content being signed**:sparkling_heart:. so the attacker can't simply copy the signature of one doc to anther because the content doesn't match

#### Anonymous communication
*  eg. **mix net (_uses a sequence of proxies_)**
* anonymous digital cash

#### Election
* election center
* secure multi-party computation

#### crypto magic
* privately outsourcing computation


#### zero knowledge (proof of knowledge)
* `N = p.q` ( where `p` and `q` are large prime numbers)
* if you are given `N` (product of two large prime nos, it will be difficult to find those `p` and `q`)
* **alice can send `N` to bob. and alice proofs bob that she knows the factor of `N` without actually telling it to bob** :fire::broken_heart::four_leaf_clover:


#### History of criptography (all badly broken)
##### symmetric ciphers
  - [x] **caesar cipher** ( no key) -> its fixed substitution. i.e shift by 3
  - [x] **substitution cipher**
  - [x] what is the size of key space in the substitution cipher assuming 26 letters.  |k| = 26! ~ 2^88

* **How to break the substitution cipher?** :punch:
  - use the frequency of letter .eg. e->12.7%, t->9.6%  a-> 8.1% etc and,
  - use frequency of pairs of letters
* **vigener cipher**


### One time padding:
* A one-time pad is a Shannon cipher **ε = (E,D)** ![eqn2](crypto_figs/eqn2.gif), **where the keys, messages, and ciphertexts are bit strings of the same length**:fire::sparkling_heart:; that is , **ε** ![eqn3](crypto_figs/eqn3.gif) is defined over **(K,M, C)**, where **K := M := C := {0,1}<sup>L</sup>** ![eqn4](crypto_figs/eqn4.gif) for some fixed parameter L.
* For a key **k ∈ {0,1}<sup>L</sup>** ![eqn5](crypto_figs/eqn5.gif) and a message **m ∈ {0,1}<sup>L</sup>** ![eqn6](crypto_figs/eqn6.gif) the encryption function is defined as **E(k,m) := k ⊕ m** ![eqn7](crypto_figs/eqn7.gif)
* For a key **k ∈ {0,1}<sup>L</sup>** ![eqn5](crypto_figs/eqn5.gif)and ciphertext **c ∈ {0,1}<sup>L</sup>** ![eqn8](crypto_figs/eqn8.gif), the decryption function is defined as **D(k,c) := k ⊕ c** ![eqn9](crypto_figs/eqn9.gif)
* exclusive-OR supports ![eqn10](crypto_figs/eqn10.gif)

### **what is a cipher?**
* a cipher is define over a triplet (K,M,C) where K key space (set of all possible keys), M message space and C cipher space
* a cipher is a pair of "**efficient**" algorithm (E,D) where ![eqn4](crypto_figs/eqn11.gif) and this algorithm should satisfy **correctness property** :cupid: ![eqn4](crypto_figs/corr.gif)

* _"efficient" means the algo runs in the polynomial time or runs within a certain period of time_

* Note: **Algo E is often a randomized algorithm** :punch: :sparkling_heart:. what does that mean is, **as you are encrypting msg, algo E is going to generate random bits for itself  and is going to use those random bits for encrypting bits that are given to it**

* _**Decryption algo is always deterministic**_ :fire:. Given the key and ciphertext, output is always the same, doesn't depend on any randomness thats used by the Algo.


* You are given a message (m) and its OTP (one time padding) encryption (c). Can you compute the OTP key from m an c?

* OTP is very difficult to implement- long keys (as long as plaintext)
  - alic has to send the key  securely that is as long as message before she actually sends the message to bob.

* Is the OTP a good cipher? what is a good cipher?
