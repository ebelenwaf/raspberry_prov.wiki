#Exploring Provenance-aware applications in Embedded systems.
 
This Project explores the applications of provenance on memory constrained embedded systems. It contains code for collecting provenance capture on a Raspberry Pi using [barectf](https://github.com/efficios/barectf). It also contains code for the conversion of barectf to Prov-DM and the storage of Prov-DM into [Neo4j] (https://neo4j.com/download/) graph database.

##May 2016: Unsuccessful installation of barectf application run on TM4C board.

Leornardo and I tried to collect barectf trace using a sample blinker application. We tried to have a light blinker application run on the TI TM4C board but this attempt proved unsuccessful. We installed the necessary drivers and included the barectf (barectf.h, barectf.c, etc) libraries. A detailed instruction on how to run this sample application is listed [here](https://bitbucket.org/hu_temp/tm4c_barectf) . 
P.S: My attempt is not over, I shall try this again sometime in the future *feeling hopeful* :/

## December 2016: Installed barectf on raspberry Pi 3:

I was able to successfully get barectf installed and running on the raspberry Pi 3. I ran the examples on the development wiki and it worked like a charm. I proceeded to modify the code on the example to suit our need.  I was able to create a sample application using the temperature and humidity sensor that generates readings. I created an event containing fields temperature, humidity, device_info, sensor_info. Instructions on how to acheive this installation and running sample application can be viewed [here](https://github.com/efficios/barectf/wiki/Event-object)


## Generating barectf events

Barectf contains tools to help generate events. barectf.c contains functions for each event generated in which can be included in the application in which trace data is collected. Barectf.c also contains functions to initialize barectf context, open and close packets. The event function begins with a prefix barectf_ and contains parameters for


events are specified in the YAML configuration file.The barectf YAML configuration file is the only input the barectf command-line tool needs in order to generate the corresponding CTF metadata and C files.  It is run using the following commands:  
  
    barectf config.yaml


Events define the data format in which traces are collected in. Barectf allows primitive data format such as strings, arrays, struct, int, uint and bits. More details on how to generate and specify events are listed in [here](https://github.com/efficios/barectf/wiki/Event-object)



