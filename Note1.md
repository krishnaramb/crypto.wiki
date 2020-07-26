**web traffic are protected using https(SSL/TLS)**  => no eavesdropping and no tampering

### secure socket layer (SSL) /TLS
=> 1. handshake  --> establish a shared secret key using public-key encryption
=> 2. transmit data using the shared secret key



### sym. encryption technique
=> two parties alice and bob shared a screat key k :fire: :hibiscus:
=> E, D: cipher  c = E(k,m)    &   D(k,c) = m

=> the algorithm E & D are publicly known (attacker also knows about it):fire: :sparkling_heart:  and only thing that is kept secret is the public key k
=> only use algo that is public and never use proprietary cipher



### Symmetric key ( one time key and many time key)

one time padding : single use key: every key is used to encrypt only one message
many time padding: same key is used to encrypt multiple messages



-------------------------------------------------------------------------------------------------------------------------------------------------------------------
### Digitial signature
=> how analog signature is different from digital signature??
* In physical world you write the same signature all the time in all the doc
* In digital world, this can't simply work. So in digital world, its not possible to have the same signature for all docs that I want to sign
* Just to give you a hint, by **making digital signature be a function of the content being signed. so the attacker can't simply copy the signature of one doc to anther because the content doesn't match**


### Anonynous communication
*  eg mix net ( uses a sequence of proxies)
* anonymous digital cash:


### Election
=> election center
secure multi-party computation

crypto magic:
=>privately outsourcing computation

### zero knowledge (proof of knowledge) :hibiscus:
=> `N = p.q`( where `p` and `q` are large prime numbers)
=> if you are given `N` (product of two large prime nos, it will be difficult to find those `p` and `q`)
* **alice can send `N` to bob. and alice proof bob that she knows the factor of `N` without actually telling it to bob** :punch: :punch:

### history of cryptography ( all badly broken)
symmetric ciphers

	a. caesar cipher ( no key) -> its fixed substitution. i.e shift by 3
	b. substituion cipher.
	Q, what is the size of key space in the substitution cipher assuming 26 letters.  |k| = 26! ~ 2^88

* **How to break the substitution cipher?**
 -> using the frequency of letter

* **what is the most common letters in English test?**
  "E"
