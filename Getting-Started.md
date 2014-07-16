GitVersion is designed to make semantically versioning your project really easy. 

# Concepts
To use git version effectively you need to have a bit of an understanding about:

 - [Semantic Versioning](https://github.com/Particular/GitVersion/wiki/Intro-to-Semantic-Versioning)
 - [Git branching strategies](https://github.com/Particular/GitVersion/wiki/Intro-to-Git-Branching-Strategies)

# Usage
GitVersion has quite a few different ways to use it, the most common ways would be via the command line or by installing the MSBuild task.

Which one you choose depends on how you want it to work. 

## Command line
The command line app works in a number of ways, by default it returns you a json object containing all the variables.
This is useful when you have existing build scripts you want to integrate GitVersion into. This is considered an advanced usage because you have to pick the variables you want to use and do not get given sensible defaults.

The next mode is using with a build server by using the `/output buildserver` switch. This means GitVersion will detect what build server you are running in and emit the build number and variables. Simple run GitVersion with the previous switch as the first step in your build to make it work.

You can also use the `/updateassemblyinfo` switch which will cause GitVersion to update all `AssemblyInfo.cs` files in your repository.

You can install the command line tool with chocolatey `cinst GitVersion`

[Read more about the command line usage](https://github.com/Particular/GitVersion/wiki/Command-Line-Tool)

## MSBuild Task
Installed via NuGet (Install-Package GitVersionTask), it will hook into the build of your project updating the assembly version which will be built. 

If your build is performed in a build server the build number will be outputted to the build server as expected.

[Read more about the MSBuild task usage](https://github.com/Particular/GitVersion/wiki/MSBuild-Task-Usage)