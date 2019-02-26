### Requirements
Model	vCPU:	t2.small
CPU Credits / hour:   12
Mem (GiB):  2
Storage  : 20Gb

### How to set Transitime

Edit ~/.bashrc
```
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```
_Restart session_

Installing Maven (**Java Development Kit** must be installed)
```
sudo apt-get update 
sudo apt-get upgrade
sudo apt-get install openjdk-8-jdk
sudo apt-get -y install maven
```

Test Maven install
```
mvn --version
```
It should Reply:
```
Apache Maven 3.3.9
Maven home: /usr/share/maven
Java version: 1.8.0_191, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-8-openjdk-amd64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.4.0-1075-aws", arch: "amd64", family: "unix"
```

### Requirements
```
sudo apt-get install -y git-core \
&& apt-get install -y vim
```

### Installing Tomcat
```
export TOMCAT_TGZ_URL=https://archive.apache.org/dist/tomcat/tomcat-8/v8.0.43/bin/apache-tomcat-8.0.43.tar.gz
cd /tmp
curl -fSL "$TOMCAT_TGZ_URL" -o tomcat.tar.gz
sudo mkdir /usr/local/tomcat
sudo tar -xvf tomcat.tar.gz --strip-components=1 -C /usr/local/tomcat
cd /usr/local/tomcat/bin
sudo ./startup.sh 
```
You should navigate to tomcat
```
http://localhost:8080/
```
### Installing MySQL
```
sudo apt install mysql-server
```
Creating User
```
CREATE USER 'gpscontrol'@'localhost' IDENTIFIED BY 'qazwsxedc';
GRANT ALL PRIVILEGES ON * . * TO 'gpscontrol'@'localhost';
```

### Installing json parser so we can read API key for CreateAPIKey output
```
cd /tmp
wget http://stedolan.github.io/jq/download/linux64/jq
chmod +x ./jq
sudo cp jq /usr/bin/
```

### Compile Transitime:
```
cd ~
git clone https://github.com/TheTransitClock/transitime.git
cd transitime
# to Compile all the project
mvn install -DskipTests
```
It should reply:
```
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building transitclock 2.0.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-install-plugin:2.5.2:install (default-install) @ transitclock ---
[INFO] Installing /home/wsgi/transitime/pom.xml to /root/.m2/repository/TheTransitClock/transitclock/2.0.0-SNAPSHOT/transitclock-2.0.0-SNAPSHOT.pom
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO] 
[INFO] transitclockBarefootClient ......................... SUCCESS [  7.867 s]
[INFO] transitclockTraccarClient .......................... SUCCESS [ 10.764 s]
[INFO] transitclockCore ................................... SUCCESS [01:34 min]
[INFO] transitclockApi .................................... SUCCESS [  9.170 s]
[INFO] transitclockWebapp ................................. SUCCESS [  3.328 s]
[INFO] transitclockQuickStart ............................. SUCCESS [ 22.666 s]
[INFO] transitclock ....................................... SUCCESS [  0.002 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 02:28 min
[INFO] Finished at: 2019-02-21T23:51:51+00:00
[INFO] Final Memory: 140M/812M
[INFO] ------------------------------------------------------------------------

```

### Creating directories for the app
```
mkdir ~/transitclock
mkdir ~/transitclock/db
mkdir ~/transitclock/config
mkdir ~/transitclock/logs
mkdir ~/transitclock/cache
mkdir ~/transitclock/data
mkdir ~/transitclock/test
mkdir ~/transitclock/test/config
```
### Copy Compiled jars to final app directories
```
cd ~/transitime/transitclock/target
cp *.jar ~/transitclock/
cd ~/transitime/transitclockApi/target
sudo cp api.war  /usr/local/tomcat/webapps/.
cd ~/transitime/transitclockWebapp/target
sudo cp web.war /usr/local/tomcat/webapps/.

```

### Generate Schemes
```
cd ~/transitclock/
sudo java -jar SchemaGenerator.jar -o /tmp -p org.transitclock.db.structs
sudo java -jar SchemaGenerator.jar -o /tmp -p org.transitclock.db.webstructs
cd db
cp /tmp/*.sql .

```
### Creating MySQL Database 
mysql -u gpscontrol -p
```
create database gohart;
```
### Creating Tables with previously Schemes
```
cd ~/transitclock/db
mysql -u gpscontrol -p -D gohart < ddl_mysql_org_transitclock_db_structs.sql 
mysql -u gpscontrol -p -D gohart < ddl_mysql_org_transitclock_db_webstructs.sql 
```
### Importing GTFS static data using processGTFSFile.jar

