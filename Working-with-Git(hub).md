For my own personal reference, and in case others want to be able to make commits to these pull requests from other repositories, this is how that is done via command line. This avoids the problem both Loobinex and I encountered when pushing changes would create new branches on this repository rather than committing to the existing pull-request. https://stackoverflow.com/a/9529518/9243004

After following the command line instructions at the bottom of the pull request to checkout a new local branch on this repository with the other repo's commits, make any needed new commits, then when going to push...

The "git push git@github.com:git/git.git master"

in this case if we're working with the Schizz repo would be 

"git push git://github.com/Schizz/keeperfx-unofficial.git master"