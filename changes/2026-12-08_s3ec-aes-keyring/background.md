[//]: # "Copyright Amazon.com Inc. or its affiliates. All Rights Reserved."
[//]: # "SPDX-License-Identifier: CC-BY-SA-4.0"

# How the S3EC AES Keyring differs from the MPL Raw AES Keyring (Background)

## Definitions

- MPL: the AWS Cryptographic Material Providers Library.
  Its AES keyring is the [Raw AES Keyring](../../framework/raw-aes-keyring.md).
- S3EC: the Amazon S3 Encryption Client.
  Its AES keyring is the [AES Keyring](../../s3-encryption/materials/s3-aes-keyring.md).
- Legacy wrapping algorithms: AESWrap and AES/ECB, which objects written by the V1 S3EC client use.
- Primary wrapping key: the wrapping key given to the S3EC AES Keyring on initialization.
  It is the only key the keyring encrypts with. Additional decryption keys can be used on decrypt.

### Conventions used in this document

The key words
"MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL"
in this document are to be interpreted as described in
[RFC 2119](https://tools.ietf.org/html/rfc2119).

## Out of Scope

Onboarding the S3EC to the MPL is not part of this project.
This document only explains how the S3EC AES Keyring differs from the MPL Raw AES Keyring.

## Issues and Alternatives

Both keyrings wrap a data key with a local AES key using AES-GCM, but they are used in different places.
The MPL Raw AES Keyring is used by the AWS Encryption SDK and the AWS Database Encryption SDK.
Both store a list of encrypted data keys and the encryption context with the encrypted data.
The S3EC AES Keyring is used only by the S3EC.
The S3EC stores one encrypted data key in the S3 object metadata or in an instruction file.

The S3EC object format is older than the MPL.
S3EC clients in many languages have written objects in this format, and every new S3EC version must still read them.
So the S3EC AES Keyring keeps the existing S3EC format, even where it differs from the MPL.

### Differences

- Configuration
  - MPL: a key namespace, a key name, a wrapping key, and a wrapping algorithm (AES-GCM with a 128, 192, or 256-bit key).
  - S3EC: a 128, 192, or 256-bit wrapping key, an optional Materials Description, optional additional decryption keys, and an option to enable legacy wrapping algorithms.
- Key Provider ID
  - MPL: the key namespace.
  - S3EC: always "S3Keyring". It is not stored in S3.
- Key Provider Info
  - MPL: the key name, the tag length, the IV length, and the IV, as bytes.
  - S3EC: always the string "AES/GCM".
- Ciphertext
  - MPL: the encrypted key, then the tag.
  - S3EC: the 12-byte IV, the encrypted key, then the tag. This is 60 bytes for a 32-byte data key.
- AAD
  - MPL: the serialized encryption context.
  - S3EC: the content-cipher identifier, which is also stored in the object's metadata: "115" in the V3 format and "AES/GCM/NoPadding" in the V2 format.
- Materials Description
  - MPL: not used.
  - S3EC: a map of string keys and values that describes the wrapping key. It is an S3EC concept, separate from the encryption context. It is only used to choose the decryption key, and it is not authenticated.
- Encryption context
  - MPL: authenticated, because it is the AAD.
  - S3EC: not used by AES Keyring. New implementations throw if it is set, and existing implementations warn.
- Encrypted data keys on decrypt
  - MPL: a list. The keyring tries each one whose key namespace, key name, IV length, and tag length match, until one decrypts.
  - S3EC: exactly one under normal conditions.
- Choosing the decryption key
  - MPL: the key name in the encrypted data key. An old key needs its own keyring, for example in a multi-keyring.
  - S3EC: the Materials Description stored with the object. If it exactly matches an additional decryption key, that key is used. Otherwise the primary wrapping key is used. New implementations first check that the Materials Description matches the primary wrapping key's, and throw if it does not.
- Multiple wrapping keys
  - MPL: a [multi-keyring](../../framework/multi-keyring.md). On encrypt, the generator and each child keyring wrap the same data key separately, producing one encrypted data key each. On decrypt, it tries the generator first, then each child, until one works.
  - S3EC: one keyring with a primary wrapping key and additional decryption keys. On encrypt, only the primary wrapping key wraps the data key. Additional decryption keys never encrypt. On decrypt, it uses the object's Materials Description to choose one key (see Choosing the decryption key). If that key cannot decrypt the data key, decryption fails. It does not try its other keys.
- Wrapping algorithms
  - MPL: AES-GCM only.
  - S3EC: encrypts with AES-GCM only. When legacy wrapping algorithms are enabled, it also decrypts AESWrap and AES/ECB.

### Issue 1: Should the S3EC AES Keyring use the MPL encrypted data key format?

#### No, keep the S3EC format (recommended)

Existing S3EC objects, written in every language, use this format.
Keeping it keeps those objects readable.

#### Yes

S3EC metadata has no field for a key namespace or a key name, and existing objects would become unreadable.

### Issue 2: What should the AES-GCM AAD be?

#### The algorithm suite (recommended)

This is what existing objects use.
Changing the stored algorithm from the committing suite to a non-committing one makes the unwrap fail.

#### The encryption context, like the MPL

This would authenticate the encryption context, but existing objects would become unreadable.

### Issue 3: What happens if the caller passes an encryption context?

#### Throw, or warn in existing implementations (recommended)

The encryption context gives no protection with this keyring, so new implementations throw.
Existing implementations, such as S3EC Java, already accept it, so they warn instead of breaking their callers.

#### Accept it silently

Callers would think the encryption context protects their data.

### Issue 4: Should the keyring support the legacy wrapping algorithms?

#### Decrypt only, and only when enabled (recommended)

Customers still have objects written by the V1 client.
They can read and re-encrypt these objects, and the keyring never writes these weaker formats.

#### No

New S3EC versions could no longer read these objects.

## Success Criteria

An S3EC implementation built from this spec can decrypt AES keyring objects written by other S3EC implementations,
and the other implementations can decrypt its objects.
