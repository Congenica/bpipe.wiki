To build inside a proxy you will need to add the following to the top of the gradlew file:

```GRADLE_OPTS="-Dhttp.proxyHost=webcache.sanger.ac.uk -Dhttp.proxyPort=3128"```

then run

 ```./gradlew dist```