_First must Set up configuration files for processGTFSFile importer_

```
sudo vim  ~/transitclock/config/transitclockConfig.xml
```
Insert the Following:
```
<?xml version="1.0" encoding="UTF-8"?>
<transitime>
 <modules>
        <optionalModulesList>org.transitclock.avl.GtfsRealtimeModule</optionalModulesList>
    </modules>
    <autoBlockAssigner><autoAssignerEnabled>true</autoAssignerEnabled></autoBlockAssigner>
    <core>
        <agencyId>02</agencyId>
    </core>
    <avl>
        <gtfsRealtimeFeedURI>http://realtime.prod.obahart.org:8088/vehicle-positions</gtfsRealtimeFeedURI>
                <url>http://realtime.prod.obahart.org:8088/vehicle-positions</url>
        <!-- URL for GTFS realtime vechicle location stream -->
               <!--  commented out for now for ease of use -->
   <!--      <minLatitude>30.145125</minLatitude>   
        <maxLatitude>30.517681</maxLatitude>
        
        <minLongitude>-98.072043</minLongitude>
        <maxLongitude>-97.495917</maxLongitude>   -->
    </avl>
    <hibernate>
        <configFile>/home/wsgi/transitclock/config/hsql_hibernate.cfg.xml</configFile>
    </hibernate>
</transitime>

```
_Setting up HSQL Hibernate Object-Relational Mapping (ORM)_
```
sudo vim  ~/transitclock/hsql_hibernate.cfg.xml
```
Insert the Following:
```
<?xml version = "1.0" encoding = "utf-8"?>
<!DOCTYPE hibernate-configuration SYSTEM 
"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
   <session-factory>
      <property name = "hibernate.dialect">
         org.hibernate.dialect.MySQLDialect
      </property>
      <property name = "hibernate.connection.driver_class">
         com.mysql.jdbc.Driver
      </property>
      <!-- Assume test is the database name -->
      <property name = "hibernate.connection.url">
         jdbc:mysql://localhost/gohart
      </property>
      <property name = "hibernate.connection.username">
         gpscontrol
      </property>
      <property name = "hibernate.connection.password">
         qazwsxedc
      </property>
      <!-- List of XML mapping files -->
   </session-factory>
</hibernate-configuration>
```
_Setting up logbackGtfs.xml_
```
sudo vim  ~/transitclock/config/logbackGtfs.xml 
```
Insert the Following:
```
<!-- This is the configuration file for the logback logging system. This file 
     will be used if it is in the classpath (because logback looks for the file
     logback.xml in the classpath) or if explicitly invoked using the 
     Java param -Dlogback.configurationFile=/DIR/src/main/config/logbackGtfs.xml
  -->

<configuration scan="true" scanPeriod="30 seconds">

  <!-- Need to use TIMESTAMP when using FileAppender instead of
       RollingFileAppender -->
  <timestamp key="TIMESTAMP" datePattern="yyyy/MM/dd" />

  <property name="LOG_FILE_ROOT"
            value="${transitclock.logging.dir:-/Logs}/${transitclock.core.agencyId:-DEFAULT}/gtfsConfig/" />

  <!-- For writing log info to console.  -->
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%n%d{HH:mm:ss.SSS} %-5level - %msg%n</pattern>
    </encoder>
  </appender>

  <!-- For writing to logfile -->
  <appender name="LOGFILE" class="ch.qos.logback.core.FileAppender">
    <file>${LOG_FILE_ROOT}/${TIMESTAMP}/gtfsConfig.log</file>
    <append>true</append>
    <encoder>
      <charset>UTF-8</charset>
      <pattern>%n%d{HH:mm:ss.SSS} %-5level - %msg%n</pattern>
    </encoder>
  </appender>

   <!-- Separate file for config parameters logging -->
  <appender name="CONFIG" class="ch.qos.logback.core.FileAppender">
    <file>${LOG_FILE_ROOT}/${TIMESTAMP}/configParams.log</file>
    <encoder>
      <charset>UTF-8</charset>
      <pattern>%n%d{HH:mm:ss.SSS} %-5level - %msg%n</pattern>
    </encoder>
  </appender>
 
  <!-- Special appender so that can log errors and warnings so they can be
       output at end of GTFS processing in a nice coherent way.
   -->
  <appender name="GTFS_CUSTOM_APPENDER" class="org.transitclock.gtfs.GtfsLoggingAppender">
  </appender>
  
  <!--======================================================-->
  <!--=============== Loggers defined here =================-->
  <!--======================================================-->

  <!-- Specify various loggers. This where the logging
       level is specified for each class. 
    -->

  <logger name="org.transitclock" 
          level="info" additivity="true">
    <appender-ref ref="GTFS_CUSTOM_APPENDER" />
  </logger>

  <logger name="org.transitclock.config"
          level="info" additivity="false">
    <appender-ref ref="CONFIG" />
  </logger>

  <logger name="org.transitclock.gtfs.PathProcessor" 
          level="info" additivity="true">
    <appender-ref ref="GTFS_CUSTOM_APPENDER" />
  </logger>

  <logger name="org.transitclock.gtfs.DbWriter" 
          level="debug" additivity="true">
    <appender-ref ref="GTFS_CUSTOM_APPENDER" />
  </logger>

  <logger name="org.transitclock.gtfs.DbConfig" 
          level="debug" additivity="true">
    <appender-ref ref="GTFS_CUSTOM_APPENDER" />
  </logger>
<!--
-->

  <!--  In order to log the hibernate SQL queries need to set org.hibernate.SQL
        to debug. To show the values of the parameters need to set
        org.hibernate.type to trace. Probably also want to set in
        hibernate.cfg.xml the properties format_sql and use_sql_comments
        to true so that the output of the SQL looks nice and includes the
        SQL comments.
        NOTE: Turning on this logging can greatly slow things down.
        When inserting 10000 rows of AVLReports the time increated
        from about 2.5 seconds to 10 seconds when the sql logging
        was enabled. So don't use all the time! -->
<!--
  <logger name="org.hibernate.SQL" level="debug" additivity="false">
    <appender-ref ref="STDOUT" />
  </logger>
  <logger name="org.hibernate.type" level="trace" additivity="false">
    <appender-ref ref="STDOUT" />
  </logger>
-->

  <!-- Set default level of logging. -->
  <root level="info">          
    <appender-ref ref="LOGFILE" />
    <!-- <appender-ref ref="STDOUT" /> -->
  </root>

</configuration>
```
### Downloading GTFS File
```
cd ~/transitclock/data
wget  http://www.gohart.org/google/google_transit.zip
```
### Processing GTFSFile
```
cd ~/transitclock
java \
-Xmx1024M \
-Dtransitclock.logging.dir=/home/wsgi/transitclock/logs \
-Dtransitclock.core.agencyId=gohart \
-Dtransitclock.configFiles=/home/wsgi/transitclock/config/transitclockConfig.xml  \
-Dlogback.configurationFile=/home/wsgi/transitclock/config/logbackGtfs.xml \
-jar ./GtfsFileProcessor.jar \
-gtfsZipFileName /home/wsgi/transitclock/data/google_transit.zip \
-maxTravelTimeSegmentLength 400
```

