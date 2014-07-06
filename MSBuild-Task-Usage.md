The MSBuild task will wire GitVersion into the MSBuild pipeline of a project and automatically stamp that assembly with the appropriate SemVer information

Available on [Nuget](https://www.nuget.org) under [GitVersionTask](https://www.nuget.org/packages/GitVersionTask/)

    Install-Package GitVersionTask

Make sure there is a tag somewhere on master named `v1.2.3` before HEAD (change the numbers as desired).  Now, when you build the assembly will be stamped with FileVersion `1.2.4.0` and have a ProductVersion of `1.2.4+<commitcount>.Branch.<branchname>.Sha.<commithash>` where:
 * `<commitcount>` is the number of commits between the `v1.2.3` tag and `HEAD`.
 * `<branchname>` is the name of the branch you are on.
 * `<commithash>` is the commit hash of `HEAD`.

Continue working as usual and when you release/deploy, tag the branch/release `v1.2.4`, which iw