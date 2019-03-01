Java Virtual Machine arguments:


-D. (Define a Key:String:Value)

28

"Define". The meaning is similar to a preprocessor definition in C. The -D signifies that the definition is in the context of the application, and not in the Java interpreter context like any other option before the executable name.


The -cp, or CLASSPATH, is used as an option to the Java command. It is a parameter in the Java Virtual Machine or Java compiler that specifies the location of classes and packages which are defined by the user.


mvn install "-Dsomeproperty=propety value"
In pom.xml:

<properties>
    <someproperty> property from commandline </someproperty>
</properties>



export CATALINA_OPTS="-Dtransitclock.configFiles=/home/wsgi/transitclock/config/transitclockConfig.xml"
printenv CATALINA_OPTS

mvn install -DskipTests -Dtransitclock.configFiles=/home/wsgi/transitclock/config/transitclockConfig.xml

sudo cp web.war /usr/local/tomcat/webapps/.

