### This page is out of date

see https://github.com/lightbend/migration-manager/issues/165 for a more complete set of steps, though by now they might not be completely up-to-date either?

### Prerequisites

**You are using sbt 0.13**.

Then, make sure that you have:

* push rights to this project,

* credentials to deploy artifacts on both ``oss.sonatype.org`` and ``bintray.com/typesafe/sbt-plugins``. This usually means that in your local ``~/.sbt`` folder you have a ``.sbt`` file (e.g., ``user.sbt``, ``credentials.sbt``) that contains something like the following:
```bash
    credentials += Credentials("Sonatype Nexus Repository Manager", "oss.sonatype.org", <username>, <password>)

    credentials += Credentials("Bintray API Realm", "api.bintray.com", <username>, <password>)
```

(Make sure you're not using an ancient version of sbt-pgp in `~/.sbt/0.13/plugins`.)

### Preparation

Before starting, make sure that:

* A milestone exists for the release you are about to perform. If it doesn't create one.
* The milestone due date is the day of the release.
* All tickets fixed in the current development cycle are associated to the current milestone.

Now, you are all ready and set to cut a MiMa release!

### Cutting a release

1. Run `clean`. (particularly if you've recently bumped `scalaVersion` - see [#191](https://github.com/typesafehub/migration-manager/issues/191))

2. Create a tag and push it. The name of the tag should follow the format of previous tags. Verify that `show version` in sbt picks up the version number from the tag.

3. Now enter sbt command-line, and type `^publishSigned`

```bash
$ sbt
> ^publishSigned
[info] ... (and after a while, you should start seeing thing like the one below)
[info] published mima-reporter_2.10 to https://oss.sonatype.org/service/local/staging/deploy/maven2/com/typesafe/mima-reporter_2.10/0.1.6/mima-reporter_2.10-0.1.6.jar
[info] ...
[success] Total time: 113 s, completed Sep 24, 2013 11:19:48 AM
```

4. Login on [Sonatype](https://oss.sonatype.org/) and follow [this guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt) to release the staged MiMa artifacts.

5. Login to [Bintray](https://bintray.com/typesafe/sbt-plugins/sbt-mima-plugin/view) and publish sbt plugin artifacts.

6. Announce the release in the [Announce category of Scala Users](https://users.scala-lang.org/c/announce) and update the version number in this wiki.

7. You are done!