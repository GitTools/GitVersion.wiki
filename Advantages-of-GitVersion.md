This is a quick breakdown of the reasons why GitVersion is better than some **other approaches**

## Version.txt/Version in build script
 - When releasing, tagging the commit which was released *will* cause a version bump for the next build
 - With version.txt, after the release you need to do an additional commit to bump the version

## Build Server versioning
 - Cannot have different version numbers on different branches
 - Rebuilding will result in a different build number (if using an auto incrementing number in the version)
 - Need to login to the build server to change version number
 - Only build administrators can change the version number