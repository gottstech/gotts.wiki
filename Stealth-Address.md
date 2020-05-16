Recent Major Changes:
* (14 May 2020) Creation (on Cryptology ePrint Archive)

![Warning1](https://place-hold.it/850x30/00479d/ffffff?text=Please%20use%20feedback%20and%20discussion%20zone%20for%20free%20discussions%20on%20this%20doc&bold)

[feedback & discussion zone](https://github.com/gottstech/gotts/issues/58)
## Abstract

In a blockchain system, address is an essential primitive which is used in transaction. The _Stealth Address_, which has an underlying address info of two public keys _(A,B)_, was developed by Monero blockchain in 2013, in which a one-time public key is used as the transaction destination, to protect the recipient privacy. At almost same time, _hierarchical deterministic wallets_ scheme was proposed as _bip-32_ for Bitcoin, which makes it possible to share an _extended public key_ _(K,c)_ between sender and receiver, where _K_ is a public key and _c_ is a 256-bits chain code, and only receiver knows the corresponding private key of this _K_. With the _bip-32_ scheme, the sender may derive the child public key _K<sub>i</sub>_ with the child number _i_ by him/herself, without needing to request a new address for each payment from the receiver, make each transaction have a different destination key for privacy. This paper introduces an improved stealth address scheme which has an underlying address data of _(A<sub>i</sub>,B<sub>i</sub>,i)_, where _i_ is a child number and i∈[0,2<sup>31</sup>-1]. The sender gets the receiver’s address info _(A<sub>i</sub>,B<sub>i</sub>,i)_, generates a random secret number r ∈ [0,2<sup>64</sup>-1] and calculate a Pedersen commitment _C=A<sub>i</sub> B<sub>i</sub> h<sup>(R'.x)</sup>_ where _R'=B<sub>i</sub><sup>r</sup>_, then the sender may use this commitment _C_ or _Hash(C)_ as the destination key for the output and packs the _(R,i)_ somewhere into the transaction. This improved stealth address scheme makes it possible to manage multiple stealth addresses in one wallet, therefore the user is able to share different addresses for different senders.


## Main Contents

Introduction (including the related works intro), new stealth address scheme description, and two possible applications including applying it in Mimblewimble transaction.

![Fig.1](https://user-images.githubusercontent.com/1852227/82105114-34f4f980-974c-11ea-8f11-df589cfb879a.png)

![fig-2](https://user-images.githubusercontent.com/1852227/82105169-71c0f080-974c-11ea-979b-7731898ff8cd.png)

![fig-3](https://user-images.githubusercontent.com/1852227/82105199-9fa63500-974c-11ea-96da-e1a9c03d8429.png)

![fig-4](https://user-images.githubusercontent.com/1852227/82105215-bc426d00-974c-11ea-9780-1b0d5aea267c.png)

![fig-5](https://user-images.githubusercontent.com/1852227/82105234-d8dea500-974c-11ea-8b6a-9586c44d8bd1.png)


## Description

https://eprint.iacr.org/2020/548.pdf
