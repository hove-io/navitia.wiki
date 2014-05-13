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

The second fiddles shown on the previous diagram, are:
* OSM2Ed which can fill Ed with some nodes and ways form OpenStreetMap database (take extracts from [http://download.geofabrik.de/](openstreetmap extract form geofabrik) for example)
* gtfs2Ed which is able to put public transport data into Ed 
* Perturbations' connectors whom job is to translate different kind of perturbations into navitia's model
* Ed2nav which has the right to feed Kraken with a specific file called "data.nav.lz4"
* nav2RT wich is describe below...

# jormungandr
_Jormungandr est le web service il interprète les demandes, effectue les appels à kraken afin de constituer la réponse puis se charge de la mettre en forme en fonction de l’interface demandé_

_Contrairement aux autres applications Jormungandr est partagé entre toutes les instances Navitia, ce qui lui permettra à terme de calculer des itinéraires sur plusieurs régions._

#Tyr

# Sindri
_Sindri est un service dont le rôle est d’enregistrer dans ED les événements temps réels. A terme ces événements alimenterons directement kraken, et ne seront enregistré dans ED que pour la reprise sur incident_

_Sindri reçoit les événements via le broker AMQP sous forme de message ProtocolBuffer._

_Les types d’évènements gérer sont les suivants:_
_* message AT_

# Brokk
_Aussi connu sous le nom de broker, nous utilisons RabbitMQ pour assurer ce rôle. La majorité des échanges entre les composants doivent passer par lui, seul la communication entre Jormungandr et Kraken utilise zmq, principalement pour des raisons de performance._

_Il ne devrait y avoir qu’un seul exchange partagé par toutes les instances, c’est le topic qui détermine les instances ciblés. Par défaut le topic utilisé s’appelle “navitia”. Chaque application doit créer l’exchange avant de l’utiliser, sa configuration est la suivante:_

    _type : topic_
    _durable: True_

_Chaque message envoyé doit être associé a un topic(routing_key) précis, pour le temps réel le format est le suivant: “realtime.contributor”. Pour les communication intra-instance le format est le suivant: “instance_name.type.etc”, typiquement l’ordre de rechargement envoyé par pyed à kraken est associé à la clé suivante: “instance_name.task.reload”_

# Ed
ED is the main database, which store 
* theorical, adaptative and real time public transport data
* geographical and geocoding data

To fill Ed, there are many connectors. Some could need small databases to work: in that case, those small databases does not stand in Ed. Ed is pure ;-)

The database engine is postgresql with postgis extension. The database model will come very soon (we're currently working on it...)

## gtfs2Ed
gtfs2ed feed Ed with [gtfs](https://developers.google.com/transit/gtfs/reference) file. Ed can store more specific object properties than gtfs: accessibility data, comments, on demand transport data, traffic policy... All of them are shown in Ed database model. If you need one of that kind of data which is not managed by gtfs, you will need to produce another connector, and to append it in Tyr.

## nav2RT
(whom real name should be nav2RT2nav, but...) who can take RT data in Ed, planned data from the "data.nav.lz4" files and feed Kraken with a new "data.nav.lz4" with some structuring perturbations (like a re-structured tramway route after a broken catenary)
_Les connecteurs ont pour tache d’interpréter les différents format existant et de publier sur AMQP les événements associés_

_Chaque Contributeur temps réel se voit associé un topic, sous la forme : realtime.contributeur Le connecteur publie les événements sur l’exchange AMQP global (par défaut navitia) avec ce topic, ce qui permet à toutes les instances intéressé de pouvoir recevoir ces flux._

_Les éléments insérés dans l’exchange doivent etre persistant ce qui se réalise en fixant la propriété delivry_mode à 2. Ceci permettra à Sindri de gérer la reprise sur incident_