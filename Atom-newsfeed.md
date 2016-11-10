##Background##

FST publishes information using the [ATOM standard](https://tools.ietf.org/html/rfc4287) for newsfeeds. 

This document describes the use of ATOM feeds to publish Swedish legal information as Open Data. (text in Swedish):

http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf

##Notes about the current implementation##

###Complete feeds###
FST currently only publishes **complete** ATOM feeds. Every time the feed is updated it reflects the current state of all documents in the dataset. 

Consumers/aggregators of the feed who need to keep track of deleted documents are responsible for comparing with previous versions of the feed.

###Conditional GET (support HTTP 304 when feed has not changed)###

Support for conditonal GET is an open issue but currently not implemented. 

Reading the feed multiple times will return the complete feed, even if nothing has changed.

###W3C validation###

FST produces valid feeds according to the [W3C validation service](https://validator.w3.org/feed/): 

![](http://imgur.com/lsTsuAF)



