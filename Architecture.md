# Tada !

![navitia's architecture](https://docs.google.com/drawings/d/197ZGh8VZ7n9d3IMTtLVP25fJ6gOnhujI8vp3izuBzO0/pub?w=1394&h=710)

# Overview
Navitia is made of 6 main modules:

* Kraken is the c++ core
* Jörmungandr is the python frontend
* Tÿr is the back-office boss
* Brokk, the postapp, is able to take and deliver all messages between all components
* Ed is the postgres database
* Sindri can persist real time perturbations in Ed

The second fiddles shown on the previous diagram, are:
* OSM2Ed which can fill Ed with some nodes and ways form OpenStreetMap database (take extracts from [openstreetmap extract form geofabrik](http://download.geofabrik.de/) for example)
* gtfs2Ed which is able to put public transport data into Ed 
* Perturbations' connectors whom job is to translate different kind of perturbations into navitia's model
* Ed2nav which has the right to feed Kraken with a specific file called "data.nav.lz4"
* nav2RT which is describe below...

# [Jörmungandr](http://en.wikipedia.org/wiki/Jormungandr)
Jörmungandr is the web service frontend. Spelling out request, it chooses the right worker (the right Kraken instance, but maybe another kind of worker in the future), requests it, waits for the answer and formats the good response.
Jörmungandr is multitenancy: its lonely instance handle every Kraken instances and the reddis data cache. 
It could soon thereby process journeys between distinct Kraken workers.

# Kraken
Kraken is the intelligent service :-). It plans journeys, find times, process isochron... One Kraken instance handle a specific region. Jormungandr can managed many Kraken, each one stands for a regions. 
So: Jormungandr can be load-balanced, Kraken can be load balanced, and Jormungandr can managed many distinct regional Kraken. Huh ?

# [Brokk](http://en.wikipedia.org/wiki/Brokk)
Brokk is a broker based on [RabbitMQ](http://en.wikipedia.org/wiki/Rabbitmq). It assumes most of the exchanges between navitia components. The only exception is the communication between Jormungandr and Kraken, which uses zmq for performance purpose.

There is only one shared exchange for every Kraken instances. The topic defines every targeted instances.

The default Exchange is called "navitia". Every application has to create the exchange before using it, using the following configuration:

    type : topic
    durable: True

Every sent message must be associated with a specific topic (routing_key):
* For real-time, the format is as follows: "realtime.contributor"
* For intra-instance communication, the format is as follow "instance_name.type.etc". For example, Tÿr send a reload message to Kraken with the following key: "instance_name.task.reload"

# [Sindri](http://en.wikipedia.org/wiki/Sindri_%28mythology%29)
Sindri persists real time events in Ed database. It only SQL-persists them, every Kraken instances are feeding straight by Brokk (well, actually not now, but in a few weeks :) )
Sindri receives real time events via Brokk.

Related connectors (like the next-to-come Chaos) have to transform specific formats into Navitia diagram model and to publish results on Brokk.

Every real-time provider is associated with a topic, formatted as "realtime.provider". Specific real-time connectors (as the upcoming ws Chaos) publish their event on the global RabbitMQ exchange ("navitia" by default) using their topic. All subscribers can then receive these events.

Failover is managed with a "delivery_mode=2" Sindri configuration. It will then persist messages from the exchange to Ed.

# Ed
ED is the main database, which stores 
* theorical, adaptative and real time public transport data
* geographical and geocoding data

To fill Ed, there are many connectors. Some could need small databases to work: in that case, those small databases does not stand in Ed. Ed is pure ;-)

The database engine is postgresql with postgis extension. The database model will come very soon (we're currently working on it...)

## gtfs2Ed
gtfs2ed feed Ed with [gtfs](https://developers.google.com/transit/gtfs/reference) file. Ed can store more specific object properties than gtfs: accessibility data, comments, on demand transport data, traffic policy... All of them are shown in Ed database model. If you need one of that kind of data which is not managed by gtfs, you will need to produce another connector, and to append it in Tyr.

## nav2RT
(whom real name should be nav2RT2nav, but...)
nav2RT reads real-time data in Ed, then reads planned data from the "data.nav.lz4" files and then write a new "data.nav.lz4" with some structuring perturbations (like a re-structured tramway route after a broken catenary). Every Kraken subscribing the concerned region will be fed by this new "data.nav.lz4"
