In order to allow multiple people to participate in the improvement of this project, we are making use of git-flow alongside specific enforced rules on Pull Requests. Before you even start making changes make sure you setup git-flow as described bellow

<br>

## Installing
Start by installing git-flow according to your specific OS:
- macOS `brew install git-flow-avh`
- Macports `port install git-flow-avh`
- Linux `apt-get install git-flow`
- Windows (Cygwin) `wget -q -O - --no-check-certificate https://raw.github.com/petervanderdoes/gitflow-avh/develop/contrib/gitflow-installer.sh install stable | bash`

If you're on windows make sure you have [Cygwin](https://cygwin.com/install.html) installed.

<br>

## Setup
Next up, head to the repository where you cloned the project and start the GitFlow as follows:
```
git remote add origin https://github.com/vitorvicente/UPEWebsite`
git checkout -u origin dev
```

```
$ git flow init
Which branch should be used for bringing forth production releases?
   - dev
   - master
Branch name for production releases: [master]

Which branch should be used for integration of the "next release"?
   - dev
Branch name for "next release" development: [] dev

How to name your supporting branch prefixes?
Feature branches? [feature/]
Bugfix branches? [bugfix/]
Release branches? [release/]
Hotfix branches? [hotfix/]
Support branches? [support/]
Version tag prefix? []
Hooks and filters directory? [...]
```

<br>

## Starting a feature
In order to start a brand new feature, you'll need to run the command below:
- `git flow feature start FEATURENAME`

Then proceed to code and commit to the feature as you are working to assure no data is a loss. Once you are done with coding your feature proceed to publish it to the origin,:
- `git flow feature publish FEATURENAME`

You might have to pull any recent changes from dev before continuing here, but once you are done head over to the Repository on Github, navigate to the branch named `feature/FEATURENAME` and make a pull request to dev. The codeowners will then proceed to review your code and make any fixes needed and merge the pull request with dev.

<br>

## Getting a feature
If you want to grab a specific feature branch from origin use the following command:
- `git flow feature pull origin FEATURENAME`

Feel free to make any changes/fixes and continue with the regular flow explained above.

<br>

## Finishing a feature
You should only finish a feature once your pull request to dev has been accepted and the branches merged, once that is done, you are free to finish the feature locally, also archiving the branch:
- `git flow feature finish FEATURENAME`

<br>

## Useful links
If you want to read more into `git-flow` or just general `git` commands, feel free to check out the following links:
- [git](https://git-scm.com/docs)
- [git-flow](https://danielkummer.github.io/git-flow-cheatsheet/)