### Information Theoretic Security (shannon 1946)

* **Basic idea:** CT (cypher text) should reveal no "info" about PT (plain text)

* A cipher (E,D) over (K,M,C) has perfect secrecy if
∀ m0, m1 ∈M ( |m0| = |m1| ) and ∀c ∈ C
Pr[ E(k,m0)=c ] = Pr[ E(k,m1)=c ] where k ⟵ K

* Given CT, you can't tell if msg is m0 or m1 for all m0, m1
* most powerful adv. learns nothing about PT (plain text) from CT.
* **No CT only attack !! for the cipher that has perfect secrecy.** (but other attacks may be possible)


### Lemma: OTP has perfect secrecy:
![eqn6](pictures/OTP.png)


* **OTP has perfect secrecy. i.e.  for a OTP there is no CT only attack**

* The bad news is: key-len >= msg-len
