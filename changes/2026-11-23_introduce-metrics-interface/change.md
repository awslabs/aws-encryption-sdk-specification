[//]: # "Copyright Amazon.com Inc. or its affiliates. All Rights Reserved."
[//]: # "SPDX-License-Identifier: CC-BY-SA-4.0"

# Adding a Metrics Interface

**_NOTE: This document will be used to gain alignment on
this interface should look like and how it could be integrated with
existing operations. This document will not seek to specify
a Metrics implementation or specify which metrics will be collected
from impacted APIs or configurations._**

## Affected APIs or Client Configurations

This serves as a reference of all APIs and Client Configurations that this change affects.
This list is not exhaustive. Any downstream consumer of any API or client configuration SHOULD
also be updated as part of this proposed changed.

| API/ Configuration                                                                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Encrypt](https://github.com/awslabs/aws-encryption-sdk-specification/blob/master/client-apis/encrypt.md)                                                                         |
| [Decrypt](https://github.com/awslabs/aws-encryption-sdk-specification/blob/master/client-apis/decrypt.md)                                                                         |
| [GetEncryptionMaterials](https://github.com/awslabs/aws-encryption-sdk-specification/blob/master/framework/cmm-interface.md#get-encryption-materials)                             |
| [DecryptionMaterials](https://github.com/awslabs/aws-encryption-sdk-specification/blob/master/framework/cmm-interface.md#decrypt-materials)                                       |
| [OnEncrypt](https://github.com/awslabs/aws-encryption-sdk-specification/blob/master/framework/keyring-interface.md#onencrypt)                                                     |
| [OnDecrypt](https://github.com/awslabs/aws-encryption-sdk-specification/blob/master/framework/keyring-interface.md#ondecrypt)                                                     |
| [DynamoDB Table Encryption Config](https://github.com/aws/aws-database-encryption-sdk-dynamodb/blob/main/specification/dynamodb-encryption-client/ddb-table-encryption-config.md) |

## Affected Libraries

| Library | Version Introduced | Implementation                                                                                                                                                                                                     |
| ------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ESDK    | T.B.D              | [ESDK.smithy](https://github.com/aws/aws-encryption-sdk/blob/mainline/AwsEncryptionSDK/dafny/AwsEncryptionSdk/Model/esdk.smithy)                                                                                   |
| MPL     | T.B.D              | [material-provider.smithy](https://github.com/aws/aws-cryptographic-material-providers-library/blob/main/AwsCryptographicMaterialProviders/dafny/AwsCryptographicMaterialProviders/Model/material-provider.smithy) |
| DB-ESDK | T.B.D              | [DynamoDbEncryption.smithy](https://github.com/aws/aws-database-encryption-sdk-dynamodb/blob/main/DynamoDbEncryption/dafny/DynamoDbEncryption/Model/DynamoDbEncryption.smithy)                                     |
| S3EC    | T.B.D              |                                                                                                                                                                                                                    |

## Definitions

### Conventions used in this document

The key words
"MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL"
in this document are to be interpreted as described in
[RFC 2119](https://tools.ietf.org/html/rfc2119).

## Summary

Existing users of Crypto Tools (CT) libraries do not have any insights as to
how the libraries behave in their application.
This can lead to frustrating debugging sessions where users
are required to have explicit tests to assert they are using a particular feature
correctly, or if customers are using any of the KMS keyrings users have to have
AWS CloudTrail open to verify their application is sending values users expect.
This can be seen as a best practice and users may find this a good exercise;
however, CT's libraries do not make debugging an easy task.

A feature which allows customers to get real-time telemetry of their application's
integration with CT's libraries would be welcomed by users and will deliver on the
"easy to use and hard to misuse" tenet.

Introducing a new interface that defines the operations that must be
implemented in order to build a specification compliant MetricsWorker.

## Requirements

The interface should have three requirements.

1. MUST be simple.
1. MUST be extensible.

The following is documented to signify its importance
even though the interface is not able to make this guarantee.
Every implementation of the proposed interface must
ensure the following.

1. MUST NOT block the application's execution thread.

The [EMF Metrics Worker](../../framework/emf-metrics-worker.md) that CT ships
meets this requirement only in languages without an EMF library.
In languages with one, the worker is a wrapper around the EMF library
and is subject to how that EMF library writes documents.
Some EMF libraries write on the calling thread when a transaction's Metrics Record is closed,
for example to standard output, or to the CloudWatch agent in Python and Node.js.
In those languages, the client's call to Close at the end of an operation
can block for as long as that write takes.
A customer who needs a guarantee that metrics never block
can supply their own Metrics Worker implementation.

## Points of Integration

To collect metrics across CT's library stack, multiple points of integration
are needed in order to collect metrics.
Generally, CT's libraries work as follows:

_Note: Not every Client supports the Material Provider Library.
The Diagram below assumes it to help the mental model._

```mermaid
sequenceDiagram
    participant Client
    box Material Provider Library
      participant CMM
      participant Keyring
    end
    loop Content Encryption
        Client->>Client: Content Encryption
    end
    Client<<->>CMM: GetEncryption/Decryption Materials
    CMM<<->>Keyring: OnEncrypt/OnDecrypt
```

To optionally emit metrics from a top level client,
all customer facing APIs MUST be changed to optionally accept
a Metrics Worker. This will allow customers to define and supply one top
level Metrics Worker; this agent will get plumbed throughout CT's stack.

For example, in the ESDK for Java this would look like:

**This example uses a simple Metrics Worker that the mpl provides to customers**

**This simple interface is simply a wrapper around a battle tested logging framework.**

_Note: The following code snippets show changes to the ESDK.
Please see the [Appendix](#appendix) for proposed changes to other libraries._

```java
final AwsCrypto crypto = AwsCrypto.builder().build();
// Create a Keyring
final MaterialProviders matProv =
  MaterialProviders.builder()
      .MaterialProvidersConfig(MaterialProvidersConfig.builder().build())
      .build();

final IKeyring rawAesKeyring = matProv.CreateRawAesKeyring(keyringInput);
final Map<String, String> encryptionContext =
    Collections.singletonMap("ExampleContextKey", "ExampleContextValue");

// Create a Metrics Worker
final IMetricsWorker metricWorker = matProv.CreateSimpleMetricsWorker(metricsWorkerInput);
// 4. Encrypt the data
final CryptoResult<byte[], ?> encryptResult =
    crypto.encryptData(rawAesKeyring, metricWorker, EXAMPLE_DATA, encryptionContext);
final byte[] ciphertext = encryptResult.getResult();
```

This change will allow Crypto Tools to introduce a Metrics Worker in a
non-breaking way as the Metrics Worker will be an optional parameter
at customer facing API call sites.

Currently, the ESDK client APIs models are defined [here](https://github.com/aws/aws-encryption-sdk/blob/mainline/AwsEncryptionSDK/dafny/AwsEncryptionSdk/Model/esdk.smithy#L60-L126).
This change would see that the client APIs be changed as follows:

```diff
structure EncryptInput {
  @required
  plaintext: Blob,

  encryptionContext: aws.cryptography.materialProviders#EncryptionContext,

  // One of keyring or CMM are required
  materialsManager: aws.cryptography.materialProviders#CryptographicMaterialsManagerReference,
  keyring: aws.cryptography.materialProviders#KeyringReference,

  algorithmSuiteId: aws.cryptography.materialProviders#ESDKAlgorithmSuiteId,

  frameLength: FrameLength,

+ metricsWorker: aws.cryptography.materialProviders#MetricsWorkerReference,
+ metricsRecordId: aws.cryptography.materialProviders#MetricsRecordId
}
...
structure DecryptInput {
  @required
  ciphertext: Blob,

  // One of keyring or CMM are required
  materialsManager: aws.cryptography.materialProviders#CryptographicMaterialsManagerReference,
  keyring: aws.cryptography.materialProviders#KeyringReference,
  //= aws-encryption-sdk-specification/client-apis/keyring-interface.md#onencrypt
  //= type=implication
  //# The following inputs to this behavior MUST be OPTIONAL:
  // (blank line for duvet)
  //# - [Encryption Context](#encryption-context)
  encryptionContext: aws.cryptography.materialProviders#EncryptionContext,

+ metricsWorker: aws.cryptography.materialProviders#MetricsWorkerReference,
+ metricsRecordId: aws.cryptography.materialProviders#MetricsRecordId
}
```

`metricsRecordId` lets a customer use their own request ID
to identify the operation's measurements.
It is ignored when `metricsWorker` is not supplied.

## Transactions

Each call to a customer-facing API is one transaction.
The customer-facing APIs are the client operations a customer calls directly,
for example ESDK Encrypt and Decrypt, S3EC PutObject and GetObject,
and the DynamoDB operations the DB-ESDK intercepts, such as PutItem and GetItem.

The DB-ESDK cannot add a parameter to these operations,
because the customer calls them on the AWS SDK's DynamoDB client.
For the DB-ESDK, the Metrics Worker is instead an optional field
of its table configurations. See [DB-ESDK](#db-esdk).
The DB-ESDK MUST use the Metrics Worker configured for the table an operation reads or writes.

The DB-ESDK has two kinds of customer-facing API,
and each creates transactions differently:

- **Intercepted DynamoDB operations.**
  Each intercepted DynamoDB operation is one transaction.
  A batch or transactional operation, such as BatchWriteItem or TransactWriteItems,
  is one transaction for the whole call, even when it covers several items or tables.
  If the tables in one call are configured with different Metrics Workers,
  the DB-ESDK MUST create one Metrics Record from each distinct Metrics Worker,
  and MUST record each table's measurements on the Metrics Record from that table's Metrics Worker.
  Tables configured with the same Metrics Worker MUST share one Metrics Record.
- **DynamoDB Item Encryptor operations.**
  When a customer calls EncryptItem or DecryptItem directly,
  that call is one transaction, and the Item Encryptor MUST create it.

The customer calls intercepted operations on the AWS SDK's DynamoDB client,
so the DB-ESDK cannot add a record ID parameter to them.
The DB-ESDK SHOULD let a customer supply a record ID for an intercepted operation
through the per-request mechanism the AWS SDK offers in that language,
without sending the record ID to DynamoDB.
If one is supplied, the DB-ESDK MUST pass it to NewRecord,
on every Metrics Record it creates for that operation.
See [Per-request record ID](#per-request-record-id).

If DynamoDB returns a request ID for an intercepted operation,
in a response or in an error,
the DB-ESDK MUST record it with AddProperty under the label `DbEsdk.DynamoDbRequestId`
on every Metrics Record of that operation.
The DB-ESDK MUST NOT close those Metrics Records
until it has recorded the request ID or the operation has failed without one.

When the DB-ESDK calls the Item Encryptor while handling an intercepted operation,
it MUST pass the Metrics Record of that operation's transaction.
The Item Encryptor MUST NOT create a second Metrics Record in that case.

Only the customer-facing API creates a transaction.
Each transaction has one Metrics Record,
and the Metrics Record holds every record made for that transaction.
See [Issue 1](#issue-1-how-are-records-from-different-layers-tied-to-one-request)
for why each layer receives a Metrics Record instead of a record ID.

```mermaid
sequenceDiagram
    participant Customer
    participant Client
    participant CMM
    participant Keyring
    participant Worker as Customer's Metrics Worker
    participant Record as Metrics Record
    Customer->>Client: Encrypt(..., metricsWorker)
    Client->>Worker: NewRecord()
    Worker-->>Client: record
    Client->>CMM: GetEncryptionMaterials(..., record)
    CMM->>Record: AddCount("CacheMiss", 1)
    CMM->>Keyring: OnEncrypt(..., record)
    Keyring->>Record: AddTime("KmsLatency", 11)
    Client->>Record: Close()
    Client->>Customer: result
```

If a customer-facing API is called with a Metrics Worker,
the client MUST call NewRecord on that Metrics Worker once for that call,
before it calls any downstream component.

If the customer supplied a record ID for the call,
the client MUST pass it to NewRecord as the `recordId`.
The record ID is an input to NewRecord only.
The client MUST NOT pass it to downstream components.

NewRecord MUST return a new Metrics Record on each call.
A Metrics Record MUST NOT hold records from more than one transaction.

The client MUST pass the Metrics Record to downstream components.
CMM and keyring inputs carry the Metrics Record, not the Metrics Worker.

A CMM or keyring that records a metric
MUST record it on the Metrics Record it received.

A CMM or keyring that calls another CMM or keyring
MUST pass on the Metrics Record it received.

CMMs and keyrings MUST NOT call Close on a Metrics Record they received.

The client MUST call Close on the Metrics Record
after the operation completes, whether the operation succeeds or fails.

For a streaming operation, the operation completes when the stream is closed
or fails.

Calls on a Metrics Record after Close MUST do nothing.

A Metrics Record MUST be safe to use from more than one thread or async task,
because the layers of one transaction may record from different threads or tasks.

The client MUST NOT call Shutdown on the supplied Metrics Worker.
The customer owns the Metrics Worker's lifecycle.

A failure in any Metrics Worker or Metrics Record call MUST NOT cause the operation to fail.
If NewRecord fails, the client MUST perform the operation without a Metrics Record.

## Issues and Alternatives

### Issue 0: Should Metrics Workers be supported on client construction?

This options assumes that a Metrics Worker on client instantiation
is optional. Making the Metrics Worker required would face pushback
and overall losses customer trust.

#### Yes

Set it and forget it. This would make it easy for our customers to only have
to supply their metrics workers in one place rather than to reason about which
operations should get metrics. Additionally, this option would be a blanket
over the entire CT stack and output all metrics the library tracks.

#### No (recommended)

Since this would be an optional argument to the client, adding the option
in a separate minor release is a two-way door. Even if at launch CT decides
to add the optional argument later on to remove the option would be a one-way
door since customers who use the optional feature would get build errors.

As CT learns from its customers, more and more
of them seem to prefer or rather are forced to do request overrides for
specific requests.

Additionally, there is nuanced behavior that CT would need to decide to determine
the appropriate behavior when a client is configured with a metrics worker and
supplied with a metrics worker at the API call site.
CT would need to settle on this behavior regardless of making it optional, but it
allows CT to get metrics into the hands of customers much faster.

The DB-ESDK is the exception.
Customers call the AWS SDK's DynamoDB operations directly,
so the DB-ESDK has no call site where a Metrics Worker could be passed.
The DB-ESDK MUST accept the Metrics Worker as an optional field
of each of its table configurations.
See [DB-ESDK](#db-esdk).

### Issue 1: How are records from different layers tied to one request?

The client measures the whole operation,
but the CMM and keyring make the calls customers ask about,
such as AWS KMS calls and cache lookups.
Records from every layer must be tied to the same request,
and concurrent requests through one Metrics Worker must not mix.

#### Pass a record ID in every input

Every input that gets `metricsWorker` also gets an optional record ID.
The client takes the record ID from the customer or generates one,
and every layer passes it on each call to the Metrics Worker.
The Metrics Worker keeps a map from record ID to the records received for it,
and writes a request's records when the client calls `Flush` with its record ID.

This makes the Metrics Worker stateful.
One Metrics Worker is shared by every concurrent request,
so the map must be locked,
and it needs a memory bound,
because nothing removes a transaction that is never flushed.
A transaction is never flushed when the operation is cancelled,
when a component panics,
or when a caller other than the client records with a record ID and never flushes it.
Its records stay in the map until `Shutdown`.

It also adds two fields to every CMM and keyring input,
and both must be forwarded together.
A layer, including a customer's custom keyring,
that forwards the Metrics Worker but not the record ID
does not fail.
Its records are written as separate documents,
without the request's other records.

#### Pass a request-scoped Metrics Record (recommended)

The Metrics Worker vends one Metrics Record per request,
and the request's records are made on that object instead of being keyed by a record ID in a shared map.

- The Metrics Worker has two operations: `NewRecord` and `Shutdown`.
- `NewRecord` returns a Metrics Record.
  It optionally takes a record ID, such as the customer's request ID,
  and the Metrics Record carries it.
- A Metrics Record has `AddTime`, `AddCount`, `AddProperty`, and `Close`.
  None of them take a record ID.
- The client calls `NewRecord` at the start of each customer-facing call,
  passes the Metrics Record to downstream components,
  and calls `Close` when the operation completes, whether it succeeds or fails.
- CMMs and keyrings record on the Metrics Record they receive.
  They do not close a Metrics Record they did not create.
- `Close` writes the record.
  Calls on a Metrics Record after `Close` do nothing.

```mermaid
sequenceDiagram
    participant Customer
    participant Client
    participant CMM
    participant Keyring
    participant Worker as Customer's Metrics Worker
    participant Record as Metrics Record
    Customer->>Client: Encrypt(..., metricsWorker)
    Client->>Worker: NewRecord()
    Worker-->>Client: record
    Client->>CMM: GetEncryptionMaterials(..., record)
    CMM->>Record: AddCount("CacheMiss", 1)
    CMM->>Keyring: OnEncrypt(..., record)
    Keyring->>Record: AddTime("KmsLatency", 11)
    Client->>Record: Close()
    Client->>Customer: result
```

The Metrics Worker becomes stateless.
It holds no records between calls.
Each request's records live in its own Metrics Record,
which the client creates and closes.
So the Metrics Worker needs no map, no lock shared across requests, and no memory bound,
and the memory held for records is bounded by the number of operations in progress.
The record ID is given once, to `NewRecord`, and travels inside the Metrics Record.
No layer below the client sees it, sets it, or forwards it,
so the rules about generating and validating it apply only to the Metrics Worker.

The API is simpler.
Every CMM and keyring input gets one new field, the Metrics Record,
instead of `metricsWorker` and a record ID.
A layer cannot forward one without the other,
so the failure where a layer's records are silently split from the request
cannot happen.
A layer that forwards nothing loses its downstream records under either option.

A request whose operation is cancelled or panics
no longer leaves records behind in a shared map.
In languages that run code when an object is dropped, such as Rust,
the Metrics Record can close itself and record that the operation was cancelled.
In languages with garbage collection,
an unclosed Metrics Record is lost rather than held until `Shutdown`.

A Metrics Worker that wraps an EMF library works the same way under either option.
In both, the worker builds a request's documents when the request ends
(on `Flush` with a record ID, on `Close` for a Metrics Record),
and the EMF library writes them.
Only where the request's records are kept changes.

A customer whose service already has a per-request metrics object
can return a child of it from `NewRecord`,
so the library's records land in the same document as the service's.
With a record ID in every input, that customer's Metrics Worker
must map each record ID to the right per-request object.

The costs are:

- The model has two interfaces instead of one,
  and an operation on the Metrics Worker returns a Metrics Record.
  A customer who writes their own Metrics Worker implements both.
- The client must close the Metrics Record on every path,
  the same obligation it has to call `Flush` with a record ID.
- A Metrics Record is shared by the layers of one request,
  so it must be safe to use when a layer records from another thread or async task.

|                                           | Record ID in every input                           | Metrics Record                    |
| ----------------------------------------- | -------------------------------------------------- | --------------------------------- |
| New fields on each CMM and keyring input  | Two                                                | One                               |
| Per-request state in the Metrics Worker   | A map of open transactions, locked across requests | None                              |
| Memory bound                              | Must be enforced by the Metrics Worker             | Bounded by operations in progress |
| A layer forwards only part of the context | Records split into separate documents              | Not possible                      |
| Customer's own request ID                 | Passed through every layer                         | Given once to `NewRecord`         |
| Cancelled or panicked operation           | Records held until `Shutdown`                      | Record closed on drop, or lost    |
| Interfaces in the model                   | One                                                | Two                               |

#### Return records in each layer's output

Each CMM and keyring returns the records it made in its output,
and the client sends them to the Metrics Worker at the end of the operation.
The Metrics Worker does not need to group records by ID.

This is rejected because a failed call returns an error, not an output,
so the records of the calls that fail are lost.
Those are the records customers most need.

#### Write each record as soon as it is made

The Metrics Worker writes every record immediately, as its own document.
The Metrics Worker does not need to group records by ID and holds no state.

This is rejected because records from one request are no longer in one document.
A keyring's records carry none of the request's dimensions,
such as the operation and its result,
and counts made several times in one request are not summed.

#### Keep the current request in thread-local or task-local storage

The client stores the current request where any layer can find it,
so inputs need no new field.

This is rejected because the request is lost
when work moves to another thread or async task,
and several of the supported languages have no equivalent.

## Appendix

The following API changes are not complete. These changes assume that the new optional parameter
is supplied to any additional downstream consumer that may or may not be listed here.

### MPL

#### Metrics Worker and Metrics Record

The MPL defines both interfaces,
so that every library and every customer implementation shares them.
The inputs and outputs of each operation are omitted here.

```diff
namespace aws.cryptography.materialProviders

use aws.polymorph#reference
use aws.polymorph#extendable

+@extendable
+resource MetricsWorker {
+  operations: [NewRecord, Shutdown]
+}
+
+@reference(resource: MetricsWorker)
+structure MetricsWorkerReference {}
+
+operation NewRecord {
+  input: NewRecordInput,
+  output: NewRecordOutput,
+}
+
+structure NewRecordInput {
+  recordId: MetricsRecordId
+}
+
+structure NewRecordOutput {
+  @required
+  metricsRecord: MetricsRecordReference
+}
+
+@extendable
+resource MetricsRecord {
+  operations: [AddTime, AddCount, AddProperty, Close]
+}
+
+@reference(resource: MetricsRecord)
+structure MetricsRecordReference {}
```

#### CMM Operations

```diff
namespace aws.cryptography.materialProviders

use aws.polymorph#reference
use aws.polymorph#positional
use aws.polymorph#extendable
use aws.polymorph#javadoc
...
structure GetEncryptionMaterialsInput {
  //= aws-encryption-sdk-specification/framework/cmm-interface.md#encryption-materials-request
  //= type=implication
  //# The encryption materials request MUST include the following:
  //#
  //# - [Encryption Context](structures.md#encryption-context)
  //#   - The encryption context provided MAY be empty.
  //# - [Commitment Policy](./commitment-policy.md#supported-commitment-policy-enum)

  @required
  encryptionContext: EncryptionContext,

  @required
  commitmentPolicy: CommitmentPolicy,

  //= aws-encryption-sdk-specification/framework/cmm-interface.md#encryption-materials-request
  //= type=implication
  //# The encryption request MAY include the following:
  //#
  //# - [Algorithm Suite Id](algorithm-suites.md#algorithm-suite-id)
  //# - Required Encryption Context Keys - a set of strings.
  //# - Max Plaintext Length
  //#   - This value represents the maximum length of the plaintext to be encrypted
  //#     using the returned materials.
  //#     The length of the plaintext to be encrypted MUST not be larger than this value.

  algorithmSuiteId: AlgorithmSuiteId,

  maxPlaintextLength: Long,

  requiredEncryptionContextKeys: EncryptionContextKeys,

+ metricsRecord: aws.cryptography.materialProviders#MetricsRecordReference
}
...
structure DecryptMaterialsInput {
//= aws-encryption-sdk-specification/framework/cmm-interface.md#decrypt-materials-request
//= type=implication
//# The decrypt materials request MUST include the following:
//#
//# - [Algorithm Suite Id](algorithm-suites.md#algorithm-suite-id)
//# - [Commitment Policy](./commitment-policy.md#supported-commitment-policy-enum)
//# - [Encrypted Data Keys](structures.md#encrypted-data-keys)
//# - [Encryption Context](structures.md#encryption-context)
//#   - The encryption context provided MAY be empty.

  @required
  algorithmSuiteId: AlgorithmSuiteId,

  @required
  commitmentPolicy: CommitmentPolicy,

  @required
  encryptedDataKeys: EncryptedDataKeyList,

  @required
  encryptionContext: EncryptionContext,

  //= aws-encryption-sdk-specification/framework/cmm-interface.md#decrypt-materials-request
  //= type=implication
  //# The decrypt materials request MAY include the following:
  //#
  //# - [Reproduced Encryption Context](structures.md#encryption-context)

  reproducedEncryptionContext: EncryptionContext,

+ metricsRecord: aws.cryptography.materialProviders#MetricsRecordReference
}
```

#### Keyring Operations

```diff
namespace aws.cryptography.materialProviders

use aws.polymorph#reference
use aws.polymorph#positional
use aws.polymorph#extendable
use aws.polymorph#javadoc

use com.amazonaws.kms#EncryptionAlgorithmSpec
use aws.cryptography.materialProviders#CacheType

@extendable
resource Keyring {
  operations: [OnEncrypt, OnDecrypt]
}

// Keyring Structures

@reference(resource: Keyring)
structure KeyringReference {}
...
// Keyring Operations

//= aws-encryption-sdk-specification/framework/keyring-interface.md#onencrypt
//= type=implication
//# This interface MUST take [encryption materials](structures.md#encryption-materials) as input.
operation OnEncrypt {
  input: OnEncryptInput,
  output: OnEncryptOutput,
}

structure OnEncryptInput {
  @required
  materials: EncryptionMaterials,

+ metricsRecord: aws.cryptography.materialProviders#MetricsRecordReference
}

structure OnEncryptOutput {
  @required
  materials: EncryptionMaterials
}

//= aws-encryption-sdk-specification/framework/keyring-interface.md#ondecrypt
//= type=implication
//# This interface MUST take [decryption materials](structures.md#decryption-materials) and
//# a list of [encrypted data keys](structures.md#encrypted-data-key) as input.
operation OnDecrypt {
  input: OnDecryptInput,
  output: OnDecryptOutput,
}

structure OnDecryptInput {
  @required
  materials: DecryptionMaterials,

  @required
  encryptedDataKeys: EncryptedDataKeyList,

+ metricsRecord: aws.cryptography.materialProviders#MetricsRecordReference
}

structure OnDecryptOutput {
  @required
  materials: DecryptionMaterials
}
...
```

### DB-ESDK

The DB-ESDK intercepts DynamoDB operations through the AWS SDK's DynamoDB client,
so customers never call a DB-ESDK operation where a Metrics Worker could be passed.
Instead, the Metrics Worker is an optional field in three configurations.
Each one is a way a customer configures a table, so each needs the field.

#### DynamoDbTableEncryptionConfig

The table configuration for the DynamoDB client interceptor.
Customers using the low-level DynamoDB client set it directly,
and the Enhanced Client configuration is converted into it.

```diff
structure DynamoDbTableEncryptionConfig {
  @required
  logicalTableName: String,

  @required
  partitionKeyName: KeySchemaAttributeName,
  sortKeyName: KeySchemaAttributeName,
  ...
  keyring: KeyringReference,
  cmm: CryptographicMaterialsManagerReference,

  legacyOverride: LegacyOverride,
  plaintextOverride: PlaintextOverride,

+ metricsWorker: aws.cryptography.materialProviders#MetricsWorkerReference
}
```

#### DynamoDbItemEncryptorConfig

The configuration of the DynamoDB Item Encryptor.
Customers can create an Item Encryptor directly and call EncryptItem and DecryptItem.
The interceptor also creates an Item Encryptor for each table
by copying fields from the `DynamoDbTableEncryptionConfig`.
That copy MUST include `metricsWorker`.

```diff
structure DynamoDbItemEncryptorConfig {
  @required
  logicalTableName: String,

  @required
  partitionKeyName: KeySchemaAttributeName,
  sortKeyName: KeySchemaAttributeName,
  ...
  keyring: KeyringReference,
  cmm: CryptographicMaterialsManagerReference,

  legacyOverride: LegacyOverride,
  plaintextOverride: PlaintextOverride,

+ metricsWorker: aws.cryptography.materialProviders#MetricsWorkerReference
}
```

#### DynamoDbEnhancedTableEncryptionConfig (Java)

The table configuration for the AWS SDK for Java Enhanced Client.
It has no Smithy model.
`DynamoDbEnhancedClientEncryption` converts it into a `DynamoDbTableEncryptionConfig`,
and that conversion MUST copy the Metrics Worker.

```diff
public class DynamoDbEnhancedTableEncryptionConfig {
  private final String logicalTableName;
  private final List<TableSchema<?>> schemaOnEncrypt;
  ...
  private final Keyring keyring;
  private final CryptographicMaterialsManager cmm;
  private final LegacyOverride legacyOverride;
  private final PlaintextOverride plaintextOverride;
  private final DBEAlgorithmSuiteId algorithmSuiteId;
+ private final IMetricsWorker metricsWorker;
  ...
}
```

For each transaction, the DB-ESDK calls NewRecord on the table's Metrics Worker
and passes the Metrics Record to the CMM and keyring,
as described in [Transactions](#transactions).

#### Per-request record ID

Each language's AWS SDK has its own way to attach a value to one request
without sending it to the service.
In the AWS SDK for Java 2.x, a request's override configuration can carry execution attributes,
and the SDK merges them into the `ExecutionAttributes` that every interceptor receives for that request.
The DB-ESDK for Java would publish an execution attribute for the record ID
and read it in its interceptor:

```java
// Published by the DB-ESDK
public static final ExecutionAttribute<String> METRICS_RECORD_ID =
    new ExecutionAttribute<>("DbEsdkMetricsRecordId");

// Set by the customer for one request
ddb.putItem(PutItemRequest.builder()
    .tableName("orders")
    .item(item)
    .overrideConfiguration(o -> o.putExecutionAttribute(
        DynamoDbEncryptionExecutionAttribute.METRICS_RECORD_ID, requestId))
    .build());
```

A customer whose request ID lives in thread-local context, such as a logging MDC,
can copy it into this execution attribute with their own interceptor in `beforeExecution`.

In Java, DynamoDB's request ID is available from `responseMetadata().requestId()` on a response
and from `requestId()` on an `AwsServiceException`.

The equivalent mechanisms in the other languages have not been chosen yet.

### S3EC

The S3EC does not have a smithy model, but its Java implementation
is the canonical implementation that the other language implementations
should base their implementations off of.

#### S3EncryptionClient

```diff
@Override
public PutObjectResponse putObject(PutObjectRequest putObjectRequest, RequestBody requestBody)
        throws AwsServiceException, SdkClientException {
          ...
}

+ public PutObjectResponse putObject(PutObjectRequest putObjectRequest, RequestBody requestBody, IMetricsWorker metricsWorker, String metricsRecordId)
+        throws AwsServiceException, SdkClientException {
+          ...
+          ## Call NewRecord on the IMetricsWorker and pass the IMetricsRecord to the pipeline
+}
...

@Override
public <T> T getObject(GetObjectRequest getObjectRequest,
                        ResponseTransformer<GetObjectResponse, T> responseTransformer)
        throws AwsServiceException, SdkClientException {
          ...
}

+public <T> T getObject(GetObjectRequest getObjectRequest,
+                        ResponseTransformer<GetObjectResponse, T> responseTransformer,
+                        IMetricsWorker metricsWorker,
+                        String metricsRecordId)
+        throws AwsServiceException, SdkClientException {
+          ...
+          ## Call NewRecord on the IMetricsWorker and pass the IMetricsRecord to the pipeline
+}
```

#### GetEncryptedObjectPipeline

```diff
...
public class GetEncryptedObjectPipeline {
    private final S3AsyncClient _s3AsyncClient;
    private final CryptographicMaterialsManager _cryptoMaterialsManager;
    private final boolean _enableLegacyUnauthenticatedModes;
    private final boolean _enableDelayedAuthentication;
    private final long _bufferSize;
    private final InstructionFileConfig _instructionFileConfig;
    private final CommitmentPolicy _commitmentPolicy;
+   private final IMetricsRecord _metricsRecord;

    public static Builder builder() {
        return new Builder();
    }

    private GetEncryptedObjectPipeline(Builder builder) {
        this._s3AsyncClient = builder._s3AsyncClient;
        this._cryptoMaterialsManager = builder._cryptoMaterialsManager;
        this._enableLegacyUnauthenticatedModes = builder._enableLegacyUnauthenticatedModes;
        this._enableDelayedAuthentication = builder._enableDelayedAuthentication;
        this._bufferSize = builder._bufferSize;
        this._instructionFileConfig = builder._instructionFileConfig;
        this._commitmentPolicy = builder._commitmentPolicy;
+       this._metricsRecord = builder._metricsRecord;
    }
    ...
}
```

#### PutEncryptedObjectPipeline

```diff
...
public class PutEncryptedObjectPipeline {
  final private S3AsyncClient _s3AsyncClient;
  final private CryptographicMaterialsManager _cryptoMaterialsManager;
  final private AsyncContentEncryptionStrategy _asyncContentEncryptionStrategy;
  final private ContentMetadataEncodingStrategy _contentMetadataEncodingStrategy;
  final private AlgorithmSuite _encryptionAlgorithm;
+  final private IMetricsRecord _metricsRecord;

  public static Builder builder() {
      return new Builder();
  }

  private PutEncryptedObjectPipeline(Builder builder) {
      this._s3AsyncClient = builder._s3AsyncClient;
      this._cryptoMaterialsManager = builder._cryptoMaterialsManager;
      this._asyncContentEncryptionStrategy = builder._asyncContentEncryptionStrategy;
      this._contentMetadataEncodingStrategy = builder._contentMetadataEncodingStrategy;
      this._encryptionAlgorithm = builder._encryptionAlgorithm;
+     this._metricsRecord = builder._metricsRecord;
  }
...
}
```

#### Keyring

```diff
package software.amazon.encryption.s3.materials;

import java.util.List;
public interface Keyring {
    EncryptionMaterials onEncrypt(final EncryptionMaterials materials);
+   EncryptionMaterials onEncrypt(final EncryptionMaterials materials, final IMetricsRecord metricsRecord);
    DecryptionMaterials onDecrypt(final DecryptionMaterials materials, final List<EncryptedDataKey> encryptedDataKeys);
+   DecryptionMaterials onDecrypt(final DecryptionMaterials materials, final List<EncryptedDataKey> encryptedDataKeys, final IMetricsRecord metricsRecord);
}
```

#### CryptographicMaterialsManager

```diff
package software.amazon.encryption.s3.materials;

public interface CryptographicMaterialsManager {
    EncryptionMaterials getEncryptionMaterials(EncryptionMaterialsRequest request);
+   EncryptionMaterials getEncryptionMaterials(EncryptionMaterialsRequest request, IMetricsRecord metricsRecord);
    DecryptionMaterials decryptMaterials(DecryptMaterialsRequest request);
+   DecryptionMaterials decryptMaterials(DecryptMaterialsRequest request, IMetricsRecord metricsRecord);
}
```
