##Background##

FST use the [ATOM feed standard](https://tools.ietf.org/html/rfc4287) to publish information. 

This document describes the use of ATOM feeds to publish Swedish legal information as Open Data. (text in Swedish)

http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf

##Notes about the current implementation##

###Complete feeds###
FST currently only publishes **complete** ATOM feeds. Every time the feed is updated it reflects the current state of all documents in the dataset. 

Consumers/aggregators of the feed who need to keep track of deleted documents are responsible for comparing with previous versions of the feed.

###Conditional GET (support HTTP 304 when feed has not changed)###

Support for conditonal GET is an open issue but currently not implemented. Reading the feed will return HTTP 200 and the complete feed even if nothing has changed since last access.