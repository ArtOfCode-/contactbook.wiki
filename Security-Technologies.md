<sup>This is a technical document. If you're looking for a layman's view on security in Contactbook, please visit [Security](https://github.com/ArtOfCode-/contactbook/wiki/Security).</sup>

## Contacts
Contacts are *never* stored in plaintext. Before every save, they are encrypted; after retrieval, they are decrypted.

The encryption uses the Rijndael algorithm. This is the current Advanced Encryption Standard (AES). The keys used are 256-bit (32-byte, which is also 32 characters since the keys are hexadecimal and therefore 8-bit ASCII).

## Passwords
Password security is done by the current best-practices. This comprises hashing the password with a salt that is individual per-user.

The hashing is done with bcrypt, using a cost factor of 13. 13 was chosen as a reasonably efficient solution on the majority of platforms, without totally undercutting security.