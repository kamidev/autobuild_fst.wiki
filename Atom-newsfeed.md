###Background###

FST use the [ATOM feed standard](https://tools.ietf.org/html/rfc4287) to publish information. 

This document describes the use of ATOM feeds to publish Swedish legal information as Open Data. (text in Swedish)

http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf

###Notes about the current implementation###

FST currently only publishes **complete** ATOM feeds. 

Every time the feed is updated it reflects the current state of all documents in the dataset. Consumers/aggregators can only keep track of deleted documents by comparing with previous versions of the feed.