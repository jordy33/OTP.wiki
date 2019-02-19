### Setup

```
cd /home/wsgi
sudo apt update
wget https://repo1.maven.org/maven2/org/opentripplanner/otp/1.3.0/otp-1.3.0-shaded.jar
mkdir otp
cd otp
wget http://transitfeeds.com/p/mexico-city-federal-district-government/70/latest/download -O trimet.gtfs.zip
wget http://download.geofabrik.de/north-america/mexico-190217.osm.pbf
sudo apt install osmctools
osmconvert mexico-190217.osm.pbf -b=-99.7931,19.1039,-98.5806,20.0366 --complete-ways -o=mexico.pbf
mv mexico.pbf otp
cd ..
sudo sudo apt-get install openjdk-8-jre
java -version
java -Xmx2G -jar otp-1.3.0-shaded.jar --build /home/wsgi/otp --inMemory
```