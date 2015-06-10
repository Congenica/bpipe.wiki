To build inside a proxy you will need to add the following to the top of the gradlew file:

```GRADLE_OPTS="-Dhttp.proxyHost=webcache.sanger.ac.uk -Dhttp.proxyPort=3128"```

then run

 ```./gradlew dist```

to add the upstream bpipe repository:

```
git remote add upstream https://github.com/ssadedin/bpipe.git
```

To pull the latest changes
```
git fetch upstream
git merge upstream/master
```

Also see:
https://help.github.com/articles/configuring-a-remote-for-a-fork/
https://help.github.com/articles/syncing-a-fork/