Because we are Semantically Versioning our software, there is only so much a tool like GitVersion can do. At some point the responsibility of bumping a major or minor version falls on the maintainers of the project. When you need to bump the major version there are a few ways to do it.

## NextVersion.txt
The first way is to simply create a file called `NextVersion.txt` in your repository. GitVersion will see this file and take the version in this file into consideration when calculating the version for the build. If NextVersion.txt > calculated version then the version in NextVersion.txt will be used.

Because it only is used when the NextVersion.txt version is higher, once tags and other conventions cause a version higher than NextVersion.txt then it will be ignored.

## Release branches
The second way is to use release branches, they can be used with both GitFlow and GitHubFlow. 

![Release Branches](https://raw.githubusercontent.com/Particular/GitVersion/gh-pages/images/ReleaseBranches.png)  
Blue boxes are Git tags  
Orange are branch tip's  
The blue text is the version GitVersion will produce
