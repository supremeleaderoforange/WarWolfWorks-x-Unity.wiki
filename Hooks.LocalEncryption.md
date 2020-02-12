[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `LocalEncryption` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) is used to encrypt/decrypt a string value with local machine encryption. See [`ProtectedData`](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.protecteddata?view=netframework-4.8) for more info.

The important note is that this should ONLY be used on the same machine, it is also highly discouraged to use it for anything other than obfuscation.

The salt used is:
```cs
private static readonly byte[] Salt = new byte[]
{
    243, 21, 75, 44,
    21, 75, 44, 192,
    75, 44, 192, 122,
    44, 192, 122, 254,
    192, 122, 254, 243,
    122, 254, 243, 21,
    254, 243, 21, 75,
    11, 22, 33, 44
};
```

## Public Methods
### `string Encrypt(string)`
Encrypts a string.
### `string Decrypt(string)`
Decrypts a previously encrypted string using Hooks.LocalEncryption.Encrypt(string).