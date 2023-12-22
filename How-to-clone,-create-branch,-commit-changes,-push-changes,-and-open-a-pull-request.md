The steps are geared more towards the first time user.

# 0.0  Generating SSH key and add to your github account (optional)
With SSH keys, you don't need to enter your GitHub password every time you interact with a repository. This is particularly convenient when performing actions like pushing changes, pulling updates, or cloning repositories. This step is optional but definitely save your time later.

## Generating a new SSH key on your laptop, workstation, or rdhpc
Open terminal, and paste the text below, replacing the email used in the example with your GitHub email address
```console
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
When you're prompted to `Enter a file in which to save the key`, you can press Enter to accept the default file location. Please note that if you created SSH keys previously, ssh-keygen may ask you to rewrite another key, in which case we recommend creating a custom-named SSH key. 
Now you can check your ssh key. Assume you save it at the default location:
```console
cat ~/.ssh/id_rsa.pub
```
Copy the contents of your key to your clipboard (we will need it later).

## Add ssh key to your Github account
Once can follow this [instruction](https://www.inmotionhosting.com/support/server/ssh/how-to-add-ssh-keys-to-your-github-account/) to add ssh key to your github account.

# 0.1 Install github CLI (optional)
While you can perform code editing using the GitHub web interface, it's beneficial to have the GitHub CLI `gh` installed on your machine if you prefer working in a terminal environment.
Users who are interested in how to install Github CLI can follow this [instruction](https://github.com/cli/cli/blob/trunk/docs/install_linux.md). Here we will do the easiest way to just Download [release binaries](https://github.com/cli/cli/releases/latest) that match your platform.

## Download Github CLI release binaries
Go to this [webiste](https://github.com/cli/cli/releases/latest), and find one that match your platform. Here we will choose `GitHub CLI 2.40.1 linux amd64` as an example.
```console
wget https://github.com/cli/cli/releases/download/v2.40.1/gh_2.40.1_linux_amd64.tar.gz
tar -zxvf gh_2.40.1_linux_amd64.tar.gz
export PATH=/YOUR_PATH/gh_2.40.1_linux_amd64/bin:$PATH
gh auth login
``` 
Then, follow the on-screen instructions to finish the setup.

# 1. Clone the Repository
```console
git clone git@github.com:NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC.git --recursive
cd ocean_BGC
git branch
```
This should clone the `ocean_BGC` repo and show you the branch name we just cloned.
```console
* dev/cefi
```
# 2. Create a Branch
```console
git checkout -b feature/clean_code
```
Now you create a new local branch named `feature/clean_code` Now, you can start editing the code! You can always use `git branch` to check which branch you are working.

# 3. Make and Commit Changes
```console
# Make changes to files
git add generic_tracers/generic_COBALT.F90
git commit -m "change default value for imbalance_tolerance"
```
# 4. Push Changes to Github
```console
git push origin feature/clean_code
```

## 4.1 Check your feature branch is up-to-date with the main branch before merging
```console
#Switch to the Main Branch:
git checkout dev/cefi

#Pull the Latest Changes:
git pull origin dev/cefi

#Switch to Your Feature Branch:
git checkout feature/clean_code

#Rebase Your Feature Branch:
git rebase dev/cefi

#Resolve Conflicts (If Any):
#If there are conflicts, Git will pause the rebase, and you'll need to resolve the conflicts in your files. After resolving conflicts, continue the rebase:
git rebase --continue

#Push the Updated Feature Branch:
git push origin feature/clean_code

```

# 5. Open a Pull Request
You can open a pull request on Github either through the website or using the Github CLI. If you prefer the CLI:
```console
gh pr create --base dev/cefi --head feature/clean_code --title "Change default value for imbalance_tolerance" --body "as titled."
```

# 6. Some additional tips
Sometimes you may not like your changes and want to go back to a previous commit. You can follow the step-by-step guide below for different scenarios:

## To Uncommit Changes Locally (without affecting remote):
```console
# Go to the commit you want to go back to
git log
git reset --hard <commit-hash>

# If you've already pushed the commit to GitHub, force push to update the remote branch
git push origin <branch-name> --force
```

## To Create a New Commit that Undoes Changes (Safe for Shared Branches):
```console
# Go to the commit you want to go back to
git log
git checkout -b new-branch-name <commit-hash>

# Create a new commit that undoes the changes
git revert <commit-hash>

# Push the new branch to GitHub
git push origin new-branch-name
```

## If You're the Only One Working on the Branch:
```console
# Go to the commit you want to go back to
git log
git reset --hard <commit-hash>

# Force push to update the remote branch
git push origin <branch-name> --force
```