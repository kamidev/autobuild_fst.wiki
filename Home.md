##Technical background##

FST is a web service for publishing legal documents and associated metadata in a reusable way. It was developed by Swedish Goverment agencies who wanted to publish important legal information as Open Data.

FST works as a complement to existing IT solutions. Agency users upload existing documents and enter metadata via a very simple web interface. The information is automatically transformed to a well-defined, highly structured format and can be published via a newsfeed. 

The technical specifications behind FST can be found here: http://dev.lagrummet.se/dokumentation/#specifikationer (text in Swedish). In particular, the rich information model ([begreppsmodellen för svenska rättsinformationspublikationer](http://dev.lagrummet.se/dokumentation/model.pdf)), [use of newsfeeds for publishing](http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf) and [principles of persistent URI creation](http://dev.lagrummet.se/dokumentation/system/uri-principer.pdf) are the technical foundation of FST. 

_Note that parts of the non-technical project documentation of [Rättsinformationsprojektet](http://dev.lagrummet.se/dokumentation) may be outdated._

FST is implemented using the web framework [Django](https://www.djangoproject.com/), a proven Open Source framework with a strong community and excellent documentation. We suggest working through [this tutorial](https://docs.djangoproject.com/en/1.10/intro/) to get a better idea of how the code works.

##FST development##

[[Install on development machine |Install on development machine]]

[[Server installation FST]]

##Deployment and customization##

[[Database administration]]

[[Configuration files]]