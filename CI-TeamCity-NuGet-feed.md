If you currently use the TeamCity NuGet feed to consume packages from a CI feed then you will hit an issue with GitVersion building the same version of your packages multiple times. This is _expected_ behavior.

Semantic Versioning is **release** based. This means that the version only increases after you release, this directly conflicts with the concept of published CI builds. If a CI build is published but not released (by Tagging the commit with the version that has been released) then you will hit issues where the package is cached and you do not get updates as new packages are built.

In short, you should **not** use the TeamCity NuGet feed and GitVersion. 

The supported GitVersion workflow is that **all** packages that will be installed should be released and tagged. This means if you want private releases to test, you simply push your NuGet packages to a private MyGet feed. Once you are happy you can then publish the same package to the official NuGet feed. Once a commit is tagged, GitVersion will automatically bump the version appropriately.

If you do not want to release privately, simply push the package created by your CI build to the official NuGet feed and tag the commit it was built from.

This setup is documented at [http://jake.ginnivan.net/blog/2014/07/09/my-typical-teamcity-build-setup/](http://jake.ginnivan.net/blog/2014/07/09/my-typical-teamcity-build-setup/)