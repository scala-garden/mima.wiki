Using MiMa from the Command Line
================================

After downloading the command line tool, you can invoke it as follows:

```bash
$ java -jar <path/to/mima-reporter-assembly.jar> \
  --prev <path/to/previous.jar> \
  --curr <path/to/next/jar>
```

This will print all incompatibilities directly to the console.

# Problem filtering

Sometimes you know that some binary incompatibilities are acceptable and you would like to filter them out. An example of such situation is `scala.reflect.internal` package that Scala team explicitly declared to be not binary compatible as being internal to implementation of Scala reflection. You can configure command line tool to filter problems by specifying `--filters` option that points at a configuration file of the following format:

```
filter {
  problems=[
    {
      # put a comment why do you filter out particular problem
      matchName="methodName"
      problemName=MissingMethodProblem
    }, 
    ...
   ]
}
```

The command line tool uses [typesafe/config](http://github.com/typesafehub/config) library for parsing filters configuration. See [documentation](http://github.com/typesafehub/config/blob/master/HOCON.md) for details of configuration format syntax.

The `problemName` field describes a type of problem MiMa found. At the moment it's one of:
  * MissingFieldProblem
  * MissingMethodProblem
  * UpdateForwarderBodyProblem
  * MissingClassProblem
  * AbstractClassProblem
  * FinalClassProblem
  * FinalMethodProblem
  * IncompatibleFieldTypeProblem
  * IncompatibleMethTypeProblem
  * IncompatibleResultTypeProblem
  * AbstractMethodProblem
  * IncompatibleTemplateDefProblem
  * MissingTypesProblem
  * CyclicTypeReferenceProblem
  * InaccessibleFieldProblem
  * InaccessibleMethodProblem
  * InaccessibleClassProblem

The command line tool also can generate filters definition for current set of problems it reports. Pass `--generate-filters` as argument to generate filters definition that is printed after all problems are reported. Note that `--generate-filters` will not generate filters for problems that are already filtered out with `--filters` option.