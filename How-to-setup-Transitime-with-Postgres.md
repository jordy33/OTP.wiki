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
### Installing Drivers
```
cd /tmp
wget https://jdbc.postgresql.org/download/postgresql-42.2.5.jar
sudo cp postgresql-42.2.5.jar  /usr/local/tomcat/lib/.
wget https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.47.tar.gz
tar -xvf mysql-connector-java-5.1.47.tar.gz
sudo cp mysql-connector-java-5.1.47 /usr/local/tomcat/lib/.
```

### Configuring server.xml
```
cd /home/wsgi/transitime/transitclock/src/main/resources/tomcat/config
sudo cp ./server.xml /usr/local/tomcat/conf/server.xml 
```
sudo vim /usr/local/tomcat/conf/server.xml
```
  <GlobalNamingResources>
    <!-- Editable user database that can also be used by
         UserDatabaseRealm to authenticate users
    -->
    <Resource name="UserDatabase" auth="Container"
              type="org.apache.catalina.UserDatabase"
              description="User database that can be updated and saved"
              factory="org.apache.catalina.users.MemoryUserDatabaseFactory"
              pathname="conf/tomcat-users.xml" />
<Resource name="jdbc/postgres" auth="Container"
      type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"
      url="jdbc:postgresql://127.0.0.1:5432/gohart"
      username="postgres" password="transitclock" maxTotal="20" maxIdle="10" maxWaitMillis="-1"/>
  </GlobalNamingResources>
```
### Installing Posgres
```
sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -sc)-pgdg main"
wget -q -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-9.6
sudo apt-get install -y postgresql-client
sudo -u postgres psql
```
Setup password for postgres:
```
postgres=# \password
Enter new password: transitclock
Enter it again: transitclock
postgres=# \q
```
### Change postgress access:
```
sudo vim /etc/postgresql/9.6/main/pg_hba.conf
```
Change:
```
local   all             postgres                                peer
```
by:
```
local   all             postgres                                md5
```
Restart Postgres
```
sudo service postgresql restart
```
Check if works: 👍  
```
export PGPASSWORD=transitclock
psql -U postgres -c "SELECT EXTRACT(DAY FROM TIMESTAMP '2001-02-16 20:38:40');"
```

Postgress parameters:
```
psql \
	-h "Host" \
	-p "port" \
	-U "user" \
	-d "database" \
	-c "command"
```
By example:
```
psql -h "127.0.0.1" -p "5432" -U postgres -c "SELECT EXTRACT(DAY FROM TIMESTAMP '2001-02-16 20:38:40');"
```


