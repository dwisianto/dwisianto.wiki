
# Content

- 
- [September](# september)
- [October](# october)

# Anaconda

- acd_hook

```
acd_hook="$($(which conda) 'shell.bash' 'hook')"
```

# Git

- git bare
- https://stackoverflow.com/questions/3959924/whats-the-difference-between-git-clone-mirror-and-git-clone-bare
```
git clone --mirror URL
git remote set-url --push origin NEWURL 
```


#### How to Mirror the Repository

In this example, we need this setup - or prerequisite:

- You have a repository called OwnerName/RepoName - in my example, I’m going to use one on Github
- You have your own bare repository with no history waiting for the mirror. In Github, this happens when you create a new repository under your account, but do not commit anything. In this example, that’s YourUserName/YourBackupRepo
- A local install of git that you can use
- Authentication to each of the repositories (permission to read the source or origin, permission to write to the destination or copy)

```
git clone --mirror git@github.com:OwnerName/RepoName.git
cd RepoName.git
git remote add destination git@github.com:YourUserName/YourBackupRepo.git
git push destination --mirror
```

And to keep it up to date:

```
cd YourBackupRepo.git
git remote update
git push destination --mirror
```


# September

### Sentiment Analysis
- https://realpython.com/python-nltk-sentiment-analysis/#extracting-concordance-and-collocations
