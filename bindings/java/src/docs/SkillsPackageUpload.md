
# SkillsPackageUpload

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**architectures** | [**List&lt;Architecture&gt;**](Architecture.md) |  |  [optional]
**cdnUrl** | **String** |  |  [optional]
**changelog** | **String** | The changes in this version of the skill or plugin, stored as the package&#39;s release notes. |  [optional]
**checksumMd5** | **String** |  |  [optional]
**checksumSha1** | **String** |  |  [optional]
**checksumSha256** | **String** |  |  [optional]
**checksumSha512** | **String** |  |  [optional]
**dependenciesChecksumMd5** | **String** | A checksum of all of the package&#39;s dependencies. |  [optional]
**dependenciesUrl** | **String** |  |  [optional]
**description** | **String** | A textual description of this package. |  [optional]
**displayName** | **String** |  |  [optional]
**displaySource** | **String** | Where the package originated, for example: &#39;upstream&#39; (proxied/cached from a configured upstream), &#39;connected_repository&#39; (blended in from a connected target repository), or &#39;manual_upload&#39; (uploaded directly to Cloudsmith). |  [optional]
**distro** | [**Distribution**](Distribution.md) |  |  [optional]
**distroVersion** | [**DistributionVersion**](DistributionVersion.md) |  |  [optional]
**downloads** | **java.math.BigInteger** |  |  [optional]
**epoch** | **java.math.BigInteger** | The epoch of the package version (if any). |  [optional]
**extension** | **String** |  |  [optional]
**filename** | **String** |  |  [optional]
**files** | [**List&lt;PackageFile&gt;**](PackageFile.md) |  |  [optional]
**format** | **String** |  |  [optional]
**formatUrl** | **String** |  |  [optional]
**freeableStorage** | **java.math.BigInteger** | Amount of storage that will be freed if this package is deleted |  [optional]
**fullyQualifiedName** | **String** |  |  [optional]
**identifierPerm** | **String** | Unique and permanent identifier for the package. |  [optional]
**identifiers** | **Map&lt;String, String&gt;** | Return a map of identifier field names and their values. |  [optional]
**indexed** | **Boolean** |  |  [optional]
**isCancellable** | **Boolean** |  |  [optional]
**isCopyable** | **Boolean** |  |  [optional]
**isDeleteable** | **Boolean** |  |  [optional]
**isDownloadable** | **Boolean** |  |  [optional]
**isHidden** | **Boolean** |  |  [optional]
**isMoveable** | **Boolean** |  |  [optional]
**isQuarantinable** | **Boolean** |  |  [optional]
**isQuarantined** | **Boolean** |  |  [optional]
**isResyncable** | **Boolean** |  |  [optional]
**isSecurityScannable** | **Boolean** | Deprecated. Whether the package can be scanned for vulnerabilities. |  [optional]
**isSyncAwaiting** | **Boolean** |  |  [optional]
**isSyncCompleted** | **Boolean** |  |  [optional]
**isSyncFailed** | **Boolean** |  |  [optional]
**isSyncInFlight** | **Boolean** |  |  [optional]
**isSyncInProgress** | **Boolean** |  |  [optional]
**license** | **String** | The license of this package. |  [optional]
**name** | **String** | The name of the skill or plugin: lowercase letters, digits and single hyphens, such as &#39;example-skill&#39;. When the package syncs, the name in its SKILL.md, or in .claude-plugin/plugin.json for a plugin, replaces this one. | 
**namespace** | **String** |  |  [optional]
**namespaceUrl** | **String** |  |  [optional]
**numFiles** | **java.math.BigInteger** |  |  [optional]
**originRepository** | **String** |  |  [optional]
**originRepositoryUrl** | **String** |  |  [optional]
**osiApproved** | **Boolean** | Whether the package&#39;s SPDX license is OSI-approved. |  [optional]
**packageType** | **java.math.BigInteger** | The type of package contents. |  [optional]
**policyViolated** | **Boolean** | Whether or not the package has violated any policy. |  [optional]
**rawLicense** | **String** | The raw license string. |  [optional]
**release** | **String** | The release of the package version (if any). |  [optional]
**releaseNotes** | **String** | The release notes for this package (if any). |  [optional]
**repository** | **String** |  |  [optional]
**repositoryUrl** | **String** |  |  [optional]
**securityScanCompletedAt** | [**OffsetDateTime**](OffsetDateTime.md) | Deprecated. The datetime the security scanning was completed. |  [optional]
**securityScanStartedAt** | [**OffsetDateTime**](OffsetDateTime.md) | Deprecated. The datetime the security scanning was started. |  [optional]
**securityScanStatus** | [**SecurityScanStatusEnum**](#SecurityScanStatusEnum) | Deprecated. The status of security scanning for the package. |  [optional]
**securityScanStatusUpdatedAt** | [**OffsetDateTime**](OffsetDateTime.md) | Deprecated. The datetime the security scanning status was updated. |  [optional]
**selfHtmlUrl** | **String** |  |  [optional]
**selfUrl** | **String** |  |  [optional]
**selfWebappUrl** | **String** |  |  [optional]
**signatureUrl** | **String** |  |  [optional]
**size** | **java.math.BigInteger** | The calculated size of the package. |  [optional]
**slug** | **String** | The public unique identifier for the package. |  [optional]
**slugPerm** | **String** |  |  [optional]
**spdxLicense** | **String** | The SPDX license identifier for this package. |  [optional]
**stage** | **java.math.BigInteger** | The synchronisation (in progress) stage of the package. |  [optional]
**stageStr** | **String** |  |  [optional]
**stageUpdatedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the package stage was updated at. |  [optional]
**status** | **java.math.BigInteger** | The synchronisation status of the package. |  [optional]
**statusReason** | **String** | A textual description for the synchronous status reason (if any |  [optional]
**statusStr** | **String** |  |  [optional]
**statusUpdatedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the package status was updated at. |  [optional]
**statusUrl** | **String** |  |  [optional]
**storePath** | **String** | Absolute store path for the package, including store hash and name. |  [optional]
**subtype** | **String** |  |  [optional]
**summary** | **String** | A one-liner synopsis of this package. |  [optional]
**syncFinishedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the package sync was finished at. |  [optional]
**syncProgress** | **java.math.BigInteger** | Synchronisation progress (from 0-100) |  [optional]
**tagsAutomatic** | [**Tags**](Tags.md) |  |  [optional]
**tagsImmutable** | [**Tags**](Tags.md) |  |  [optional]
**tagsStatic** | [**Map&lt;String, List&lt;String&gt;&gt;**](List.md) | All static tags on the package, grouped by context. Static tags are derived from the package&#39;s properties at request time and carry a &#39;context&#39; (rather than a tag type). Includes format-specific badges and the package&#39;s architecture, subtype, and extension. |  [optional]
**typeDisplay** | **String** |  |  [optional]
**uploadedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The date this package was uploaded. |  [optional]
**uploader** | **String** |  |  [optional]
**uploaderUrl** | **String** |  |  [optional]
**version** | **String** | The version of the skill or plugin: a complete semantic version, such as &#39;1.0.0&#39;, or a full git commit SHA. When a plugin syncs, the version in its .claude-plugin/plugin.json, if it has one, replaces this one. | 
**versionOrig** | **String** |  |  [optional]
**vulnerabilityScanResultsUrl** | **String** | Deprecated. The URL of the package&#39;s vulnerability scan results. |  [optional]


<a name="SecurityScanStatusEnum"></a>
## Enum: SecurityScanStatusEnum
Name | Value
---- | -----
AWAITING_SECURITY_SCAN | &quot;Awaiting Security Scan&quot;
SECURITY_SCANNING_IN_PROGRESS | &quot;Security Scanning in Progress&quot;
SCAN_DETECTED_VULNERABILITIES | &quot;Scan Detected Vulnerabilities&quot;
SCAN_DETECTED_NO_VULNERABILITIES | &quot;Scan Detected No Vulnerabilities&quot;
SECURITY_SCANNING_DISABLED | &quot;Security Scanning Disabled&quot;
SECURITY_SCANNING_FAILED | &quot;Security Scanning Failed&quot;
SECURITY_SCANNING_SKIPPED | &quot;Security Scanning Skipped&quot;
SECURITY_SCANNING_NOT_SUPPORTED | &quot;Security Scanning Not Supported&quot;



