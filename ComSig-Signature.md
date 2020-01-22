Recent Major Changes:
* (20 Jan. 2020) Creation (on Cryptology ePrint Archive)

![Warning1](https://place-hold.it/850x30/00479d/ffffff?text=Please%20use%20feedback%20and%20discussion%20zone%20for%20free%20discussions%20on%20this%20doc&bold)

[feedback & discussion zone](https://github.com/gottstech/gotts/issues/50)
## Abstract

In a transaction-output-based blockchain system, where each transaction spends UTXOs (the previously unspent transaction outputs), a user must provide a signature, or more precisely a _scriptSig_ for Bitcoin, to spend an UTXO, which proves the ownership of the spending output. When Pedersen commitment _g<sup>x</sup>h<sup>a</sup>_ or ElGamal commitment _(g<sup>x</sup>h<sup>a</sup>,h<sup>x</sup>)_ introduced into blockchain as transaction output, for supporting confidential transaction feature, where the input and output amounts in a transaction are hidden, the prior signature schemes such as Schnorr signature scheme and its variants does not directly work here if using the commitment as the public key, since nobody including the committer knows the private key of a _g<sup>x</sup>h<sup>a</sup>_ when _a_ is not zero, meaning no one knows the _c_ such that _g<sup>c</sup>=g<sup>x</sup>h<sup>a</sup>_. This is a signature scheme which is able to use the _C=g<sup>x</sup>h<sup>a</sup>_ as the signature public key for any value of _a_. The signer, proceeding from a random Pedersen commitment _R=g<sup>k<sub>1</sub></sup>h<sup>k<sub>2</sub></sup>_, generates a random bit sequence _e_, by multiplication of a stored private key _x_ with the bit sequence e and by addition of the random number _k<sub>1</sub>_ to get the _u_, by multiplication of the committed value _a_ with the bit sequence _e_ and by addition of the random number _k<sub>2</sub>_ to get the _v_, finally constructs _σ=(R,u,v)_ as the signature, with the corresponding public key _C_. In turn, the verifier calculates a Pedersen commitment _S=g<sup>u</sup>h<sup>v</sup>_, and accepts the signature if _S=RC<sup>e</sup>_. For an electronic signature, a hash value _e_ is calculated from a random Pedersen commitment _R_, the Pedersen commitment _C_, and from the message _m_ to be signed. This signature scheme will be very helpful in the design of a non-interactive transaction in Mimblewimble.

![Fig.1](https://user-images.githubusercontent.com/1852227/72860014-8f330000-3d00-11ea-8c2f-c8e6fc2f129d.png)

## Main Contents

Introduction (including the related works intro), _ComSig_ signature procedure description, multi-signatures, and two possible applications including applying it for a Mimblewimble non-interactive transaction solution.

## Description

https://eprint.iacr.org/2020/061.pdf


