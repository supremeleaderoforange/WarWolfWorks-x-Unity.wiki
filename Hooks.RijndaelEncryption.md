[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `RijndaelEncryption` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) is used to encrypt/decrypt a string value with the rijndael algorithm.

Important note: You shouldn't use this to encrypt important non-local files like user passwords as this encryption is easily [brute-forcable](https://en.wikipedia.org/wiki/Brute-force_attack), you should primarily use this for [obfuscation](https://en.wikipedia.org/wiki/Obfuscation).

## Public Methods
### `Encrypt(string, string)`
Encrypts a string using a password; Cipher mode is defaulted to CBC and Padding to PKCS7.
### `Encrypt(string, string, CipherMode)`
Encrypts a string using a password with a specified CipherMode; Padding is defaulted to PKCS7.
### `Encrypt(string, string, CipherMode, PaddingMode)`
Encrypts a string using a password with specified CipherMode and Padding.
### `Decrypt(string, string)`
Decrypts a string previously encrypted with RijndaelEncryption; Cipher mode is defaulted to CBC and Padding to PKCS7.
### `Decrypt(string, string, CipherMode)`
Decrypts a string previously encrypted with RijndaelEncryption with a specified CipherMode; Padding is defaulted to PKCS7.
### `Decrypt(string, string, CipherMode, PaddingMode)`
Decrypts a string previously encrypted with RijndaelEncryption with specified CipherMode and Padding.