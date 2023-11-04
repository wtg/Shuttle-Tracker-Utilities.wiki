# Summary
Python Cryptography is a library that allows developers to improve the security of their programs through the use of various types of cryptographic algorithms such as RSA encryption, OpenSSL Key Generation, and other important functions.

# How it works
When organizations 

# Implementation

## Ed25519 Encryption
Ed25519 encryption is another encryption algorithm similar to RSA encryption. The Shuttle Tracker server utilizes this type of encryption, hence the focus on it. In order to use this library, you must add `from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey` to the top of your .py file. The functions that are generally important are the Ed25519PrivateKey.generate() function, the .public_key() function the .sign() function, and the .verify(_key_, _authentication message in bytes_) function.

The Ed25519PrivateKey.generate(), as can be guessed, randomly generates a secure private key using Ed25519 encryption. This is not a requirement for a user, but can certainly be helpful for new users of a developer's platform.

The .public_key() function generates a public key that can be used along with the private key to authenticate users.

The .sign() function uses the previously generated or imported private key to encrypt specific messages that a user wants to send securely.

The .verify() function allows the developer to match the signed message with the original byte-string message to see if they are similar.

## Public and Private Keys

## Signing

## Installation
Since this is a Python library, it is required to have the 'pip' package manager, which allows developers to install various programs. The specific pip command is as follows: `pip install cryptography`

## Potential Bugs
Developers trying to decrypt a private key that has been assigned a passphrase will encounter a code-stopping bug caused by the private keys' interactions with the **bcrypt** function. The issue is not something a developer can solve without refactoring the cryptography library itself.

# References
1. https://pypi.org/project/cryptography/
2. https://cryptography.io/en/latest/