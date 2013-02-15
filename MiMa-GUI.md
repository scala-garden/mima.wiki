Using the MiMa GUI tool
=======================

Simply double click on the downloaded jar and MiMa will start. If this is the
first time you are running MiMa you will be asked to accept the End User
License Agreement (EULA). Once accepted, it will remember it so that you will
not be asked again.

[[images/gui/1-eula.png]]

After clicking ``Next`` you will be asked to select the libraries' JAR that you
want to compare.

[[images/gui/2-select-libs.png]]

To correctly perform the analysis MiMa needs that all the libraryy dependencies
are added in the ``Library classpath``. For convenience, MiMa tries to
automatically add the Java Runtime Environment (JRE) libraries.

[[images/gui/3-select-lib-classpath.png]]

Once the classpath has been correctly set up, click ``Next``. This will start
the analysis and MiMa will compare all classfiles looking for binary
incompatibilities between the two releases. MiMa analysis time is typically
short however it does depends on the size of your library and its dependencies.
When MiMa analysis is complete, you will see a table containing a list of
diagnosed incompatibilities. When clicking on a row, a panel providing all
details about the selected incompatibility is displayed. Simply use the up/down
keyboards' keys to navigate through the incompatibilities, the panel displaying
the description will update accordingly. Filters can be composed to narrow down
a specific issue.

[[images/gui/4-result-issue-selected.png]]

Last, in the bottom-right corner it is reported the number of collected
incompatibilities.

[[images/gui/4-result-number-incompatibilities.png]]

