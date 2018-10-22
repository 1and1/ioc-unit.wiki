The detection works by doing some initialisations and afterwards running a loop.

The following sets of data are used:

|Name|Type|Function|
|:----------------:|---|-------------|
| classesToProcess | Class | the current set of classes to process |
|discoveredClasses|Class| the classes as found to be used as CDI-Beans |
|classesProcessed|Class| the classes already processed. They may not be found in classesToProcess anymore|
|classesToIgnore|Class| classes which may not be added to classesToProcess, this set is initialized by <ul><il>The Type of fields of the testclass and its superclasses annotated by @Mock |
|cdiClassPaths|URL| These can describe: <ul> <li> directories containing binary classfiles (i.e. target/classes, target/test-classes) </li> <li> all jars in the classpath containing a beans.xml.</li>|


The detection works inside a loop which runs as long as classesToProcess is not empty.



The classes used to create the container are discovered by first initializing a list of classes to be handled as seed.
This seed is extended subsequently. 


For each class
* 