### Create Postgres Database and Tables with previously Schemes
```
sudo -u postgres psql
CREATE DATABASE gohart;
\q
sudo -u postgres psql -d gohart -f ./ddl_postgres_org_transitime_db_structs.sql
sudo -u postgres psql -d gohart -f ./ddl_postgres_org_transitime_db_webstructs.sql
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
```
### Configure Transitime:
sudo vim ~ /home/wsgi/transitime/transitclock/src/main/resources
```
<diskStore path="/home/wsgi/transitime/transitclock/cache" />
```
# to Compile all the project
```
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
### Creating Postgres Database 
sudo -u postgres psql
```
create database gohart;
\q
```
### Creating Tables with previously Schemes
```
cd ~/transitclock/db
sudo -u postgres psql -d gohart -f ./ddl_postgres_org_transitclock_db_structs.sql 
sudo -u postgres psql -d gohart -f ./ddl_postgres_org_transitclock_db_webstructs.sql 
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
        <!-- <optionalModulesList>org.transitime.core.schedBasedPreds.SchedBasedPredsModule;org.transitime.avl.GtfsRealtimeModule</optionalModulesList> -->
        <!-- GtfsRealtimeModule read a GTFS vehicle location feed as the source of AVL data. -->
        <!-- PredictionAccuracyModule is used to store the transiTime prediction and record their accuracy. Look in class for comments explaining detail. -->
        <!-- GTFSRealtimePredictionAccuracyModule is used to store an alternative source of predictions and again record there accuracy based on actual arrival/departure times -->
        <optionalModulesList>org.transitime.avl.GtfsRealtimeModule;org.transitime.core.predAccuracy.PredictionAccuracyModule;org.transitime.core.predAccuracy.gtfsrt.GTFSRealtimePredictionAccuracyModule</optionalModulesList>
    </modules>
    <gtfs>
        <routeIdFilterRegEx>2</routeIdFilterRegEx>
    </gtfs>
    <predAccuracy>
        <pollingRateMsec>240000</pollingRateMsec>
        <!-- This value is used by GTFSRealtimePredictionAccuracyModule to pick up feed to compare against transitime feed -->
        <gtfsTripUpdateUrl>http://realtime.prod.obahart.org:8088/trip-updates</gtfsTripUpdateUrl>
    </predAccuracy>

    <autoBlockAssigner>
                <autoAssignerEnabled>true</autoAssignerEnabled>
                <ignoreAvlAssignments>false</ignoreAvlAssignments>
                <allowableEarlySeconds>600</allowableEarlySeconds>
                <allowableLateSeconds>600</allowableLateSeconds>
    </autoBlockAssigner>
    <core>
        <predictionGeneratorClass>org.transitime.core.predictiongenerator.kalman.KalmanPredictionGeneratorImpl</predictionGeneratorClass>
        <maxDistanceFromSegment>30000</maxDistanceFromSegment>
        <holdingTimeGeneratorClass></holdingTimeGeneratorClass>
    </core>
    <avl>
        <!-- URL for GTFS realtime vechicle location stream. Changed name in versions do use both for the moment. -->
        <gtfsRealtimeFeedURI>GTFSRTVEHICLEPOSITIONS</gtfsRealtimeFeedURI>
                <url>GTFSRTVEHICLEPOSITIONS</url>
                <!--  These are the values used for Irish Rail. -->
        <!-- <minLongitude>-10.725</minLongitude>
        <maxLongitude>-5.35</maxLongitude>
        <minLatitude>51.35</minLatitude>
        <maxLatitude>55.45</maxLatitude>
         -->
        <!--  defaults are for north america so only need this if we are not using data from there. -->
        <!--  These are the values used for CAPMETRO in Austin, Texas. -->
        <!-- <minLatitude>30.145125</minLatitude>
        <maxLatitude>30.517681</maxLatitude>

        <minLongitude>-98.072043</minLongitude>
        <maxLongitude>-97.495917</maxLongitude>
         -->

        <feedPollingRateSecs>30</feedPollingRateSecs>

    </avl>
    <db>
        <dbName>gohart</dbName>
        <dbHost>localhost:5432</dbHost>
        <dbType>postgresql</dbType>
        <dbUserName>postgres</dbUserName>
        <dbPassword>transitclock</dbPassword>
    </db>
    <hibernate>
        <configFile>/usr/local/transitclock/config/hibernate.cfg.xml</configFile>
    </hibernate>
<web>
        <mapTileUrl>http://tile.openstreetmap.org/{z}/{x}/{y}.png</mapTileUrl>
        <mapTileCopyright>openstreetmap</mapTileCopyright>
    </web>
</transitime>

```
_Setting up HSQL Hibernate Object-Relational Mapping (ORM)_
```
sudo vim  ~/transitclock/hsql_hibernate.cfg.xml
```
Insert the Following:
```
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE hibernate-configuration SYSTEM 
"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">

