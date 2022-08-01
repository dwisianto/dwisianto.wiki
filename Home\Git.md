# Git


## GitHub Configuration

- to list current configuration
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
