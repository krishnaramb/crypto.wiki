### Hash Functions
* **Hash function is one of the atomic cryptographic primitives**

* they are used to map long input to short output and yet difficult for the adver-
sary to find the true input for the same output

- [x] **MD**: MD4, _MD5_, MD6
- [x] **SHA2**: SHA1, SHA224, _SHA256_, SHA384, SHA512  => _#512 is the output bits_
- [x] **SHA3**: SHA3-224, SHA3-256, SHA3-384, _SHA3-512_

* **SHA** stands for **"Secure Hash Algorithm"** (_widely used SHA1 function is now dead_  :punch: :punch:
* their primary purpose is _**collision-resistant data compression**_ :hibiscus: :revolving_hearts: :cupid:

* _**Some uses:**_
  -  **Certificates**: _How you know www.snapchat.com really is Snapchat_ :punch:
  - **Bitcoin**
  - **Data authentication with HMAC:** TLS, ...

### collision
* A collision for a function **h: D → {0,1}<sup>n</sup>** is a pair x**1,x2 ∈ D** of points such that
  - **h(x<sub>1</sub>) = h(x<sub>2</sub>)**, and 
  - **x<sub>1</sub> ≠ x<sub>2</sub>**
