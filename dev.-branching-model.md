# Branching Model

There are several git branching models out there:

* [A stable mainline branching model for Git](http://www.bitsnbites.eu/a-stable-mainline-branching-model-for-git/) [1]
* [A successful Git branching model considered harmful](https://barro.github.io/2016/02/a-succesful-git-branching-model-considered-harmful/) [2]
* [An Automated Git Branching Flow](http://www.josra.org/blog/An-automated-git-branching-strategy.html) [3]

wradlib will stick more or less to the branching models proposed in the above links. Means that we try to stick to these commitments (derived from the above):

- ## There is only one eternal, canonical branch: **master**.
- ## All development takes place in feature branches
  + A feature branch is created locally, based on latest **master**
  + A feature branch is CI tested via github Pull Request
  + A feature branch is reviewed before integration in **master**
  + Avoid merge commits (non-fast-forward) to **master**, use *rebase* (fast-forward) or *squash* instead providing a meaningful Pull Request title (eg. link to issue)
- ## Avoid long lived feature branches
  + Rebase often
  + Split large tasks into small workpackages
  + Utilize branch-by-abstraction for bigger tasks
- ## Releases are branched out from **master** in a `release/MAJOR.MINOR` fashion
  + Release branches are never merged back into **master**
  + Bugfixes are implemented on **master** and cherry-picked to the release branch
  + Hotfixes can be implemented on the release branch
  + Patch releases are created from the release branch


