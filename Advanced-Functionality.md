
# Advanced Functionality


## JSystem Automation Framework
Advanced Functionality Overview

The JSystem Automation Framework advanced functionality chapter details the JSystem Automation Framework and drills down into the application explaining the flexible and dynamic elements that make up the unique and highly advanced automation testing framework, detailing the architecture of the JRunner and understanding how to increase control over scenario execution as well as issues relevant to large scale projects.

### Controlling Executions

When performing an execution of a scenario, the JRunner JVM spawns a child JVM that executes the scenario. The child JVM activates the "**ant**" interpreter and passes it the interpreter to the scenario file path.

After spawning the JVM the JRunner opens a server socket and waits for the tests JVM to open and make a connection to the JRunner. Once scenario execution starts, the tests JVM opens a connection to the JRunner and synchronization messages and reporter messages pass between JVMs.

The classpath of the child JVM is set to be the classpath of the JRunner JVM, the ant that the tests JVM works with can be found under the directory  "**JRunner install/thirdparty/ant**".

### JRunner Run Modes

In order to conserve computer resources while executing scenarios the JRunner JVM and the test execution JVM have been separated.

The JRunner has three execution modes:

- **Run Mode 1** - The default run mode where one JVM is created for the whole scenario execution.
- **Run Mode 2** - A new JVM is created for each test.
- **Run Mode 4** - A new JVM is created for each sub scenario.

"**Run Mode 2**" was developed to perform very long test and scenario runs that can exhaust the test JVM and cause an execution failure, thus a new JVM is spawned for each test. As a result, when implementing "**Run Mode 2**" special considerations must be made for extended running time as well as the fact that data cannot be shared using JVM heap space functionality.

In order to relieve these two limitations "**Run Mode 4**" was developed, in this run mode a JVM is allocated for each sub-scenario, so that tests in the same sub scenario can share the JVM heap space and execution, greatly increasing test execution speed.

In order to configure a "**Run Mode**" set the property "**run.mode**" in "**JSystem properties**".

In the default "**Run Mode 1**" do not write anything or write "**Run.mode =1**", when using "**Run mode 2**" write "**run.mode=2**", and when using "**Run.mode 4**" write "**run.mode=4**".

### Test JVM Parameters

In many cases the user requires control of the java parameters that are passed to the test JVM. The most common use for this is to change the default memory allocation or to enable remote debugging of the test JVM.
In order to set the test JVM parameters add and or alter the **"test.vm.params**" properties in the "**jsystem.properties**" file.

The two following example are provided:

- In order to alter memory allocation **: test.vm.params=-Xms32M –Xmx1024M.**
- To perform a debugging test execution: **test.vm.params= -classic -Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt\_socket,address=8787,server=y,suspend=y|**

### JRunner Classpath

Automation projects with JSystem are Java projects, like all java projects when the project grows, additional libraries (jars) need to be added, and the order of the jars becomes important to avoid and understand conflicts.

### Jars Order in a Class Path

The class loader of the JRunner loads jars from the following libraries in the following order:

1. JRunner/thirdparty/ant/lib

1. JRunner/thirdparty/commonLib
2. JRunner/thirdparty/lib
3. JRunner/customer\_lib
4. JRunner/lib
5. user additional libs (see next section)
6. automation project lib (lib folder in test project)
7. automation project tests


### Adding User Jars

In order to add "**jars"** that do not reside in one of the above folders, use the property "**lib.dirs**" in the "**jsystem.properties**" file. Jars should be separated with a semicolon.

**For Example: lib.dirs=c:/additionaljars/myJar.jar; c:/additionaljars/mySecondJar.jar**

### Shutdown Hooks

In order to add threads that will be invoked when the test JVM terminates and when the JRunner exit using the property "**shutdown.threads**" in the "**jsystem.properties**" file.

**For Example: shutdown.threads=com.ignis.ShutDownThread;com.myproject.ShutDown2**

### Output Redirect

By default, all JRunner output is dumped in the JRunner console. In order to redirect the output of the JRunner to a file use the property "**stdout.file.name**" in the "**jsystem.properties**" file.

**For Example: stdout.file.name=c:/temp/myOutputFile.txt**

In order to disable the dumping of JRunner output to the consol set the property to "**console.disable**" in the "**jsystem.properties**" and the file to true.

### Reducing Memory Consumption in Long Runs

During scenario execution, a summary of the test execution is stored in the JRunner heap for each test that is executed. When a long run is performed this might cause the JRunner to halt.

In order to disable summary information accumulation set the value of the "**summary.disable**" property in "**jsystem.properties**" file to true.

