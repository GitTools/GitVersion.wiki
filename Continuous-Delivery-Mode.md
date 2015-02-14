Continuous Delivery Mode in GitVersion assumes you work in the following way:

1. Have a CI Build which creates build artifacts
2. Those Build Artifacts are published **on demand** by another build which has a dependency on your CI Build
3. When you publish the artifacts you **git tag <version>** to signify the commit which was published as that version

Once you tag the commit, GitVersion knows that version has been released and will bump the patch (depending on branch/configuration). The SemVer will then stay the same again until you publish the next version and tag it.

More information about how to set this up in TeamCity is available at Jake's blog: [http://jake.ginnivan.net/blog/2014/07/09/my-typical-teamcity-build-setup](http://jake.ginnivan.net/blog/2014/07/09/my-typical-teamcity-build-setup)