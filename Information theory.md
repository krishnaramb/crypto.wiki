### Information Theoretic Security (shannon 1946)

* **Basic idea:**  _CT (cipher text) should reveal no "info" about PT (plain text)_

* **A cipher (E,D) over (K,M,C) has perfect secrecy if ∀ m<sub>0</sub>, m<sub>1</sub> ∈ M ( |m<sub>0</sub>| = |m<sub>1</sub>| ) and ∀ c ∈ C Pr[ E(k,m<sub>0</sub>)=c ] = Pr[ E(k,m<sub>1</sub>)=c ] where k ⟵ K** :hibiscus: :four_leaf_clover: :cupid:

* **Given CT, you can't tell if msg is m<sub>0</sub> or m<sub>1</sub> for all m<sub>0</sub>, m<sub>1</sub>**  :punch: :punch:

* _most powerful adv. learns nothing about PT (plain text) from CT_

* **No CT only attack !! for the cipher that has perfect secrecy.** :revolving_hearts: (_but other attacks may be possible_)


### Lemma: OTP has perfect secrecy:
![eqn6](pictures/OTP.png)


* **OTP has perfect secrecy. i.e.  for a OTP there is no CT only attack**

* **The bad news is: key-len >= msg-len** :fire: :punch: :boom:
