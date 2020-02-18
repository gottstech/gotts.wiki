## Warm-up and Review: Mimblewimble/Gotts Interactive Transaction Old Design

The [old design of Gotts Interactive Transaction](https://github.com/gottstech/gotts/blob/master/docs/intro.md#gotts-interactive-transaction) has been completely implemented on node version [v0.0.6](https://github.com/gottstech/gotts/releases/tag/v0.0.6) and wallet version [v0.0.6](https://github.com/gottstech/gotts-wallet/releases/tag/v0.0.6).

Looking back the Mimblewimble/Gotts Interactive Transaction old design, with 1 input and 2 outputs as example:

- _(r<sub>i</sub>&ast;G + w<sub>i</sub>&ast;H) + excess = (r<sub>c</sub>&ast;G + w<sub>c</sub>&ast;H) + (r<sub>r</sub>&ast;G + w<sub>r</sub>&ast;H)_
- _v<sub>i</sub> = v<sub>c</sub> + v<sub>r</sub> + fee_

Where

- _(r<sub>i</sub>&ast;G + v<sub>i</sub>&ast;H)_ is the spending coin, i.e. the input, which is selected by the sender.
- _(r<sub>c</sub>&ast;G + v<sub>c</sub>&ast;H)_ is the change coin, which is created by the sender.
- _(r<sub>r</sub>&ast;G + v<sub>r</sub>&ast;H)_ is the sending coin which is created by the receiver.
- _r<sub>i</sub>_ and _r<sub>c</sub>_ are sender's private keys, _r<sub>r</sub>_ is receiver's private key.
- _v<sub>i</sub>_ is the input/spending coin amount, _v<sub>r</sub>_ is the sending coin amount for the receiver, _v<sub>c</sub>_ is the change amount.
- _fee_ is the transaction fee for miner who validate and package this transaction.
- _excess_ is the so-called "public excess", which is the public key for transaction kernel signature.

And we have the following relationships:

- _w<sub>c</sub> = w<sub>i</sub> - w<sub>r</sub>_
- _excess = (r<sub>c</sub>-r<sub>i</sub>)&ast;G + r<sub>r</sub>&ast;G_, which is used to calculate the "public excess".

The old Mimblewimble/Gotts signature theme is the standard usage of Schonorr 2-of-2 aggregated signature: 

1. The sender notify the receiver his/her public key _P<sub>1</sub> = (r<sub>c</sub>-r<sub>i</sub>)&ast;G_ and a nonce _R<sub>1</sub> = k<sub>1</sub>&ast;G_.
2. The receiver take his/her public key _P<sub>2</sub> = r<sub>r</sub>&ast;G_ and a nonce _R<sub>2</sub> = k<sub>2</sub>&ast;G_, calculate _P = P<sub>1</sub>+P<sub>2</sub>_ and _R = R<sub>1</sub>+R<sub>2</sub>_.
3. The receiver send back to the sender: _P<sub>2</sub>_, _R<sub>2</sub>_, and the partial signature _s<sub>2</sub> = k<sub>2</sub>+e*r<sub>r</sub>_, where _e = Hash(R || P || m)_.
4. The sender calculate his/her own partial signature _s<sub>1</sub> = k<sub>1</sub>+e*(r<sub>c</sub>-r<sub>i</sub>)_, then aggregate both partial signatures by _s = s<sub>1</sub>+s<sub>2</sub>_, to get the final aggregated signature: _(R, s)_ and the final public key (i.e. the public excess): _P = P<sub>1</sub>+P<sub>2</sub>_.

Then, we have a "Transaction Kernel" as part of this transaction data, which include the transaction fee info and the signature data. Here is the pseudo-code of a transaction kernel data structure:
```Rust
struct TxKernel {
	fee: u64,
	excess: Commitment,
	excess_sig: Signature,
}
```

## Rogue-Key Attack

Obviously, it's easy to give the rogue-key attack on above interactive transaction scheme, as described below.

According to the [interactive transaction scheme](#warm-up-and-review-mimblewimblegotts-interactive-transaction-old-design), the public excess should be the aggregated public key from both the sender and the receiver, i.e. _excess = (r<sub>c</sub>-r<sub>i</sub>)&ast;G + r<sub>r</sub>&ast;G_, and the signature should also be the aggregated signagture (or called 2-of-2 signature).

But for an attacker, he/she can construct the excess with a _r<sub>c</sub>&ast;G = r<sub>i</sub>&ast;G_, so that:

_excess = (r<sub>c</sub>-r<sub>i</sub>)&ast;G + r<sub>r</sub>&ast;G = r<sub>r</sub>&ast;G_

therefore, the attacker can construct the signature just by him/her self.

## Fix for Rogue-Key Attack

One of the possible fix solutions for above rogue-key attack is to use [Mimblewimble Style Locker](https://github.com/gottstech/gotts/blob/master/docs/nit.md#mimblewimble-style-locker), meaning to use the [ComSig Signature Scheme](https://github.com/gottstech/gotts/wiki/ComSig-Signature) to prove the ownership of the transaction input, instead of proving the knowledge of all private keys in the transaction.

Then, we should realize that the transaction size of this fixed Interactive Transaction scheme is very near to the [Non-Interactive Transaction scheme](https://github.com/gottstech/gotts/blob/master/docs/nit.md#non-interactive-transaction-design-for-mimblewimble). The only difference on the output data between them is the `R: PublicKey` and the `w`, meaning 32-bytes vs 8-bytes.

PS:
1. Output data structure of new Non-Interactive Transaction scheme:
```Rust
struct Output {
	features: OutputFeatures,
	commit: Commitment,
	v: u64,
	R: PublicKey,
	i: u32,
}
```

2. Output data structure of the fixed Interactive Transaction scheme:

```Rust
struct Output {
	features: OutputFeatures,
	commit: Commitment,
	v: u64,
	spath: SecuredPath,
}

struct PathMessage {
	/// The random 'w' of Pedersen commitment `r*G + w*H`.
	w: i64,
	/// The last path index of the key identifier
	pub key_id_last_path: u32,
}
```

## Removing Interactive Transaction

Considering the complexity of two transaction schemes in Gotts system, and the very limited benefit (analyzed above), perhaps we should consider completely remove the Interactive Transaction type from Gotts system.

In long term view, the Gotts system will benefit from a clean, simple and efficient transaction scheme. Only non-interactive transaction, no mixing anymore.







