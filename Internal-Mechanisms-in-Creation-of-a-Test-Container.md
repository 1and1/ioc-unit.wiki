Rules about building up a testing environment

Creation of new tests for complex modules sometimes can be quite cumbersome. In preparation of making that easier, the current mechanism will be described below, as analyzed by looking at the code.
# Principles
The tests are started inside a Weld-Standalone-Engine-Container.
To start the container a subclass of a _org.jboss.weld.environment.se.Weld-Object_ is created. The Container is created by calling _initialize_ at this object.

During _initialize_ the overloaded method _createDeployment_ is called. That gives the possibility to define which beans should be included.

_createDeployment_ creates a Object derived from the class: _org.jboss.weld.bootstrap.spi.Deployment_. 
This object contains a single _org.jboss.weld.bootstrap.spi.BeandeploymentArchive_

During the construction the following steps are taken:


The Deployment contains one single org.jboss.weld.bootstrap.spi.BeandeploymentArchive.
with the following features:

**id**: cdi-unit plus random UUID

**beanClasses**: some preconfigured Beans to be included to support some special features and the Beans as they are discovered by analyzing the Test-Class, Superclasses of that an used classes.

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


# Classpath


# CDI-UNIT



