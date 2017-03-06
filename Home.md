#Exploring Provenance-aware applications in memory constrained Embedded systems.
 
This Project explores the applications of provenance on memory constrained embedded systems.It contains code for collecting provenance capture on a Raspberry Pi using barectf. It also contains code for the conversion of barectf to ProvDM and the storage of ProvDM into Neo4j graph database.

##summer 2016: Was unsuccessful in installing having barectf application run on TM4C board.

Leornardo and I tried to collect barectf trace using a sample blinker application. We tried to have a light blinker application run on the TM4C board but this attempt proved unsuccesfull. We installed the necessary drivers and included the barectf libraries. A detailed instruction on how to run this sample application is listed below. P.S: My attempt is not over, I shall try this again sometime in the future *feeling hopeful* :/

## December 2016: Installed barectf on raspberry Pi:

I was able to successfully get barectf installed and running on the raspberry Pi 3. I ran the examples on the development wiki and it worked like a charm. I proceeded to modify the code on the example to suit our need.  I was able to create a sample application using the temperature and humidity sensor that generates readings. I created an event containing fields temperature, humidity, device_info, sensor_info. 


