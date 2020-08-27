### Hash Functions

* **Hash function is one of the atomic cryptographic primitives**

* _**They are used to map long input to short output and yet difficult for the adversary to find the true input for the same output**_ :punch: :punch:

- [x] **MD**: MD4, _MD5_, MD6
- [x] **SHA2**: SHA1, SHA224, _SHA256_, SHA384, SHA512  => _#512 is the output bits_
- [x] **SHA3**: SHA3-224, SHA3-256, SHA3-384, _SHA3-512_

* **SHA** stands for **"Secure Hash Algorithm"** (_widely used SHA1 function is now dead_  :punch: :punch:
* their primary purpose is _**collision-resistant data compression**_ :hibiscus: :revolving_hearts: :cupid:

* _**Some uses:**_
  -  **Certificates**: _How you know www.snapchat.com really is Snapchat_ :punch:
  - **Bitcoin**
  - **Data authentication with HMAC:** TLS, ...

### Collisions
* _A collision for a function_ **h: D→{0,1}<sup>n</sup>** is a pair **x<sub>1</sub>,x<sub>2</sub> ∈ D** of points such that :hibiscus: :rose::smile:
  - **h(x<sub>1</sub>) = h(x<sub>2</sub>)**, and
  - **x<sub>1</sub> ≠ x<sub>2</sub>**


* **If |D|> 2<sup>n</sup> then the _pigeonhole principle_ tells us that there must exist a collision for h**

* **we want that even collisions exist, _they are hard to find_** :sparkling_heart: :revolving_hearts:


### Collision-resistance of a function family

* Considers a family **H: Keys × D → R** of functions, meaning for each **K ∈ Keys** we have a function **H<sub>K</sub> : D → R** `{K is fixed here}` defined by **H<sub>k</sub>(x) = H(K, x)**

### Keyless Hash function
