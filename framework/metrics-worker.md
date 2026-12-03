[//]: # "Copyright Amazon.com Inc. or its affiliates. All Rights Reserved."
[//]: # "SPDX-License-Identifier: CC-BY-SA-4.0"

# Metrics Worker Interface

## Version

1.0.0

### Changelog

- 1.0.0
  - Initial record

## Overview

Metrics Workers are responsible for publishing observability data to a destination.

This document specifies two interfaces:

- The [Metrics Worker](#metrics-worker-interface) creates one [Metrics Record](#metrics-record-interface) per request.
- The [Metrics Record](#metrics-record-interface) collects the measurements of one request
  and publishes them when it is closed.

Every Metrics Worker MUST implement the Metrics Worker interface,
and every Metrics Record it returns MUST implement the Metrics Record interface.

## Definitions

### Conventions used in this document

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL"
in this document are to be interpreted as described in [RFC 2119](https://tools.ietf.org/html/rfc2119).

### label

An input value to a Metrics Record
that is used as an attribute name to aggregate measurements.
A label can be used to add a dimension to the Metrics Record.

The label MUST be a string value.

A label MUST contain 1 to 255 printable ASCII characters
and MUST NOT contain only whitespace.

### milliseconds

An input value to a Metrics Record
that is a length of time in milliseconds.

The milliseconds value MUST be a non-negative, finite double value.
It MAY have a fractional part, so that a time shorter than one millisecond is not recorded as 0.

### count

An input value to a Metrics Record
that is a number of occurrences of an event.

The count MUST be a long value.

### value

An input value to a Metrics Record
that attaches context to a particular label.

The value MUST be a string value.

### recordId

An optional input value to [NewRecord](#newrecord)
that identifies the request a Metrics Record belongs to,
for example the caller's own request ID.

The recordId MUST be a string value.

A recordId MUST contain 1 to 255 printable ASCII characters
and MUST NOT contain only whitespace.

### open and closed

A Metrics Record is open from the time [NewRecord](#newrecord) returns it
until [Close](#close) is first called on it.
After that, it is closed.

## Supported Metrics Workers

- [EMF Metrics Worker](emf-metrics-worker.md)

Note: A user could create their own custom Metrics Worker.

## Metrics Worker Interface

The Metrics Worker interface MUST support the following behaviors:

- [NewRecord](#newrecord)
- [Shutdown](#shutdown)

Every behavior of a Metrics Worker MUST be safe to call concurrently from multiple threads or async tasks,
because one Metrics Worker is shared by every concurrent request.

A Metrics Worker SHOULD NOT hold any state for a request
after it has returned that request's Metrics Record.

### NewRecord

This interface MAY take a [recordId](#recordid) as input.

If a valid recordId is supplied,
the Metrics Record SHOULD identify the measurements it publishes with that recordId.
If no recordId is supplied, or the supplied recordId is not valid,
the Metrics Worker MAY identify the Metrics Record by other means, such as an identifier it generates.
An invalid recordId MUST NOT cause NewRecord to fail.

This interface MUST return a [Metrics Record](#metrics-record-interface).

Each call MUST return a new Metrics Record that is open.
A Metrics Record MUST NOT be returned by more than one call to NewRecord.

NewRecord SHOULD NOT perform I/O.

### Shutdown

This interface takes no input.

Used to signal that the Metrics Worker will receive no more calls,
so it can release what it holds, such as connections or background threads.

After Shutdown returns, NewRecord MUST return a Metrics Record whose behaviors do nothing.

Shutdown does not close Metrics Records that are still open.

## Metrics Record Interface

The Metrics Record interface MUST support the following behaviors:

- [AddTime](#addtime)
- [AddCount](#addcount)
- [AddProperty](#addproperty)
- [Close](#close)

Every behavior of a Metrics Record MUST be safe to call concurrently from multiple threads or async tasks,
because the layers of one request may record from different threads or async tasks.

While a Metrics Record is open, AddTime, AddCount, and AddProperty add to the measurements it holds.
After a Metrics Record is closed, every behavior MUST do nothing.

A Metrics Record MAY drop a measurement, for example when it reaches a memory bound.
Dropping a measurement is not an error.

### AddTime

This interface MUST take a [label](#label) and a [milliseconds](#milliseconds) value as input.

Used to record one time value for a metric name.
Each recorded value MUST be kept as a separate value, not summed,
so that statistics such as percentiles can be computed over them.

### AddCount

This interface MUST take a [label](#label) and a [count](#count) as input.

Used to aggregate a sum from multiple count values with the same metric name.

### AddProperty

This interface MUST take a [label](#label) and a [value](#value) as input.

Used to add context/metadata in the form of a key-value pair to the Metrics Record.

### Close

This interface takes no input.

Used to signal that no more measurements will be added to the Metrics Record,
so it can publish the measurements it holds.

A call to AddTime, AddCount, or AddProperty that runs concurrently with Close
MUST either be included in what Close publishes or be dropped.
It MUST NOT be published in part.

Close SHOULD NOT block the calling thread on I/O.
If Close is called from code that runs when an object is dropped or destroyed,
Close MUST NOT block.

## Caller Requirements

A caller MUST use one Metrics Record for one request only.

The caller that calls NewRecord MUST call Close on the Metrics Record it received,
whether its operation succeeds or fails.
A caller MUST NOT call Close on a Metrics Record it did not create.

A caller MUST NOT use one label with more than one of AddTime, AddCount, and AddProperty
on the same Metrics Record.

## Security Considerations

A Metrics Worker publishes to a destination outside the library's control,
such as a log file, standard output, or a remote service.
Any value passed to a Metrics Record is readable by anyone who can read that destination.

Callers of this interface MUST NOT pass a plaintext, a data key,
or any other secret as a [label](#label), a [value](#value), or a [recordId](#recordid).

Callers of this interface MUST NOT pass an [encryption context](structures.md#encryption-context) key or value
as a [label](#label), a [value](#value), or a [recordId](#recordid),
because the encryption context is customer data.

A [label](#label) SHOULD name a measurement the library defines
rather than a value taken from the request,
so that the number of distinct labels a destination sees
does not grow with the number of requests.

## Proposed Smithy model

```smithy
namespace aws.cryptography.materialProviders

use aws.polymorph#reference
use aws.polymorph#positional
use aws.polymorph#extendable
use aws.polymorph#javadoc

@extendable
resource MetricsWorker {
  operations: [
    NewRecord,
    Shutdown
  ]
}

@extendable
resource MetricsRecord {
  operations: [
    AddTime,
    AddCount,
    AddProperty,
    Close
  ]
}

// Metrics Structures

@reference(resource: MetricsWorker)
structure MetricsWorkerReference {}

@reference(resource: MetricsRecord)
structure MetricsRecordReference {}

// The @pattern trait covers the printable ASCII range a label is limited to.
// "MUST NOT contain only whitespace" is not expressible as a pattern over that
// same range, so an implementation enforces that part when it validates input.
@length(min: 1, max: 255)
@pattern("^[\\x20-\\x7E]+$")
string MetricsLabel

// Same constraints as MetricsLabel.
@length(min: 1, max: 255)
@pattern("^[\\x20-\\x7E]+$")
string MetricsRecordId

// "Finite" is not expressible as a Smithy trait,
// so an implementation enforces it when it validates input.
@range(min: 0)
double NonNegativeDouble

// Metrics Worker Operations

//= aws-encryption-sdk-specification/framework/metrics-worker.md#newrecord
//= type=implication
//# This interface MUST return a [Metrics Record](#metrics-record-interface).
operation NewRecord {
  input: NewRecordInput,
  output: NewRecordOutput,
}

@javadoc("Inputs for creating a Metrics Record.")
structure NewRecordInput {
  @javadoc("An identifier for the request this Metrics Record belongs to, such as the caller's request ID.")
  recordId: MetricsRecordId
}

@positional
@javadoc("Outputs for creating a Metrics Record.")
structure NewRecordOutput {
  @required
  @javadoc("A new, open Metrics Record for one request.")
  metricsRecord: MetricsRecordReference
}

operation Shutdown {
  input: ShutdownInput,
  output: ShutdownOutput,
}

structure ShutdownInput {}

structure ShutdownOutput {}

// Metrics Record Operations

//= aws-encryption-sdk-specification/framework/metrics-worker.md#addtime
//= type=implication
//# This interface MUST take a [label](#label) and a [milliseconds](#milliseconds) value as input.
operation AddTime {
  input: AddTimeInput,
  output: AddTimeOutput,
}

@javadoc("Inputs for recording one time value.")
structure AddTimeInput {
  @required
  @javadoc("The name of the metric this value belongs to.")
  label: MetricsLabel,

  @required
  @javadoc("The length of time in milliseconds.")
  milliseconds: NonNegativeDouble
}

structure AddTimeOutput {}

//= aws-encryption-sdk-specification/framework/metrics-worker.md#addcount
//= type=implication
//# This interface MUST take a [label](#label) and a [count](#count) as input.
operation AddCount {
  input: AddCountInput,
  output: AddCountOutput,
}

@javadoc("Inputs for recording a count to sum.")
structure AddCountInput {
  @required
  @javadoc("The name of the metric this count belongs to.")
  label: MetricsLabel,

  @required
  @javadoc("The number of occurrences to add to the metric's sum.")
  count: Long
}

structure AddCountOutput {}

//= aws-encryption-sdk-specification/framework/metrics-worker.md#addproperty
//= type=implication
//# This interface MUST take a [label](#label) and a [value](#value) as input.
operation AddProperty {
  input: AddPropertyInput,
  output: AddPropertyOutput,
}

@javadoc("Inputs for attaching context to a label.")
structure AddPropertyInput {
  @required
  @javadoc("The name this context is attached to.")
  label: MetricsLabel,

  @required
  @javadoc("The context attached to the label.")
  value: String
}

structure AddPropertyOutput {}

operation Close {
  input: CloseInput,
  output: CloseOutput,
}

structure CloseInput {}

structure CloseOutput {}

// Metrics Worker Constructors

@positional
@javadoc("Outputs for creating a Metrics Worker.")
structure CreateMetricsWorkerOutput {
  @required
  @javadoc("The created Metrics Worker.")
  metricsWorker: MetricsWorkerReference
}
```
