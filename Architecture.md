# Tada !

![navitia's architecture](https://docs.google.com/drawings/d/197ZGh8VZ7n9d3IMTtLVP25fJ6gOnhujI8vp3izuBzO0/pub?w=1394&h=710)

# Overview
Navitia is made of 6 main modules:

* Kraken is the c++ core
* Jörmungandr is the python frontend
* Tyr is the back-office boss
* Brokk, the postapp, is able to take and deliver all messages between all components
* Ed is the postgres database
* Sindri can persist real time perturbations in Ed

The second fiddles are:
* OSM2Ed which can fill Ed with some nodes and ways form OpenStreetMap database (take extracts from [http://download.geofabrik.de/](openstreetmap extract form geofabrik) for example)
* GTFS2Ed which is able to put public transport data into Ed 
* Perturbations' connectors whom job is to translate different kind of perturbations into navitia's model
* Ed2nav which has the right to feed Kraken with a specific file called "data.nav.lz4"
* nav2RT (whom real name should be nav2RT2nav, but...) who can take RT data in Ed, planned data from the "data.nav.lz4" files and feed Kraken with a new "data.nav.lz4" with some structuring perturbations (like a re-structured tramway route after a broken catenary)
