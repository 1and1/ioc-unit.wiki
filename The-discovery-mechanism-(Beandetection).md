The detection works by doing some initialisations and afterwards running a loop.

The following sets of data are used/manipulated:

|Name|Type of <p>Elements|Function|
|:----------------|---|-------------|
|classesToProcess |Class| the current set of classes to process |
|discoveredClasses|Class| the classes as found to be used as CDI-Beans |
|classesProcessed|Class| the classes already processed. They may not be found in classesToProcess anymore|
|classesToIgnore|Class| classes which may not be added to classesToProcess, this set is initialized by <ul><il>The Type of fields of the testclass and its superclasses annotated by @Mock |
|cdiClassPaths|URL| These can describe: <ul> <li> directories containing binary classfiles (i.e. target/classes, target/test-classes) </li> <li> all jars in the classpath containing a beans.xml.</li>|
|extensions|Extension|package: <p>javax.enterprise.inject.spi, later given back as result of getExtensions of the Deployment-Object|
|beansXml|BeansXml|as described above|

The detection works inside a loop which runs as long as classesToProcess is not empty.

For all classes in classesToProcess

Which are refered to by an entry of cdiClassPaths or are Extensions and can not be found in classesProcessed and classesToIgnore

is added to _discoveredClasses_, if it is no annotation
is added to _extensions_, if it is derived from Extension
The Annotations of the class are analyzed
**Interceptor**: leads to adding the class to beansXml._interceptors_
**Decorator**: leads to adding the class to beansXml._decorators_
**Stereotype** and **Alternative**: leads to adding the class to beansXml._enabledAlternativeStereoTypes_
**AdditionalClasses**: classes found in the value-array are added to classesToProcess
**AdditionalPackages**: for all classes found in the value-array: all classes which can be found in the package of the class are added to classesToProcess
**AdditionalClasspaths**: for all classes found in the value-array: all classes which can be found in the classpath of the classes are added to classesToProcess. Because of the restriction to cdiClasspaths, this means, that only classes in Jarfiles containing beans.xml are really subsequently handled.
**ActivatedAlternatives**:  for all classes found in the value-array are added to classesToProcess and to beansXml.enabledAlternatives
each annotation itself is added to classesToProcess, if it does not have the package org.jglue.cdiunit.
All superclasses of the class are added to classesToProcess
The types of all fields which are annotated with @Produces or @Inject are added to classesToProcess
The types of all methods which are annotated with @Produces or @Inject are added to classesToProcess





The classes used to create the container are discovered by first initializing a list of classes to be handled as seed.
This seed is extended subsequently. 


For each class
* 