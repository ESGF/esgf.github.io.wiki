  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

#  Security Task Matrix

##  Authentication

** Type **

** Requirement **

** Status **

** Timeline **

** Notes **

** Gateway **

Implementation

OpenID whitelisting at Gateways

?

To restrict valid OpenIDs to those trusted within the federation either the
OpenID URL or the IdP's SSL certificate distinguishing name should be pattern
matched by against a whitelist. Whitelisting should occur on all security
services, including Attribute Service and Authorisation Service.

Implementation

Gateway produces wget scripts that send SSL client credentials

?

Deployment

Consistent CA trust roots across the federation

The principle of successfully updating trustroots is established. The
procedure is not automated or documented.

We need an automated way of distributing a consistent set of trust roots
across the federation and this should be updated regularly. [ MyProxy
](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md) can apparently do
this ( [ MyProxy ](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md)
provisioning). Although in a Gateway section, this also needs to work on
nodes.

Deployment

[ MyProxy ](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md) Java [
WebStart ](https://github.com/ESGF/esgf.github.io/wiki/WebStart.md)
application linked from Gateways

?

Milestone

Functioning cross-federation OpenID authentication at Gateways

Some recent bug-fixes to the Gateway code have yet to propergate to PCMDI.

** Node **

Implementation

OpenID whitelisting implemented in [ OpenidRelyingParty
](https://github.com/ESGF/esgf.github.io/wiki/OpenidRelyingParty.md) .war

Not implemented?

Implementation

OpenID Attribute Exchange working in ORP.war to allow Node Manager to
associate downloads with email addresses

?

Deployment

[ OpenidRelyingParty
](https://github.com/ESGF/esgf.github.io/wiki/OpenidRelyingParty.md) .war
deployed on all nodes

successfully deployed on a test server at BADC and demonstrated OpenID and SSL
client authenticated TDS requests.

Deployment

[ MyProxy ](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md) servers
deployed at all [ IdPs ](https://github.com/ESGF/esgf.github.io/wiki/IdPs.md)
listening on port 7512

PCMDI [ MyProxy ](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md)
still listening on non-standard port. NCAR [ MyProxy
](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md) status unknown. BADC
[ MyProxy ](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md) listening
on standard port.

PCMDI's myproxy server is still listening on 2119. esg.prototype.ucar.edu
doesn't appear to be running. If users will have to open up their firewalls to
a certain port it should be the standard one

Milestone

Functioning OpenID authentication at deployed nodes

NO

Milestone

Functioning SSL client authentication at deployed nodes

NO

##  Authorization

** Type **

** Requirement **

** Status **

** Timeline **

** Notes **

** Gateway **

Implementation

Gateway Attribute Service implemented

?

Implementation

Gateway Authorisation Service implemented

?

Implementation

Gateway Authorisation Services can pull attributes from an external Attribute
Service

?

Deployment

Attribute Service deployed at PCMDI

?

At least 1 attribute service is required to serve CMIP5 access roles. This
will be at PCMDI.

Deployment

Authorisation Service deployed at all Gateways

NO

Milestone

Functioning cross-federation authorisation at Gateways

NO

** Node **

Implementation

Node can delegate authorisation decisions to an external Authorisation Service

?

All nodes will need to either delegate to the publishing Gateway's
Authorisation Service or an independent Authorisation Service

Deployment

Authorisation filter deployed at all nodes

NO

Milestone

Functioning cross-federation authorisation at nodes

NO

