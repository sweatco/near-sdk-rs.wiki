## Motivation

SWEAT project at launch mostly has users with Implicit accounts, which results in 64 bytes of storage for each registered account (plus constant overhead of the LookupMap prefix (1 byte) and 4 byte integer to store the length of the string).

To optimise this storage, a wrapper is used, that uses SHA256 function to reduce the keys that are stored in the contract state to 32 bytes + overhead. 

SWEAT is creating the accounts on it's user's behalf, and thus a further optimisation is be introduced: the SWEAT-created accounts have a specific postfix (specifically, end with `".u.sweat"` on mainnet), and can skip the hashing and be stored as is. This is safe and isn't vulnerable to collisions because only `u.sweat` can create the accounts with postfix `.u.sweat`, thus an attacker can't create an account with the same name as somebody else's SHA256 hash.

The postfix is provided [at the initialization of the Fungible token](https://github.com/sweatco/sweat-near/blob/main/sweat/src/lib.rs#L31)