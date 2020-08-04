# Lively Lions
This is the default README of your team's project. Please replace this by a README with more information on your project. At the very least, your README should contain information on how to set-up and run your project.

# MUD

- something

## Features

- Django-based backend
  - someting..

## Requirements
Requires python 3.8+ (with pip)

---
## To the team members 

### Setup Repository 
- Fork in lively-lions/summer-code-jam-2020
  - fork [https://github.com/lively-lions/summer-code-jam-2020](https://github.com/lively-lions/summer-code-jam-2020)
- Clone in your repo. 
  - git clone https://github.com/{your-username}/summer-code-jam-2020
- [Setup (for development)](#setup-(for-development))

### PR your-Repo -> lively-lions/summer-code-jam-2020
**To reflect your code in the project, you should send the PR from your repo to the lively-lions.**
- [Before : Sync to lively-lions](#sync-a-fork)
- Make a new branch.
  - git checkout -b {new-branch}
- Make your changes. 
  - git add, commit, push ..
- Click the Compare & pull request button in your repo.
- Click Create pull request to open a new pull request
- PR : lively-lions/summer-code-jam-2020 <-{your-username}/summer-code-jam-2020

### Sync a fork
- setting 
  - git remote -v
  - git remote add upstream https://github.com/lively-lions/summer-code-jam-2020
- local sync
  - git fetch upstream
    - git branch -va
  - git checkout master
  - git merge upstream/master
    - If there is a conflict, we need to check the code and fix it.
- remote sync(your repo)
  - git push origin master 

---

## Setup (for development)
To prepare for development, run commands (from this directory):

```
python3 --version
> Python 3.8.X

cd summer-code-jam-2020/lively-lions
(python3 -m) pip install pipenv
mkdir .venv
(python3 -m) pipenv install --dev
(python3 -m) pipenv run pre-commit install
(python3 -m) pipenv shell
```


---


## Setup 
To run the game, you will need to install all the dependencies (in Pipfile).

Run commands (from this directory):
```
pip install pipenv
mkdir .venv
pipenv install
```


---
## team members
- whywhyy @whywhyy#2263 
- Alex Zorakin @AlexCamachoTacoBellSupreme#1346 
- Gabriel Ruiz @Gabe#7155 
- tienlocnguyen @Pippi#0019 