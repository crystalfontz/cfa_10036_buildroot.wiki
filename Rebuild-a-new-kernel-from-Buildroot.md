Buildroot won't trigger a new download/compilation if the content of the git remote branch has changed.

Such a case happen on a regular basis during the development process, where you add new commits to a branch, or modify already existing commits.

To trigger a new download + compilation from Buildroot, you can do the following commands:

Remove the build directory of the linux kernel:
> rm -rf output/build/linux-*

Remove the downloaded archive of the source code:
> rm dl/linux-*

At the next compilation, a new kernel will be downloaded from github, and will rebuild it completely.