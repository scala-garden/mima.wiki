The SBT Plugin is released for SBT version 0.13.  To try it, do the following:

Add the following to your `project/project/build.scala` file:

```
resolvers += Resolver.url("sbt-plugin-releases", new URL("http://scalasbt.artifactoryonline.com/scalasbt/sbt-plugin-releases/"))(Resolver.ivyStylePatterns)

addSbtPlugin("com.typesafe" % "sbt-mima-plugin" % "0.1.6")
```

## Basic Usage

1. Add the following to your `build.sbt` file:

```
import com.typesafe.tools.mima.plugin.MimaPlugin.mimaDefaultSettings
import com.typesafe.tools.mima.plugin.MimaKeys.previousArtifact
      
mimaDefaultSettings
      
previousArtifact := Some("com.jsuereth" % "scala-arm_2.9.1" % "1.2")
```


But replacing the scala-arm example with your own artifact.

3. Run `mima-report-binary-issues`.  You should see something like the following:

```
[info] Found 4 potential binary incompatibilities
[error]  * method rollbackTransactionResource()resource.Resource in object resource.Resource does not have a correspondent in new version
[error]  * method now()scala.util.continuations.ControlContext in trait resource.ManagedResourceOperations does not have a correspondent in old version
[error]  * abstract method now()scala.util.continuations.ControlContext in interface resource.ManagedResource does not have a correspondent in old version
[error]  * method rollbackTransactionResource()resource.Resource in trait resource.MediumPriorityResourceImplicits does not have a correspondent in new version
[error] {file:/home/jsuereth/project/personal/scala-arm/}scala-arm/*:mima-report-binary-issues: Binary compatibility check failed!
[error] Total time: 15 s, completed May 18, 2012 11:32:29 AM
```

## Advanced Usage (Filtering Binary Incompatibilities)

Sometimes you may want to filter out some binary incompatibility. For instance, because you warn your users to never use a class or method marked with a particular annotation (e.g., @experimental - note, this annotation is **not** part of the Scala standard library), you may want to exclude all classes/methods that use such annotation. In MiMa you can do this by _explicitly list each binary incompatibility_ that you want to ignore (unfortunately, it doesn't yet support wildcard expressions or annotation-based filtering - PR is welcomed! :)). 

Open your Sbt build file, and

1. list the binary incompatibilities you would like to ignore
```
val ignoredABIProblems = {
  import com.typesafe.tools.mima.core._
  import com.typesafe.tools.mima.core.ProblemFilters._
  Seq(exclude[MissingClassProblem]("akka.dispatch.SharingMailbox"),
  exclude[IncompatibleMethTypeProblem]("akka.dispatch.DefaultPromise.<<"))
}
```

2. add the following imports:
```
import com.typesafe.tools.mima.plugin.MimaKeys.binaryIssueFilters
import com.typesafe.tools.mima.plugin.MimaPlugin.mimaDefaultSettings
import com.typesafe.tools.mima.plugin.MimaKeys.previousArtifact
```

3. Create a new ``mimaSettings``
```
lazy val mimaSettings = mimaDefaultSettings ++ Seq(
  previousArtifact := Some(/*Enter here your previous artifact, e.g., "com.jsuereth" % "scala-arm_2.9.1" % "1.2"*/),
  binaryIssueFilters ++= ignoredABIProblems
)
```

4. edit the project's settings and include the above defined ``mimaSettings``.