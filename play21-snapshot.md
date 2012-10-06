How to use in Play2.1-SNAPSHOT
-------------------------------


1. Adding `dependsOn` method into your Build.scala as follows.

```scala
  lazy val main = PlayProject(appName, appVersion, appDependencies, mainLang = SCALA).settings(
    // Add your own project settings here      
  ).dependsOn(play21auth)

  lazy val play21auth = uri("https://github.com/t2v/play20-auth.git#play21")
```

The play21 branch is a version for Play2.1-SNAPSHOT