### Escrow states

* Draft - 0
* Pending confirmation - 1 (Waiting for confirmation of all parties)
* Waiting for funds - 2 (Waiting for buyer's funds)
* Pending verification - 3 (Waiting for verifier to verify transaction)
* Verified - 4 [END] (Triggers money transfer to seller)
* Dismissed - 5 [END] (Triggers money transfer to buyer)
* Canceled - 6 [END] (Triggers money transfer to buyer if necessary & pays fees)

![Escrow state diagram](https://github.com/franzpe/hack-the-sytem/blob/main/wiki/Escrow%20state%20diagram.png)