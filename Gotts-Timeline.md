## Major Progress Report

* 12th Sep. 2019, Creation of Gotts project
* 28th Sep. 2019, 1st Gotts [Public Value Transaction](https://github.com/gottstech/gotts/blob/master/docs/intro.md#explicit-amount-transaction) happen.
* 7th Nov. 2019, 1st [Non-Interactive Transaction](https://github.com/gottstech/gotts/blob/master/docs/intro.md#gotts-non-interactive-transaction) works.
* 11th Dev. 2019, node [v0.0.6](https://github.com/gottstech/gotts/releases/tag/v0.0.6) version released, together with the corresponding wallet [v0.0.6](https://github.com/gottstech/gotts-wallet/releases/tag/v0.0.6). The non-interative transaction feature is stable now.
* 30th Dev. 2019, A major refactoring on the current Mimblewimble transaction solution is coming.
<details>
after two weeks deep research, I would propose a major refactoring on the current Mimblewimble transaction solution: the interactive transaction will be removed completely, so as to simplify the transaction scheme in the whole system; and the non-interactive transaction will be re-designed, so as to let it be much simpler than the current one, to kill the mixing of Mimblewimble with Bitcoin-style transaction which makes the transaction system a little bit ugly. The new transaction scheme will build completely on Mimblewimble.
</details>

* 20th Jan. 2020, _ComSig_ signature scheme has been published [[here|ComSig-Signature]], which will be used as a base of the new non-interactive transaction solution for Gotts. 
* 16th Feb. 2020, [New Design](https://github.com/gottstech/gotts/blob/master/docs/nit.md) of Gotts Non-Interactive Transaction.
* 3th Sep. 2020, Mimblewimble Non-Interactive Transaction Scheme paper published [here](https://github.com/gottstech/gotts/wiki/Mimblewimble-Non-Interactive-Transaction).
* (To Be Updated)