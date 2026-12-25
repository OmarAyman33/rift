# Am I even going to stick to this

Ok, so now that I've taken the decision to go forward with this project at 12 AM on a random friday night, I need to decide how should I even start to tackle a problem such as git. 

Of course, with the help of a bit of AI, I found a few resources to start with. Most importantly: https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain, the chapter of the git book that explains the low level internals of how git works. 

## How does git even work? 

git didn't really start out as a full version control system but rather a toolkit for one. Therefore, in the earlier versions of git there were a lot of subcommands that do low-level work and were designed to be chained together in scripts to complete version control operations. 

### Git Objects

At its core, git is just a key-value data store. Which means that git should be able to take any kind of file and turn it into a unique identifying key (hash) for that object. 

as an example, let's use the `git hash-object` command to look into how git hashes different files. 

```bash
$ echo 'hello world' | git hash-object -w --stdin
3b18e512dba79e4c8300dd08aeb37f8e728b8dad
```

let's walk through this step by step. First, we pipe hello world into the `git hash-object` command with the `-w` flag which tells the command to not only return the key but also write the object to the database. The `--stdin` command tells git to get the content from the bash pipe and to not expect a filename argument. 

the output of the command is a 40 character checksum hash. This is the SHA-1 hash that we always see as an option when creating a new repo on github. 

We can now look at how git stores the object (because we used the `-w` flag): 

```bash
$ find .git/objects/ -type f
.git/objects/3b/18e512dba79e4c8300dd08aeb37f8e728b8dad
```

in our .git/objects folder, we can see that a file appears with the hash of "hello world". This is how git stores content initially, with each single file per piece of content named with it's SHA-1 checksum of its content and header. 

Now that we have our content (Hello World) into the object database, we can examine the content by using `git cat-file` 

```bash
$ git cat-file -p 3b18e512dba79e4c8300dd08aeb37f8e728b8dad
hello world
```

the git cat-file command allows us to inspect git objects. the `-p` flag tells git to kinda figure out whatever the object is and display it accordingly. 

Now we can have some fun (not really):

we can create a file called test.txt then create git object out of it: 

```bash
$ echo 'version 1' > test.txt
$ git hash-object -w test.txt
83baae61804e65cc73a7201a7252750c76066a30
```

then we can write some new content to the file and save it again: 

```bash
$ echo 'version 2' > test.txt
$ git hash-object -w test.txt
83baae61804e65cc73a7201a7252750c76066a30
```

so now our database contains both files, so now we can delete the file and restore the file from its git object: 

```bash
$ find .git/objects -type f
.git/objects/1f/7a7a472abf3dd9643fd615f6da379c4acb3e3a
.git/objects/3b/18e512dba79e4c8300dd08aeb37f8e728b8dad
.git/objects/83/baae61804e65cc73a7201a7252750c76066a30

$ git cat-file -p 83baae61804e65cc73a7201a7252750c76066a30 > test.txt
$ cat test.txt
version 1
```

ok after this we look at tree objects, but now it's time to sleep 