### Creating API KEY
```
java \
-jar /usr/local/transitclock/CreateAPIKey.jar \
-c "/home/wsgi/transitclock/config/transitclockConfig.xml" \
-d "API Key" -e "jorgemacias@hotmail.com" -n "Jorge Macias" -p "123456" -u "http://transitime.dwim.mx"
``` 

Response:
```
ApiKey [applicationName=Jorge Macias, key=c724b1e1, applicationUrl=http://transitime.dwim.mx, email=jorgemacias@hotmail.com, phone=123456, description=API Key]
```
### Accesing Api keys from MySQL
```
mysql> select * from ApiKeys;
+-----------------+----------------+---------------------------+-------------+-------------------------+--------+
| applicationName | applicationKey | applicationUrl            | description | email                   | phone  |
+-----------------+----------------+---------------------------+-------------+-------------------------+--------+
| Jorge Macias    | c724b1e1       | http://transitime.dwim.mx | API Key     | jorgemacias@hotmail.com | 123456 |
+-----------------+----------------+---------------------------+-------------+-------------------------+--------+
```

### Creating WebAgency
```
java \
-Xmx1024M \
-Dtransitclock.core.agencyId=gohart \
-Dtransitclock.logging.dir=/home/wsgi/transitclock/logs \
-Dtransitclock.configFiles=/home/wsgi/transitclock/config/transitclockConfig.xml  \
-jar ./Core.jar
```

### Import AVL 
```
COPY avlreports FROM '/usr/local/transitclock/data/avl.csv
```
