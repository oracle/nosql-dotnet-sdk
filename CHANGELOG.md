# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/).

## Unreleased

**Added**

* Latest OCI region codes

## [6.0.0]

**Added**

* Latest OCI region codes
* Added on-premises query protocol V6 support, including same-store UNION ALL
  query plans and V6 iterators.
* Added server-generated creation-time metadata to Get, Put, Delete, and
  WriteMany results when returned by the service.
* Added last-write metadata support for Put, Delete, DeleteRange,
  WriteMany/PutMany/DeleteMany and write queries, including validation and
  response fields for returned existing-row metadata. Write requests expose
  their last-write metadata.
* Added StatsControl for configuring, collecting, logging and handling client
  statistics, including request and query statistics.
* Added per-store topology caching for queries through proxies serving
  multiple stores, while preserving legacy topology support. Advanced queries
  retain their store's topology across batches. PrepareQueryException instructs
  the caller to prepare again if the required topology is unavailable or a
  protocol downgrade cannot preserve the prepared statement's store identity.

**Changed**

* The SDK now requires .NET 8.0 or later and targets .NET 8.0, 9.0, and
  10.0. Applications targeting an earlier .NET version must retarget before
  upgrading the SDK.
* Hardened retries for state-changing requests when a network failure leaves
  the operation's outcome uncertain.
* Require IMDSv2 for instance metadata and validate security token key binding.
  OKE workload authentication now verifies hostnames, and cached signatures
  are checked against the current delegated-user token.
* Deprecated RowVersion.Bytes. Row versions are opaque; use RowVersion with
  conditional operations rather than comparing serialized representations.
* ServiceResponseException exposes the response body through ResponseMessage
  rather than including it in the exception message.

**Fixed**

* Corrected query field navigation through arrays and null values, and
  aggregation behavior for COUNT and ARRAY_COLLECT. Corrected iterator
  lifecycle and continuation handling for V6 and UNION query plans.
* Corrected IAM signing for requests using methods and paths other than the
  standard data request, and updated PEM certificate parsing for newer .NET
  runtimes.

## [5.2.3]

**Changed**

* Option "ReturnExisting" for put and delete operations will now take affect
on success of the operation as well as on failure. If ReturnExisting is set to
true in options and the operation was successful, the information about the
existing row if any, including its value, version and modification time, will
be returned. This information represents the row as it was before the
operation took place: the row before having been modified by put operation or
the row before having been deleted by delete operation.

- Put and Put if-present can return the existing row when
PutOptions.ReturnExisting is set to true and row already exists.
- Delete can return the deleted row when DeleteOptions.ReturnExisting is set
to true.

**Added**

* New cloud OCI region codes

## [5.2.2]

**Added**

* New regions for cloud service: uky, xsp
* Cloud only: added OKE workload identity authentication support
 - added support for new configuration properties in IAMAuthorizationProvider:
UseOKEWorkloadIdentity, ServiceAccountTokenFile
 - added new methods in IAMAuthorizationProvider:
CreateWithOKEWokloadIdentity, CreateWithOKEWorkloadIdentityAndTokenFile
 - added public class InstanceMetadataClient that enables to get the instance
region via GetRegionAsync method

**Changed**

* Allow internal query protocol version negotiation.
* Modified internal query processing to support elasticity operations.

## [5.2.1]

**Added**

* Cloud only: added support for Global Active tables:
  - added new methods to NoSQLClient: AddReplicaAsync, DropReplicaAsync,
GetReplicaStatsAsync, WaitForLocalReplicaInitAsync
  - added new properties to TableResult: IsSchemaFrozen, IsReplicated,
IsLocalReplicaInitialized, Replicas
* Cloud only: support for session token-based authentication.
* Cloud only: support for using delegation token stored in file.
* Cloud only: unit tests for IAM authentication.
* Support for query array_collect and count(distinct) operators.
* On-prem only: allow to specify namespace as a configuration option or in
options for each operation.
* Public constructor and methods to access contents of RowVersion class in
order to use it with queries via row_version SQL function.
* New regions for cloud service: ozz, drs, tyo, ahu, dac, doh, izq

