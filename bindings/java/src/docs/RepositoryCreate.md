
# RepositoryCreate

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**activeConnectionCount** | **java.math.BigInteger** | Number of active connections for the repository |  [optional]
**broadcastState** | [**BroadcastStateEnum**](#BroadcastStateEnum) | Broadcasting status of a repository. |  [optional]
**cdnUrl** | **String** | Base URL from which packages and other artifacts are downloaded. |  [optional]
**contentKind** | [**ContentKindEnum**](#ContentKindEnum) | The repository content kind determines whether this repository contains packages, or provides a distribution of packages from other repositories. You can only select the content kind at repository creation time. |  [optional]
**contextualAuthRealm** | **Boolean** | If checked, missing credentials for this repository where basic authentication is required shall present an enriched value in the &#39;WWW-Authenticate&#39; header containing the namespace and repository. This can be useful for tooling such as SBT where the authentication realm is used to distinguish and disambiguate credentials. |  [optional]
**copyOwn** | **Boolean** | If checked, users can copy any of their own packages that they have uploaded, assuming that they still have write privilege for the repository. This takes precedence over privileges configured in the &#39;Access Controls&#39; section of the repository, and any inherited from the org. |  [optional]
**copyPackages** | [**CopyPackagesEnum**](#CopyPackagesEnum) | This defines the minimum level of privilege required for a user to copy packages. Unless the package was uploaded by that user, in which the permission may be overridden by the user-specific copy setting. |  [optional]
**cosignSigningEnabled** | **Boolean** | When enabled, all pushed (or pulled from upstream) OCI packages and artifacts will be signed using cosign with the repository&#39;s ECDSA key. This generates a distinct cosign signature artifact per artifact. |  [optional]
**createdAt** | [**OffsetDateTime**](OffsetDateTime.md) |  |  [optional]
**defaultPrivilege** | [**DefaultPrivilegeEnum**](#DefaultPrivilegeEnum) | This defines the default level of privilege that all of your organization members have for this repository. This does not include collaborators, but applies to any member of the org regardless of their own membership role (i.e. it applies to owners, managers and members). Be careful if setting this to admin, because any member will be able to change settings. |  [optional]
**deleteOwn** | **Boolean** | If checked, users can delete any of their own packages that they have uploaded, assuming that they still have write privilege for the repository. This takes precedence over privileges configured in the &#39;Access Controls&#39; section of the repository, and any inherited from the org. |  [optional]
**deletePackages** | [**DeletePackagesEnum**](#DeletePackagesEnum) | This defines the minimum level of privilege required for a user to delete packages. Unless the package was uploaded by that user, in which the permission may be overridden by the user-specific delete setting. |  [optional]
**deletedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the repository was manually deleted at. |  [optional]
**description** | **String** | A description of the repository&#39;s purpose/contents. |  [optional]
**distributes** | **List&lt;String&gt;** | The repositories distributed through this repo. Adding repos here is only valid if the content_kind is DISTRIBUTION. |  [optional]
**dockerRefreshTokensEnabled** | **Boolean** | If checked, refresh tokens will be issued in addition to access tokens for Docker authentication. This allows unlimited extension of the lifetime of access tokens. |  [optional]
**ecdsaKeys** | [**List&lt;RepositoryEcdsaKey&gt;**](RepositoryEcdsaKey.md) |  |  [optional]
**enforceEula** | **Boolean** | If checked, downloads will explicitly require acceptance of an EULA. |  [optional]
**genericPackageIndexEnabled** | **Boolean** | If checked, HTML indexes will be generated that list all available generic packages in the repository. |  [optional]
**gpgKeys** | [**List&lt;RepositoryGpgKey&gt;**](RepositoryGpgKey.md) |  |  [optional]
**indexFiles** | **Boolean** | If checked, files contained in packages will be indexed, which increase the synchronisation time required for packages. Note that it is recommended you keep this enabled unless the synchronisation time is significantly impacted. |  [optional]
**isOpenSource** | **Boolean** |  |  [optional]
**isPrivate** | **Boolean** |  |  [optional]
**isPublic** | **Boolean** |  |  [optional]
**isPublicHidden** | **Boolean** | If checked, this repository will be hidden from the list of public broadcasts for the workspace. |  [optional]
**manageEntitlementsPrivilege** | [**ManageEntitlementsPrivilegeEnum**](#ManageEntitlementsPrivilegeEnum) | This defines the minimum level of privilege required for a user to manage entitlement tokens with private repositories. Management is the ability to create, alter, enable, disable or delete all tokens without a repository. |  [optional]
**moveOwn** | **Boolean** | If checked, users can move any of their own packages that they have uploaded, assuming that they still have write privilege for the repository. This takes precedence over privileges configured in the &#39;Access Controls&#39; section of the repository, and any inherited from the org. |  [optional]
**movePackages** | [**MovePackagesEnum**](#MovePackagesEnum) | This defines the minimum level of privilege required for a user to move packages. Unless the package was uploaded by that user, in which the permission may be overridden by the user-specific move setting. |  [optional]
**name** | **String** | A descriptive name for the repository. | 
**namespace** | **String** | Namespace to which this repository belongs. |  [optional]
**namespaceUrl** | **String** | API endpoint where data about this namespace can be retrieved. |  [optional]
**npmServeCloudsmithPublishData** | **Boolean** | If checked, npm packages cached from an upstream are served with Cloudsmith&#39;s own publish time and signature instead of the upstream&#39;s. Otherwise the upstream&#39;s are served, and left out when the upstream didn&#39;t provide them. |  [optional]
**npmUpstreamTagsTakePrecedence** | **Boolean** | If checked, npm distribution tags from configured upstreams will take precedence over matching local tags. When both upstream and local repositories have the same tag name (e.g., &#39;latest&#39;), the upstream tag will be used instead of the local one, even if the local repository has a semantically higher version. |  [optional]
**nugetNativeSigningEnabled** | **Boolean** | When enabled, all pushed (or pulled from upstream) nuget packages and artifacts will be signed using the repository&#39;s X.509 RSA certificate. Additionally, the nuget RepositorySignature index will list all of the repository&#39;s signing certificates including the ones from configured upstreams. |  [optional]
**numDownloads** | **java.math.BigInteger** | The number of downloads for packages in the repository. |  [optional]
**numPolicyViolatedPackages** | **java.math.BigInteger** | Number of packages with policy violations in a repository. |  [optional]
**numQuarantinedPackages** | **java.math.BigInteger** | Number of quarantined packages in a repository. |  [optional]
**openSourceLicense** | **String** | The SPDX identifier of the open source license. |  [optional]
**openSourceProjectUrl** | **String** | The URL to the Open-Source project, used for validating that the project meets the requirements for Open-Source. |  [optional]
**packageCount** | **java.math.BigInteger** | The number of packages in the repository. |  [optional]
**packageCountExclSubcomponents** | **java.math.BigInteger** | The number of packages in the repository excluding subcomponents. |  [optional]
**packageGroupCount** | **java.math.BigInteger** | The number of groups in the repository. |  [optional]
**proxyNpmjs** | **Boolean** | If checked, Npm packages that are not in the repository when requested by clients will automatically be proxied from the public npmjs.org registry. If there is at least one version for a package, others will not be proxied. |  [optional]
**proxyPypi** | **Boolean** | If checked, Python packages that are not in the repository when requested by clients will automatically be proxied from the public pypi.python.org registry. If there is at least one version for a package, others will not be proxied. |  [optional]
**rawPackageIndexEnabled** | **Boolean** | If checked, HTML and JSON indexes will be generated that list all available raw packages in the repository. |  [optional]
**rawPackageIndexSignaturesEnabled** | **Boolean** | If checked, the HTML and JSON indexes will display raw package GPG signatures alongside the index packages. |  [optional]
**replacePackages** | [**ReplacePackagesEnum**](#ReplacePackagesEnum) | This defines the minimum level of privilege required for a user to republish packages. Unless the package was uploaded by that user, in which the permission may be overridden by the user-specific republish setting. Please note that the user still requires the privilege to delete packages that will be replaced by the new package; otherwise the republish will fail. |  [optional]
**replacePackagesByDefault** | **Boolean** | If checked, uploaded packages will overwrite/replace any others with the same attributes (e.g. same version) by default. This only applies if the user has the required privilege for the republishing AND has the required privilege to delete existing packages that they don&#39;t own. |  [optional]
**repositoryType** | **java.math.BigInteger** | The repository type changes how it is accessed and billed. Private repositories are visible only to you or authorized delegates. Open-Source repositories are always visible to everyone and are restricted by licensing, but are free to use and come with generous bandwidth/storage. You can only select Open-Source at repository creation time. |  [optional]
**repositoryTypeStr** | [**RepositoryTypeStrEnum**](#RepositoryTypeStrEnum) | The repository type changes how it is accessed and billed. Private repositories are visible only to you or authorized delegates. Public repositories are visible to all Cloudsmith users. |  [optional]
**resyncOwn** | **Boolean** | If checked, users can resync any of their own packages that they have uploaded, assuming that they still have write privilege for the repository. This takes precedence over privileges configured in the &#39;Access Controls&#39; section of the repository, and any inherited from the org. |  [optional]
**resyncPackages** | [**ResyncPackagesEnum**](#ResyncPackagesEnum) | This defines the minimum level of privilege required for a user to resync packages. Unless the package was uploaded by that user, in which the permission may be overridden by the user-specific resync setting. |  [optional]
**scanOwn** | **Boolean** | If checked, users can scan any of their own packages that they have uploaded, assuming that they still have write privilege for the repository. This takes precedence over privileges configured in the &#39;Access Controls&#39; section of the repository, and any inherited from the org. |  [optional]
**scanPackages** | [**ScanPackagesEnum**](#ScanPackagesEnum) | This defines the minimum level of privilege required for a user to scan packages. Unless the package was uploaded by that user, in which the permission may be overridden by the user-specific scan setting. |  [optional]
**selfHtmlUrl** | **String** | Website URL for this repository. |  [optional]
**selfUrl** | **String** | API endpoint where data about this repository can be retrieved. |  [optional]
**selfWebappUrl** | **String** | Webapp URL for this repository. |  [optional]
**showSetupAll** | **Boolean** | If checked, the Set Me Up help for all formats will always be shown, even if you don&#39;t have packages of that type uploaded. Otherwise, help will only be shown for packages that are in the repository. For example, if you have uploaded only NuGet packages, then the Set Me Up help for NuGet packages will be shown only. |  [optional]
**size** | **java.math.BigInteger** | The calculated size of the repository. |  [optional]
**sizeStr** | **String** | The calculated size of the repository (human readable). |  [optional]
**skillsVersioning** | [**SkillsVersioningEnum**](#SkillsVersioningEnum) | How skills from GitHub upstreams are versioned. SEMANTIC_VERSION_WITH_COMMIT_SHA_FALLBACK offers a skill by the semantic version its SKILL.md declares, else by its git commit SHA. STRICT_SEMANTIC_VERSION only offers skills that declare a semantic version. Indexing doesn&#39;t depend on this setting, so a change takes effect at once. A skill cached under a version the setting doesn&#39;t offer can still be downloaded by that version, but isn&#39;t offered as the latest. ClawHub skills, uploaded skills and plugins keep their versions whatever the setting. |  [optional]
**slug** | **String** | The slug identifies the repository in URIs. |  [optional]
**slugPerm** | **String** | The slug_perm immutably identifies the repository. It will never change once a repository has been created. |  [optional]
**storageRegion** | **String** | The Cloudsmith region in which package files are stored. |  [optional]
**strictNpmValidation** | **Boolean** | If checked, npm packages will be validated strictly to ensure the package matches specifcation. You can turn this on if you want to guarantee that the packages will work with npm-cli and other tools correctly. |  [optional]
**tagPreReleasesAsLatest** | **Boolean** | If checked, packages pushed with a pre-release component on that version will be marked with the &#39;latest&#39; tag. Note that if unchecked, a repository containing ONLY pre-release versions, will have no version marked latest which may cause incompatibility with native tools  |  [optional]
**useDebianLabels** | **Boolean** | If checked, a &#39;Label&#39; field will be present in Debian-based repositories. It will contain a string that identifies the entitlement token used to authenticate the repository, in the form of &#39;source&#x3D;t-&lt;identifier&gt;&#39;; or &#39;source&#x3D;none&#39; if no token was used. You can use this to help with pinning. |  [optional]
**useDefaultCargoUpstream** | **Boolean** | If checked, dependencies of uploaded Cargo crates which do not set an explicit value for \&quot;registry\&quot; will be assumed to be available from crates.io. If unchecked, dependencies with unspecified \&quot;registry\&quot; values will be assumed to be available in the registry being uploaded to. Uncheck this if you want to ensure that dependencies are only ever installed from Cloudsmith unless explicitly specified as belong to another registry. |  [optional]
**useEntitlementsPrivilege** | [**UseEntitlementsPrivilegeEnum**](#UseEntitlementsPrivilegeEnum) | This defines the minimum level of privilege required for a user to see/use entitlement tokens with private repositories. If a user does not have the permission, they will only be able to download packages using other credentials, such as email/password via basic authentication. Use this if you want to force users to only use their user-based token, which is tied to their access (if removed, they can&#39;t use it). |  [optional]
**useNoarchPackages** | **Boolean** | If checked, noarch packages (if supported) are enabled in installations/configurations. A noarch package is one that is not tied to specific system architecture (like i686). |  [optional]
**useSourcePackages** | **Boolean** | If checked, source packages (if supported) are enabled in installations/configurations. A source package is one that contains source code rather than built binaries. |  [optional]
**useVulnerabilityScanning** | **Boolean** | If checked, vulnerability scanning will be enabled for all supported packages within this repository. |  [optional]
**userEntitlementsEnabled** | **Boolean** | If checked, users can use and manage their own user-specific entitlement token for the repository (if private). Otherwise, user-specific entitlements are disabled for all users. |  [optional]
**viewStatistics** | [**ViewStatisticsEnum**](#ViewStatisticsEnum) | This defines the minimum level of privilege required for a user to view repository statistics, to include entitlement-based usage, if applicable. If a user does not have the permission, they won&#39;t be able to view any statistics, either via the UI, API or CLI. |  [optional]


<a name="BroadcastStateEnum"></a>
## Enum: BroadcastStateEnum
Name | Value
---- | -----
OFF | &quot;Off&quot;
PRIVATE | &quot;Private&quot;
INTERNAL | &quot;Internal&quot;
PUBLIC | &quot;Public&quot;
OPEN_SOURCE | &quot;Open-Source&quot;


<a name="ContentKindEnum"></a>
## Enum: ContentKindEnum
Name | Value
---- | -----
STANDARD | &quot;Standard&quot;
DISTRIBUTION | &quot;Distribution&quot;
UPSTREAM | &quot;Upstream&quot;


<a name="CopyPackagesEnum"></a>
## Enum: CopyPackagesEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;
READ | &quot;Read&quot;


<a name="DefaultPrivilegeEnum"></a>
## Enum: DefaultPrivilegeEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;
READ | &quot;Read&quot;
NONE | &quot;None&quot;


<a name="DeletePackagesEnum"></a>
## Enum: DeletePackagesEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;


<a name="ManageEntitlementsPrivilegeEnum"></a>
## Enum: ManageEntitlementsPrivilegeEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;
READ | &quot;Read&quot;


<a name="MovePackagesEnum"></a>
## Enum: MovePackagesEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;
READ | &quot;Read&quot;


<a name="ReplacePackagesEnum"></a>
## Enum: ReplacePackagesEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;


<a name="RepositoryTypeStrEnum"></a>
## Enum: RepositoryTypeStrEnum
Name | Value
---- | -----
PUBLIC | &quot;Public&quot;
PRIVATE | &quot;Private&quot;
OPEN_SOURCE | &quot;Open-Source&quot;


<a name="ResyncPackagesEnum"></a>
## Enum: ResyncPackagesEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;


<a name="ScanPackagesEnum"></a>
## Enum: ScanPackagesEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;
READ | &quot;Read&quot;


<a name="SkillsVersioningEnum"></a>
## Enum: SkillsVersioningEnum
Name | Value
---- | -----
SEMANTIC_VERSION_WITH_COMMIT_SHA_FALLBACK | &quot;SEMANTIC_VERSION_WITH_COMMIT_SHA_FALLBACK&quot;
STRICT_SEMANTIC_VERSION | &quot;STRICT_SEMANTIC_VERSION&quot;


<a name="UseEntitlementsPrivilegeEnum"></a>
## Enum: UseEntitlementsPrivilegeEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;
READ | &quot;Read&quot;


<a name="ViewStatisticsEnum"></a>
## Enum: ViewStatisticsEnum
Name | Value
---- | -----
ADMIN | &quot;Admin&quot;
WRITE | &quot;Write&quot;
READ | &quot;Read&quot;



