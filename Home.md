##Technical background##

FST is a web service for publishing legal documents and associated metadata in a reusable way. It was developed by Swedish Goverment agencies who wanted to publish important legal information as Open Data. 

FST was designed to complement to existing IT solutions. Agency users upload existing documents and enter metadata via a very simple web interface. The information is automatically transformed to a well-defined, highly structured format, ready for publication via newsfeeds.  

The technical specifications behind FST can be found here: http://dev.lagrummet.se/dokumentation/#specifikationer (text in Swedish). In particular, the rich information model ([begreppsmodellen för svenska rättsinformationspublikationer](http://dev.lagrummet.se/dokumentation/model.pdf)), [use of newsfeeds for publishing](http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf) and [principles of persistent URI creation](http://dev.lagrummet.se/dokumentation/system/uri-principer.pdf) are the technical foundation of FST. 

_Note! Parts of the non-technical project documentation of [Rättsinformationsprojektet](http://dev.lagrummet.se/dokumentation) may be outdated._

##FST development##

FST is implemented using the web framework [Django](https://www.djangoproject.com/), a proven Open Source framework with a strong community and excellent documentation. 

Working through [this tutorial](https://docs.djangoproject.com/en/1.10/intro/) will help you understand how the code works. In particular, pay attention to the parts about the [Django admin interface](https://docs.djangoproject.com/en/1.10/ref/contrib/admin/).

[[Install FST on development machine |Install on development machine]]

[[Server installation FST]]

##Deployment and customization##

[[Database administration]]

[[Configuration files]]