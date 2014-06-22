GitVersion exposes variables to you so you can format your version number however you want

In TeamCity variables will be set as `system.GitVersion.<variablename>`. This means they will be automatically passed to any build scripts or steps you create.

Out of the box we have:

 - **Major** - Major part of {major}.{minor}.{patch}
 - **Minor** - Minor part of {major}.{minor}.{patch}
 - **Patch** - Minor part of {major}.{minor}.{patch}
 - **BuildMetaData** - {major}.{minor}.{patch}+*buildmetadata* i.e 1.2.3+55 will be `55`
 - **FullBuildMetaData** - {major}.{minor}.{patch}+*fullbuildmetadata* Includes branch name + sha in metadata. i.e `55.Branch.develop.Sha.2df32ac`
 - **BranchName** - The branch GitVersion was run against
 - **Sha** - The git sha of the HEAD at the time GitVersion was run
 - **MajorMinorPatch** - Just `{major}.{minor}.{patch}`
 - **SemVer** - `{major}.{minor}.{patch}-{tag}` i.e `1.2.3-beta.1`
 - **LegacySemVer** - Same as above, but in a SemVer v1 compatible format. i.e `1.2.3-beta1`
 - **LegacySemVerPadded** - Above cannot be sorted if the release number is > 10. i.e 1.2.3-beta10 < i.e 1.2.3-beta2. This will be `1.2.3-beta0010`
 - **FullSemVer** - `{major}.{minor}.{patch}-{PreReleaseTag}+{BuildMetaData}` i.e `1.2.3-beta.1`
 - **AssemblySemVer** - A four part version number for using in assembly version. Just appends a `.0` on the end of {SemVer}
 - **ClassicVersion** - Promotes the build metadata to a version, i.e 1.2.3+4 -> 1.2.3.4
 - **ClassicVersionWithTag** - Same as above, except includes the SemVer tag
 - **PreReleaseTag** - Just the SemVer tag
 - **PreReleaseTagWithDash** - Same as above, prefixed with a `-`
 - **InformationalVersion** - {MajorMinorPatch}-{FullBuildMetaData}
 - **AssemblyVersion** - 
 - **AssemblyFileVersion** -
 - **OriginalRelease** - 

## Recommended TeamCity Setup
If you add GitVersion variable placeholders in your Root project in TeamCity, then you can reference GitVersion variables easily from any project without having to create placeholders each time

// TODO Add instructions