<hibernate-configuration>
 <session-factory>
   <!-- Specify where database being used -->
   <property name="hibernate.dialect">
      org.hibernate.dialect.PostgreSQLDialect
   </property>
   <property name="hibernate.connection.driver_class">
      org.postgresql.Driver
   </property>

   <!-- Enable full SQL logging that also shows the
        parameters being used. show_sql is not really
        useful since it duplicates the output of the SQL.
        format_sql makes sql more readable but takes up
        more space. OK for now but should disable in the
        future. use_sql_comments adds comments that might
        be nice, but again, should probably be disabled
        in the future. -->
   <!-- <property name="show_sql">true</property> -->
   <property name="format_sql">true</property> 
   <property name="use_sql_comments">true</property> 

   <!--  Configure the C3P0 db connection pooler. Setting any of the
         following params tells Hibernate to use this pooler. It is 
         important to use this one instead of the standard hibernate one
         because the Hibernate one is not for use in production.
         Documentation on the parameters for C3P0 can be found at
         https://community.jboss.org/wiki/HowToConfigureTheC3P0ConnectionPool
         and http://www.mchange.com/projects/c3p0/index.html#appendix_d -->
   <!-- Default min_size is 1 but want to make sure that can have at
        least a couple of db access happening simultaneously without
        having to create an additional connection. -->
   <property name="hibernate.c3p0.min_size">2</property>
   <!-- Default max_size is 100 but that seems excessive -->
   <property name="hibernate.c3p0.max_size">20</property>
   <!-- Default timeout is 0s (forever) but want to reclaim connections 
        if not used for more than 5 minutes so don't get too many 
        connections. -->
   <property name="hibernate.c3p0.timeout">300</property>
   <!-- Default max_statements is 0 but since will be doing lots of logging
        of data using the same query caching some prepared statements could
        easily speed things up. --> 
   <property name="hibernate.c3p0.max_statements">50</property>  
 
   <!-- When doing lots of writes, such as logging AVL data and other
        such regularlly occurring data then want to batch the requests
        to improve efficiency. Info online indicates that a value of
        between 5 and 30 is best. So using 25. 

        NOTE: when timed where program and db running on same laptop
        setting batch_size to 25 actually hurt performance by a few
        percent. Probably much more important when db is remote and
        network traffic could bog down the thread that is writing. -->
   <property name="hibernate.jdbc.batch_size">25</property>  
 
   <!-- Configure db settings. Currently commented out because this
        can be done programmatically by HibernateUtils using
        command line arguments so that some apps, like the 
        website, can connect to multiple project dbs. But you can
        uncomment this part and set the db parameters here. -->

   <property name="hibernate.connection.url">
      jdbc:postgresql://localhost:5432/gohart
   </property>
   <property name="hibernate.connection.username">
      postgres
   </property>
   <property name="hibernate.connection.password">
      transitclock
   </property>


   <!-- List of XML mapping files. Commented out because adding
        the classes programatically via AnnoatedClassesList so
        that when the classes change don't need to modify all
        of the hibernate config files. -->
   <!-- <mapping class="org.transitime.modules.structures.AVLReport"/>  -->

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
-Dtransitclock.logging.dir=/home/wsgi/transitclock/logs \
-jar /home/wsgi/transitclock/CreateAPIKey.jar  \
-c "/home/wsgi/transitclock/config/transitclockConfig.xml" \
-d "API Key" -e "jorgemacias@hotmail.com" -n "gohart" -p "525548885144" -u "http://transitime.dwim.mx"
``` 

Response:
```
ApiKey [applicationName=02, key=7af35040, applicationUrl=http://transitime.dwim.mx, email=jorgemacias@hotmail.com, phone=525548885144, description=API Key]
```
### Accesing Api keys from postgres
```
sudo -u postgres psql
\l
\c gohart
\dt
select * from ApiKeys;
```
Result
```
 applicationname | applicationkey |      applicationurl       | description |          email          |    phone     
-----------------+----------------+---------------------------+-------------+-------------------------+--------------
 Jorge Macias    | c724b1e1       | http://transitime.dwim.mx | API Key     | jorgemacias@hotmail.com | 525548885144
 02              | 7af35040       | http://transitime.dwim.mx | API Key     | jorgemacias@hotmail.com | 525548885144
 gohart          | bed5097f       | http://transitime.dwim.mx | API Key     | jorgemacias@hotmail.com | 525548885144

```
### Creating API
This server talks to core using RMI calls to get the information to support the REST service calls.
This is the web API for TheTransitClock and can be built by
```
cd ~/transitime/transitclockApi
mvn install -Dtransitclock.configFiles=/home/wsgi/transitclock/config/transitclockConfig.xml
cd target
sudo cp api.war /usr/local/tomcat/webapps/.
```
### Creating WebAgency
This is the web application for TheTransitClock and can be built by
```
cd ~/transitime/transitclockWebapp
mvn install -Dtransitclock.configFiles=/home/wsgi/transitclock/config/transitclockConfig.xml
cd target
sudo cp web.war /usr/local/tomcat/webapps/.
```
This produces a war file for deployment web.war in the target directory.
You will need to configure the location of the transitclockConfig.xml file as a command line argument:

The exact place to do this depends on how you're running TheTransitClock. In Eclipse, add this as a VM argument in the run configuration for Tomcat. In a bash script, add it to CATALINA_OPTS before Tomcat starts up.

The transitclockConfig.xml file in turn is used to specify the location of the database and the hibernate file.

You will also need to configure the key for accessing the transitclockApi in the template/includes.jsp file. You can use the CreateAPIKey application in TheTransitClock to create a test/demo key. This you may already have done as part of the setup of transitclockApi.

export APIKEY=7af35040
export JAVA_OPTS='-Dtransitime.apikey=7af35040'


### Running Transit Clock
```
cd ~/transitclock
java \
-Xmx1024M \
-Dtransitclock.timezone=CST \
-Dtransitclock.logging.dir=/home/wsgi/transitclock/logs \
-Dtransitclock.configFiles=/home/wsgi/transitclock/config/transitclockConfig.xml  \
-Dtransitclock.core.agencyId=02 \
-Dtransitclock.core.dbName=gohart \
-Dtransitclock.db.dbType=postgresql \
-Dtransitclock.db.dbHost=localhost:5432 \
-Dtransitclock.db.dbUserName=postgres \
-jar ./Core.jar 02 ip-172-31-46-96 gohart postgresql localhost:5432 postgres transitclock
```
## Import AVL 
```
COPY avlreports FROM '/usr/local/transitclock/data/avl.csv
```



