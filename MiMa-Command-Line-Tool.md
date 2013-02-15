Using MiMa from the Command Line
================================

After downloading the command line tool, you can invoke it as follows:

```bash
$ java -jar <path/to/mima-reporter-assembly.jar> \
  --prev <path/to/previous.jar> \
  --curr <path/to/next/jar>
```

This will print all incompatibilities to directly to the console.
