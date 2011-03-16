## Install required libraries

One of the testing libraries used with emite is not installed on the maven repository. To install manually you have to go to the emite project folder and type:
`mvn install:install-file -DgroupId=org.tigase -DartifactId=tigase-xmltools -Dversion=2.3.0 -Dpackaging=jar -Dfile=lib/tigase-xmltools-2.3.0.jar`
## Generate eclipse project

Run eclipse maven goal to generate an appropiate eclipse project:
`mvn eclipse:eclipse`

After generating the project, some errors in the project may be shown. Here's some info about them (and how to remove it): [[http://blog.inventivesoftware.com.au/2010/03/project-xxx-does-not-have-any-gwt-sdks.html]]

One solution is to lower the severity in eclipse: `Window => Preferences => Google => Errors/Warnings => Project structure and SDKs => Missing SDK => Warning`
