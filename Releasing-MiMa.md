### Prerequisites

**You are using sbt 0.13**.

Then, make sure that you have:

* push rights to this project,

* credentials to deploy artifacts on both ``oss.sonatype.org`` and ``repo.scala-sbt.org``. This usually means that in your local ``~/.sbt`` folder you have a ``.sbt`` file (e.g., ``user.sbt``, ``credentials.sbt``) that contains something like the following:
```bash
    credentials += Credentials("Sonatype Nexus Repository Manager", "oss.sonatype.org", <username>, <password>)

    credentials += Credentials("Artifactory Realm", "repo.scala-sbt.org", <username>, <password>)
```
* a ``pgp.sbt`` file under ``~/.sbt/plugins`` with the following content:

```bash
    resolvers += Resolver.url("sbt-plugin-releases", new URL("http://repo.scala-sbt.org/scalasbt/sbt-plugin-releases/"))(Resolver.ivyStylePatterns)

    addSbtPlugin("com.typesafe.sbt" % "sbt-pgp" % "0.8.1")
```
### Preparation

Before starting, make sure that:

* A milestone exists for the release you are about to perform. If it doesn't create one.
* The milestone due date is the day of the release.
* All tickets fixed in the current development cycle are associated to the current milestone.

Now, you are all ready and set to cut a MiMa release!

### Cutting a release

1. Remove the trailing SNAPSHOT from the version [here](https://github.com/typesafehub/migration-manager/blob/master/project/Build.scala#L22).

2. Commit, push, create a tag and push it as well. The name of the tag should be identical to the version number you have set in step 1.

3. Now enter sbt command-line, and type ``publish-signed``

  ```bash
    $ sbt
    $ > publish-signed
    $ [info] ... (and after a while, you should start seeing thing like the one below)
    $ [info] published mima-reporter_2.10 to https://oss.sonatype.org/service/local/staging/deploy/maven2/com/typesafe/mima-reporter_2.10/0.1.6/mima-reporter_2.10-0.1.6.jar
    $ [info] ...
    $ [success] Total time: 113 s, completed Sep 24, 2013 11:19:48 AM
  ```

4. Login on Sonatype and follow [this guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt) to release the staged MiMa artifacts.

5. Check that the MiMa Sbt plug-in is correctly deployed on repo.scala-sbt. You should find the plug-in under http://repo.scala-sbt.org/scalasbt/sbt-plugin-releases/com.typesafe/sbt-mima-plugin/scala_2.10/sbt_0.13/${mima-released-version}/ (change ``${mima-released-version}`` with the version set on step 1).

6. Upload MiMa GUI and CLI on Amazon s3. First, you need to update the value of ``credentials`` to point to the file containing your credentials for pushing on the Typesafe S3 Amazon instance (read [here](https://github.com/sbt/sbt-s3) for more information about the format of the ``.s3credentials`` file).

  ```bash
    $ > set credentials += Credentials(Path.userHome / ".s3credentials")
    $ [info] Defining root/*:credentials
    $ [info] The new value will be used by root/*:ivySbt, root/*:s3Delete and 2 others.
    $ [info] 	Run `last` for details.
    $ [info] Reapplying settings...
    $ [info] Set current project to root (in build file:/Users/mirco/Projects/typesafe/migration-manager/)
  ```
Then, within the same sbt session, type:

  ```bash
    $ s3-upload
  ```

  If all goes well, you should see the following two JAR files:

    http://downloads.typesafe.com/migration-manager/${mima-released-version}/migration-manager-ui-${mima-released-version}.jar
    http://downloads.typesafe.com/migration-manager/${mima-released-version}/migration-manager-cli-${mima-released-version}.jar

7. Now bump the version number to ``<new-version>-SNAPSHOT`` (``<new-version>`` is usually computed as ``<old-version> + 1``). Commit and push.

8. Update the MiMa download links Typesafe website. [This](https://github.com/typesafehub/Typesafe.com/blob/master/app/views/platform/mima.scala.html) is the file you want to update (mind, you need to be part of the `typesafehub` organization to see the file).

9. Announce the release in [the mailing list](https://groups.google.com/forum/#!forum/migration-manager-user) and update the links in the [Typesafe MiMa page](http://typesafe.com/platform/tools/scala/mima).

10. You are done!