**Fixed**

* Fixed behavior of MIN, MAX and SUM aggregate functions according to SQL
for NoSQL spec.
* Fixed invalid sorting order between special and non-special values for
order by in descending mode.
* Fixed incorrect domain for OC22 realm

## [5.2.0]

**Added**

* New regions for cloud service: mty, str, beg, vll, yum

* Support for new, flexible wire protocol (V4) has been added. The previous
protocol is still supported for communication with servers that do not yet
support V4. The version negotation is internal and automatic; however, use
of new V4 features will not work at runtime when attempted with an older
server: options new to V4 will be ignored, result properties new to V4 will be
null or default and new APIs added in V4 will throw NotSupportedException.
The following new features or interfaces depend on the new protocol version:
 - added Durability to QueryOptions for queries that modify data
 - added pagination properties to TableUsageResult and GetTableUsageOptions
 - added new API GetTableUsageAsyncEnumerable to asynchronously iterate over
table usage records
 - added shard percent usage information to TableUsageResult
 - added IndexResult.FieldTypes to return the type information on an index on
a JSON field
 - added the ability to ask for and receive the schema of a query using
properties PrepareOptions.GetResultSchema and PreparedStatement.ResultSchema
 - Cloud only: added use of etags, defined tags and free-form tags in APIs
ExecuteTableDDLAsync and GetTableAsync (including their variants)
 - Cloud only: added new APIs SetTableTagsAsync and
SetTableTagsWithCompletionAsync to apply defined tags and free-form tags to a
table

**Fixed**

* Removed EOL target framework warnings from all projects, including samples.
* Fixed Region class comments spelling warnings.

## [5.1.5]

**Added**

* New regions for cloud service: ord, tiw, bgy, mxp, ork, snn,
  dus, dtm, sgu, ifp, gcn
* Support for WriteMany with multiple tables that share the same shard key.
Added new methods to WriteOperationCollection that take table name parameter.
In addition, added new WriteManyAsync method that does not take table name
parameter and expects table names be included in WriteOperationCollection
instance.

**Fixed**

* Fixed CS0419 warnings in doc comments.

## [5.1.4]

**Added**

* SetVariable methods in PreparedStatement to set bind variables by name and
by position in the query string.
* Support for rate limiting.
* Support for proxy V3 protocol including features such as on-demand tables,
durability and new result fields for row modification time.
* Added new regions for cloud service: mad, lin, cdg, qro, mtz, vcp, brs, ukb.

**Changed**

* Changed timeout handling for "with completion" table DDL and admin
operations to ensure that errors that are not related to completion of the
operation on the server side do not result in long waits.  Also, ensure that
elapsed time is reflected in subsequent HTTP request timeouts when the
operation is retried by the retry handler.
* Changed hash functions for DoubleValue and NumberValue to make sure that if
the values of different types are equal (as in Equals), they hash to the same
value.
* Allow values of type Number to be read as double if they are too large to
fit into into decimal.
* Changed SortIterator to use stable sort to be consistent across platform
SDKs.

**Fixed**

* Fixed an issue when using PrivateKeyPEM property for IAM authentication to
allow both Unix and Windows line endings in the PEM string.
* Fixed potential invalid timeout errors and make sure table state polling or
admin operation status polling do not run over timeout.
* Fixed erroneous min-max comparison in group iterator.
* Fixed erroneous returned result in group iterator when no aggregates are
present.
* Fixed unhandled exception in hash function for NumberValue.

## [5.1.3]

**Added**

* Added new regions for cloud service: jnb, wga, sin, mrs, arn, mct, auh.

**Fixed**

* Fixed a bug in IAMAuthorizationProvider where local time was used instead of
universal time to determine the validity of the signature causing the
connection to fail in some time zones.

## [5.1.2]

This is the initial release of Oracle NoSQL SDK for .NET.
