Rules about building up a testing environment

Creation of new tests for complex modules sometimes can be quite cumbersome. In preparation of making that easier, the current mechanism will be described below, as analyzed by looking at the code.
# Principles
The tests are started inside a Weld-Standalone-Engine-Container.

## General approach to create the cdi-container:
To start the container a subclass of a _org.jboss.weld.environment.se.Weld-Object_ is created. The Container is created by calling _initialize_ at this object.

During _initialize_ the overloaded method _createDeployment_ is called. That gives the possibility to define which beans should be included.

As soon as the container is created a JNDI-Factory of type: _org.jglue.cdiunit.internal.naming.CdiUnitContextFactory_ is registered and the _Beanmanager_ as it was created by the container during _initialize_ is registered by the name "java:comp/BeanManager".

If during initialization an exception is encountered and the test-method does cover the type of the exception, the exception gets ignored. The container is not started and the testmethod returns immediately. This makes it possible to check for expected exceptions during the tests of cdi-unit by using @Test(expected ...)

After each test the container is closed by calling Weld##shutdown.

## creation of the deployment

Weld##_createDeployment_ creates an object derived from the class: _org.jboss.weld.bootstrap.spi.Deployment_. 

During creation an algorithm is used to discover the classes which should comprise the container. This algorithm 

* first analyzes the testclass, 
* looks at the superclasses of the testclass,  
* evaluates special annotations
* evaluates injectionpoints of the discovered classes

it will be discribed in more detail below. In the following it will be refered to by the name **Beandetection**.  

In the case of cdi-unit-tests, this object contains a single _org.jboss.weld.bootstrap.spi.BeandeploymentArchive_
with the following features:

**id**: cdi-unit plus random UUID

**beanClasses**: The beans that should comprise the container:
* some preconfigured Beans to be included to support some special features 
* the Beans as they are discovered by _Beandetection_. Weld will be informed that these classes belong to just one BeanDeploymentArchive, even if they might be contained in the target-folder of the current maven run or be located in JAR-Files added as dependencies to the project. 

**beansXml**: a description of the beans.xml as it would be defined if the BeanDeploymentArchive was real

* a list of Interceptorclasses containing 
   * default - designed by cdi-unit and as 
   * discovered during analyzing the Test-Class (_Beandetection_)
* a list of Decorator classes (_Beandetection_)
* a list of activated alternative classes(_Beandetection_)
* beanDiscoveryMode: BeanDiscoveryMode.ANNOTATED: But: The deployment already delivers all discovered beans. Therefore this mode should not be an issue. **TODO to be tested** 
* a list of alternative stereotypes
   * _ProducesAlternative_ defined by cdi-unit
   * Stereotype-Annotations discovered _Beandetection_ but only if they are also annotated by @Alternative
* Scanning: EMPTY_SCANNING **TODO meaning?**
* an URL "file:cdi-unit"
* a version: "cdi-unit"
* isTrimmed: false (weld 2.4) **TODO meaning?**

## The discovery-mechanism (_Beandetection_)

The following sets are used:

|Name|Function|
|:----------------:|-------------|
|classesToProcess| the current set of classes to process |
|discoveredClasses| the classes as found to be used as CDI-Beans |
|classesProcessed| the classes already processed. They may not be found in classesToProcess anymore|
|classesToIgnore| classes which may not be added to classesToProcess|


First so called cdi-Classpathes are identified. These are the currently directories containing binary classfiles (i.e. target/classes, target/test-classes) and all jars in the classpath containing a beans.xml.


The classes used to create the container are discovered by first initializing a list of classes to be handled as seed.
This seed is extended subsequently. 


For each class
* 


# Classpath


# CDI-UNIT



