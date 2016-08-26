# Here we collect snippets of useful git commands

## I messed up my fork and want to make it look exactly like wradlib:master again

This procedure is not only useful in case of a messy fork. This way, you can also get your own fork in sync with the upstream master after [squash merging](https://github.com/blog/2141-squash-your-commits) a pull request. 
The solution was found  [here](http://stackoverflow.com/questions/9646167/clean-up-a-fork-and-restart-it-from-the-upstream).

```shell

git fetch upstream
git checkout master
git reset --hard upstream/master  
git push origin master --force 

``` 

In order for this to work, you need to make sure that the name that points to your remote upstream repository (i.e. https://github.com/wradlib/wradlib) is in fact `upstream`. You can check this by

```shell

git remote -v

```

In case there is no remote upstream repository added, yet, you can add one like this:

```shell

git remote add upstream https://github.com/wradlib/wradlib

``` 
