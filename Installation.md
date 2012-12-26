Installation
---------------------------------------

Add a dependency declaration into your `Build.scala` or `build.sbt` file:

* __for Play2.1.x__

        "jp.t2v" %% "play21.auth" % "0.6"

* __Current snapshot version__

        "jp.t2v" %% "play20.auth" % "0.5"

For example your `Build.scala` might look like this:

```scala
  val appDependencies = Seq(
    "jp.t2v" %% "play21.auth" % "0.6"
  )

  val main = PlayProject(appName, appVersion, appDependencies, mainLang = SCALA)
```

You don't need to create a `play.plugins` file.