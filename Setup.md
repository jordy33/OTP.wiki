### Setup

```
mkdir otp
cd otp
wget https://repo1.maven.org/maven2/org/opentripplanner/otp/1.3.0/otp-1.3.0-shaded.jar
wget http://transitfeeds.com/p/mexico-city-federal-district-government/70/latest/download -O trimet.gtfs.zip
wget http://download.geofabrik.de/north-america/mexico-190217.osm.pbf
sudo apt install osmctools
osmconvert mexico-190217.osm.pbf -b=-99.7931,19.1039,-98.5806,20.0366 --complete-ways -o=mexico.pbf
sudo apt update
sudo apt install openjdk-11-jre-headless
java -version
java -Xmx1G -jar otp-1.3.0-shaded.jar --build /home/wsgi/otp --inMemory
```