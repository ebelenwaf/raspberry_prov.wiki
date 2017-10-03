# Exploring Provenance-aware applications on Embedded systems.
 
This Project explores the applications of provenance on memory constrained embedded systems. It contains code for collecting provenance capture on a Raspberry Pi using [barectf](https://github.com/efficios/barectf). It also contains code for the conversion of barectf to Prov-DM and the storage of Prov-DM into [Neo4j] (https://neo4j.com/download/) graph database.

#### Contributors

* **Ebelechukwu Nwafor** (Lead)

* **[Dr. Gedare Bloom](http://www.cs.cea.howard.edu/user/45)**

* **Andre Campbell**

* **David Hill**

## May 2016: Unsuccessful installation of barectf application on TM4C board.

Leornardo and I tried to collect barectf trace using a sample blinker application. We tried to have a light blinker application run on the TI TM4C board but this attempt proved unsuccessful. We installed the necessary drivers and included the barectf (barectf.h, barectf.c, etc) libraries. A detailed instruction on how to run this sample application is listed [here](https://bitbucket.org/hu_temp/tm4c_barectf) . 
P.S: I am still not completely sure why this was unsuccessful. My attempt is not over, I shall try this again sometime in the future *feeling hopeful* 

## December 2016: Installed barectf on raspberry Pi 3:

I was able to successfully get barectf installed and running on the raspberry Pi 3 (YAY!). I ran the linux-fs-simple example on the development [wiki](https://github.com/efficios/barectf/tree/master/doc/examples/linux-fs-simple) and it worked like a charm! I proceeded to modifying the code on the linux-fs-simple to suit our need. The code produces ctf trace which is stored in the folder ctf. This folder contains stream and metadata file.  I was able to create a sample application using the temperature and humidity sensor that generates ctf output. I created an event containing fields temperature, humidity, device_info, sensor_info by configuring the config.yaml file located in the folder. After this, i ran the `barectf config.yaml` command in the terminal. This command generates the barectf.c and barectf.h. with this program contains functions for `barectf_sensor_readings()` events which I included in the sample application. Full detail of Instructions on how to achieve this installation and running sample application can be viewed [here](https://github.com/ebelenwaf/raspberry_prov/blob/master/README.md)


## Generating barectf events

Barectf contains tools to help generate events. `barectf.c` contains functions for each event generated in which can be included in the application in which trace data is collected. `barectf.c` also contains functions to initialize barectf context, open and close packets. The event function begins with a prefix `barectf_` and contains parameters for


events are specified in the YAML configuration file.The barectf YAML configuration file is the only input the barectf command-line tool needs in order to generate the corresponding CTF metadata and C files.  It is run using the following commands:  
  
    barectf config.yaml


Events define the data format in which traces are collected in. Barectf allows primitive data format such as strings, arrays, struct, int, uint and bits. More details on how to generate and specify events are listed in [here](https://github.com/efficios/barectf/wiki/Event-object)


## March 2017 : CTF to PROV-DM Conversion and Neo4j
We are still in the process of creating code that converts ctf trace readings to PROV-DM. I have outlined how this mapping will look like on paper but we still need to successfully implement it programatically. Using provneo4j library we can store provenance data in a graph database. Below are some of the steps in installing neo4j

* run `pip install provneo4j-api`. This install the required module in the python path.

* We can now import the library in our code using `from provneo4j.api import Api` and use the code `api = Api(username="your_neo4j_username", password="your_password")` to connect to the neo4j database. More information can be found on the documentation at http://provneo4j.readthedocs.io/en/latest/

We also had difficulty importing prov and babeltrace module in the same program. This was as a result of babeltrace only works for python library >=3 and prov works for 2.7 and since we had both running on our system whenever i issued a command to install prov module using `pip install prov`, it automatically installs to the defauly version (2.7). This can be overwritten by using the command `python3.5 -m pip install prov`


## March 2017 Successfully converted CTF to PROV-DM 


## October 2017 Made changes to the sample application and CTF to Provenance converter.

changed the application used from `temp.c` to `sample_c.c`. The DHT_22 sensor reads temperature and humidity fine without using wiringPi libraries. Modified CTF to Provenance Converter to allow each activity to be represented by various events. The previous code collapsed the activities to one due to the dictionary data structure used.


