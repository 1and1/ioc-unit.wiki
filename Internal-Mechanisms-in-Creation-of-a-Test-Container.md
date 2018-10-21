Rules about building up a testing environment

Creation of new tests for complex modules sometimes can be quite cumbersome. In preparation of making that easier, the current mechanism will be described below, as analyzed by looking at the code.
# Principles
## The container itself:
The tests are started inside a Weld-Standalone-Engine-Container.
To start the container a subclass of a _org.jboss.weld.environment.se.Weld-Object_ is created. The Container is created by calling _initialize_ at this object.

During _initialize_ the overloaded method _createDeployment_ is called. That gives the possibility to define which beans should be included.

As soon as the container is created a JNDI-Factory of type: _org.jglue.cdiunit.internal.naming.CdiUnitContextFactory_ is registered and the _Beanmanager_ as it was created by the container during _initialize_ is registered by the name "java:comp/BeanManager".

If during initialization an exception is encountered and the test-method might cover the type of the exception, the exception gets ignored. The container is not started and the testmethod returns immediately. This makes it possible to check for expected exceptions during the tests of cdi-unit by using @Test(expected ...)

After each test the container is closed by calling Weld##shutdown.

## creation of the deployment

Weld##_createDeployment_ creates a Object derived from the class: _org.jboss.weld.bootstrap.spi.Deployment_. 
This object contains a single _org.jboss.weld.bootstrap.spi.BeandeploymentArchive_
During the construction the following steps are taken:


The Deployment contains one single org.jboss.weld.bootstrap.spi.BeandeploymentArchive.
with the following features:

**id**: cdi-unit plus random UUID

**beanClasses**: The beans comprising the container:
* some preconfigured Beans to be included to support some special features 
* the Beans as they are discovered by analyzing the Test-Class, Superclasses of that an used classes. Weld will be informed that these classes belong to just one BeanDeploymentArchive, while they might be contained in the target-folder of the current maven run or be located in JAR-Files added as dependencies to the project. 

**beansXml**: a description of the beans.xml as it would be defined if the BeanDeploymentArchive was real

* a list of Interceptorclasses containing 
   * default - designed by cdi-unit and as 
   * discovered during analyzing the Test-Class
* a list of Decorator classes as discovered during analyzing the testclass
* a list of activated alternative classes as they get discovered during analyzing the testclass
* beanDiscoveryMode: BeanDiscoveryMode.ANNOTATED: Since as will be recognized later, the deployment already delivers all discovered beans, this mode should not be an issue. **TO Be Tested** 
* a list of alternative stereotypes
   * _ProducesAlternative_ defined by cdi-unit
   * Stereotype-Annotations discovered during analyzing but only if they are also annotated by @Alternative
* Scanning: EMPTY_SCANNING
* a URL **file:cdi-unit**
* a version: cdi-unit
* isTrimmed: false (weld 2.4)

## The discovery-mechanism


First so called cdi-Classpathes are identified. These are the currently created binary classfiles and all jars in the classpath containing a beans.xml.

The classes used to create the container are discovered by first initializing a list of classes to be handled as seed and by handling these classes and there superclasses subsequently. During the analyzing of these classes, further classes might be discovered to be included and so on.



For each class
* 


# Classpath


# CDI-UNIT



