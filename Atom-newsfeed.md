##Background##

FST publishes information using the [ATOM standard](https://tools.ietf.org/html/rfc4287) for newsfeeds. 

This document describes the use of ATOM feeds to publish Swedish legal information as Open Data. (text in Swedish):

http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf

##Notes about the current implementation##

###Complete feeds###
FST currently only publishes **complete** ATOM feeds. Every time the feed is updated it reflects the current state of all documents in the dataset. 

Consumers/aggregators of the feed who need to keep track of deleted documents are responsible for comparing with previous versions of the feed.

###Conditional GET is not supported###

Reading the feed multiple times returns the complete feed every time. 

A conditional GET is an HTTP GET request that may return an HTTP 304 response (instead of HTTP 200). An HTTP 304 response indicates that the resource has not been modified since the previous GET, and so the resource is not returned to the client in such a response. See RFC 7232 for details.

Support for conditonal GET is an open issue but it is currently not implemented. 


###W3C validation without errors but some known warnings###

FST should always produce valid feeds according to the [W3C validation service](https://validator.w3.org/feed/).  

![](http://imgur.com/lsTsuAF)



