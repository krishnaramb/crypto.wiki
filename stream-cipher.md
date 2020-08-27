### Review

* **Cipher over (K,M,C):** a pair of “efficient” algs **(E, D)** s.t. **∀ m ∈ M, k ∈ K: D(k, E(k, m)) = m** 🌺 🍀

* **Weak ciphers:** subs. cipher, Vigener, ...
* **A good cipher:** _**OTP**_ ==> **M=C=K={0,1}<sup>n</sup>**

* OTP: **E(k, m) = k ⊕ m** , **D(k, c) = k ⊕ c**

* _**Lemma**_: **OTP has perfect secrecy (i.e. no CT only attacks)** 👊

Bad news: perfect-secrecy ⇒ key-len ≥ msg-len


### Stream Ciphers: making OTP practical

* idea: replace “random” key by “pseudorandom” key

* what is PRG:                            

### Modern stream Ciphers: eStream
* completed in  2008
* {0,1} s × R ⟶ {0,1}^nP
