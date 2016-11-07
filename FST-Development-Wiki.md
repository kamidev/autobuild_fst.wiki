##Technical background##

FST was developed by Swedish Goverment agencies to make their most important legal information available as Open Data. It is a web service for publishing legal documents and associated metadata in a more reusable way.

FST works as a complement to existing IT solutions. Agency users upload existing documents and enter metadata via a very simple web interface. This information is automatically transformed to a more structured format and a newsfeed is created. 

The technical specifications behind FST can be found here: http://dev.lagrummet.se/dokumentation/#specifikationer (text in Swedish). In particular, the rich information model ([begreppsmodellen för svenska rättsinformationspublikationer](http://dev.lagrummet.se/dokumentation/model.pdf)), [use of newsfeeds for publishing](http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf) and [principles of persistent URI creation](http://dev.lagrummet.se/dokumentation/system/uri-principer.pdf) are the technical foundation of FST. 

_Note that parts of the non-technical project documentation of [Rättsinformationsprojektet](http://dev.lagrummet.se/dokumentation) may be outdated._

##Getting started with FST##

[[Install on development machine |Install on development machine]]

[[Install on Linux server |Server installation FST]]

FST was developed using [Django](https://www.djangoproject.com/), a proven web framework with excellent documentation and tutorials. Running through [this tutorial](https://docs.djangoproject.com/en/1.10/#index-first-steps) will give you a good idea of how the functionality of FST was implemented. 