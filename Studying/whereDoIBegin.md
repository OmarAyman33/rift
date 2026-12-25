# Am I even going to stick to this

Ok, so now that I've taken the decision to go forward with this project at 12 AM on a random friday night, I need to decide how should I even start to tackle a problem such as git. 

Of course, with the help of a bit of AI, I found a few resources to start with. Most importantly: https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain, the chapter of the git book that explains the low level internals of how git works. 

## How does git even work? 

git didn't really start out as a full version control system but rather a toolkit for one. Therefore, in the earlier versions of git there were a lot of subcommands that do low-level work and were designed to be chained together in scripts to complete version control operations. 

### Git Objects

At its core, git is just a key-value data store. Which means that git should be able to take any kind of file and turn it into a unique identifying key (hash) for that object. 

as an example, let's use the `git hash-object` command to look into how git hashes different files. 