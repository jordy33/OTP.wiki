### Requirements
Model	vCPU:	t2.small
CPU Credits / hour:   12
Mem (GiB):  2
Storage  : 8Gb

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
sudo git clone https://github.com/TheTransitClock/transitime.git
cd transitime
# to Compile all the project
sudo mvn install -DskipTests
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

### Location of files:
```
/usr/local is a place where software usable by all users can be installed by an administrator.
```
### Create directories for app
```
sudo mkdir ~/transitclock
sudo mkdir ~/transitclock/db
sudo mkdir ~/transitclock/config
sudo mkdir ~/transitclock/logs
sudo mkdir ~/transitclock/cache
sudo mkdir ~/transitclock/data
sudo mkdir ~/transitclock/test
sudo mkdir ~/transitclock/test/config
```
### Copy Compiled jars to final app directories
```
cd ~/transitime/transitclock/target
sudo cp *.jar ~/transitclock/
cd ~/transitime/transitclockApi/target
sudo cp api.war  /usr/local/tomcat/webapps/.
cd ~/transitime/transitclockWebapp/target
sudo cp web.war /usr/local/tomcat/webapps/.
cd ~/transitime/transitclock/target/classes
sudo cp ddl_postgres*.sql ~/transitclock/db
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

### Generate Schemes
```
cd ~/transitclock/
sudo java -jar ./SchemaGenerator.jar -p org.transitime.db.structs -o /usr/local/transitclock/db

```

### Create Postgres Database and Tables with previously Schemes
```
sudo -u postgres psql
CREATE DATABASE rtp;
\q
sudo -u postgres psql -d rtp -f ./ddl_postgres_org_transitime_db_structs.sql
sudo -u postgres psql -d rtp -f ./ddl_postgres_org_transitime_db_webstructs.sql
```
### Import GTFS static data using processGTFSFile.jar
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
        <gtfsRealtimeFeedURI>http://realtime.prod.obahart.org:8088/vehicle-positions</gtfsRealtimeFeedURI>
	<url>http://realtime.prod.obahart.org:8088/vehicle-positions</url>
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
        <dbName>GOHART</dbName>
        <dbHost>localhosty:5432</dbHost>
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