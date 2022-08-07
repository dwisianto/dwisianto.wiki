# Git

- [branch](#branch)
- [tag](#tag)


## GitHub Configuration


- ssh-keygen -C "username@email.com"
- to list the current configuration
  - git config --list
- git clone a project 
  - git clone git@github.com.do:dwisianto/dwisianto.git
- ~/.ssh/config

```
Host github.com.dm
  User git
  HostName github.com
  IdentityFile ~/.ssh/id_rsa_d20_do_gh_com
#  IdentitiesOnly yes
Host github.com.do
  User git
  HostName github.com
  IdentityFile ~/.ssh/id_rsa_d9_do_gh_io
#Host github.com
# AddKeysToAgent yes
# UseKeychain yes
# IdentityFile ~/.ssh/id_rsa_d9_do_gh_io
Host bitbucket.com
 AddKeysToAgent yes
 UseKeychain yes
 IdentityFile ~/.ssh/id_rsa_d9_do_gh_io
Host git-codecommit.*.amazonaws.com
 User abcdefgthijiklmnop
 IdentityFile ~/.ssh/id_rsa_d_aws_debeans2
```

## Branch

| a| b| c| d|
|-|-|-|-|
| | | | |
| | | local | git branch -a|
| | | local | git branch ---delete myBranch |
| | | | |
| | | | |

### Naming Convention


https://codingsight.com/git-branching-naming-convention-best-practices/
<author>_<branch-type>_<branch-name>


### Branch New

```
$ git checkout -b iss53
```

Switched to a new branch "iss53"
This is shorthand for:

```
$ git branch iss53
$ git checkout iss5
```

### Branch Delete

To delete a local branch in Git, you simply run:

git branch -d <branch-name>

If the branch contains unmerged changes, though, Git will refuse to delete it. If you’re sure you want to do it, you’ll have to force the deletion by replacing the -d parameter with an uppercase D:

git branch -D <branch-name>

You don’t use the git branch command to delete a remote branch. You use git push, even if that sounds weird. Here’s how you do it:

git push --delete <remote name> <branch name>

It’s like you’re pushing—sending—the order to delete the branch to the remote repository.


## Branch 

- https://linuxize.com/post/how-to-rename-local-and-remote-git-branch/

## Tag

```
git status
git fetch --all --tag
git tag -l
git checkout <myTag>
git switch -c <myTagmyBranch>
```
