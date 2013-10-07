
#  ESGF Administrator Guide

The following instructions describe the process of installing, configuring and
testing an ESGF peer-to-peer Node. The following abbreviatiosn are used:

  * <HOSTNAME>: the fully qualified host name of the server where the ESGF Node is installed 

  * <WEBDIR>: the directory path where the ESGF Node web applications are installed (=/usr/local/tomcat/webapps) 

###  Installation

The complete installation guide is here: [
http://esgf.org/wiki/ESGFNode/InstallationProcedure ](https://github.com/ESGF/
esgf.github.io/wiki/ESGFNode|InstallationProcedure.md)  
And you can find more specific information on the node here: [
http://esgf.org/wiki/ESGF_Node
](https://github.com/ESGF/esgf.github.io/wiki/ESGF_Node.md)

There are some [ ports being used
](https://github.com/ESGF/esgf.github.io/wiki/ESGFNode|Ports.md) which will be
require to be open.

To install the full ESGF Node software stack, you must run the installation
script and specify the node type values of ** data ** , ** index ** , ** idp
** and ** compute ** .

In short, to run the ** release ** version of the installation script, you
will have to execute the following commands as root on the target ESGF Node
machine:

  * sudo -s 
  * cd /usr/local/bin 
  * wget [ http://rainbow.llnl.gov/dist/esgf-installer/esg-bootstrap ](https://github.com/ESGF/esgf.github.io/wiki/|dist|esgf-installer|esg-bootstrap.md)

  * chmod 755 esg-bootstrap 
  * esg-bootstrap 
  * chmod 755 esg-node 
  * esg-node --type data index idp compute --install 

If you wish to run the ** development ** version of the installation script,
do the following instead:

  * sudo -s 
  * cd /usr/local/bin 
  * wget [ http://rainbow.llnl.gov/dist/devel/esgf-installer/esg-bootstrap ](https://github.com/ESGF/esgf.github.io/wiki/|dist|devel|esgf-installer|esg-bootstrap.md)

  * chmod 755 esg-bootstrap 
  * esg-bootstrap --devel 
  * chmod 755 esg-node 
  * esg-node --devel --type data index idp compute --install 

(alternatively the type "all" can be used)

  * esg-node --devel --type all install (note: install may or may not have the "--" prefix) 

You can start and stop all the services at once with the following commands:

  * esg-node [--type index data idp compute] start 
  * esg-node stop 

For details, please read the [ ESGF installer page
](https://github.com/ESGF/esgf.github.io/wiki/|esgf-installer-site.md) . You
can also get more information via the script embedded help:

  * esg-node --help 

###  Testing

The local rootAdmin OpenID is ( [ https://<esgf-node>/esgf-
idp/openid/rootAdmin ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-
idp|openid|rootAdmin.md) ) and the password is the one given at installation
time, also present at /esg/config/.esgf_pass

After starting the ESGF node, you may want to verify that all services are up.
You can do so by using a web browser and accessing the following URLs (note
that if you have not installed the full ESGF stack, some of these services
will not be available):

  * ESGF Node Manager: [ http://<HOSTNAME>/esgf-node-manager/ ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-node-manager|.md) (this is simply a landing page for the ESGF Node Manager application, showing it is up) 

  * ESGF Node Registry: [ http://<HOSTNAME>/esgf-node-manager/registration.xml ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-node-manager|registration.xml.md) (this is the text output of the registry containing the critical information about this ESGF Node, and all other Nodes in the federation) 

  * TDS: [ http://<HOSTNAME>/thredds/ ](https://github.com/ESGF/esgf.github.io/wiki/|thredds|.md) (the top-level TDS catalog) 

  * ESGF Identity Provider: [ http://<HOSTNAME>/esgf-idp/ ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-idp|.md) (index page used to test the Identity Provider, it is not usually seen when a user connects from another client) 

  * ESGF Openid Relying Party: [ http://<HOSTNAME>/esg-orp/home.htm ](https://github.com/ESGF/esgf.github.io/wiki/|OpenidRelyingParty|home.htm.md) (main and only page of the ORP) 

  * ESGF Security Services (Attribute and Authorization): [ http://<HOSTNAME>/esgf-security/ ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-security|.md) (convenient page which used to test the Attribute and Authorization Services by issuing proper POST requests to the real web service endpoints) 

  * ESG Search Web Services: [ http://<HOSTNAME>/esg-search/search/ ](https://github.com/ESGF/esgf.github.io/wiki/|esg-search|ws|rest|search|.md) (root REST URL to query the ESGF search services directly) 

  * ESGF Web User Interface: [ http://<HOSTNAME>/esgf-web-fe/live ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-web-fe|live.md) (index page of the ESGF web front end application) 

  * Live Access Server: [ http://<HOSTNAME>/las/getUI.do ](https://github.com/ESGF/esgf.github.io/wiki/|las|getUI.do.md) (index page) 

  * Solr master server: [ http://<HOSTNAME>:8984/solr/ ](https://github.com/ESGF/esgf.github.io/wiki/|solr|.md) (index page only accessible from inside the firewall) 

  * Solr slave server: [ http://<HOSTNAME>:8983/solr/ ](https://github.com/ESGF/esgf.github.io/wiki/|solr|.md) (index page accessible from outside, it requires administrators to login) 

###  Configuration

After a standard ESGF Node installation, the following services should be
automatically configured:

  * ** Thredds Data Server ** . The TDS web deployment descriptor (<WEBDIR>/thredds/WEB-INF/web.xml) is configured to contact the local ESGF Security Services, specifically: 

    * The [ AuthenticationFilter ](https://github.com/ESGF/esgf.github.io/wiki/AuthenticationFilter.md) is configured to redirect to the local Openid Relying Party (ORP): openidRelyingPartyUrl= [ http://<HOSTNAME>/esg-orp/home.htm ](https://github.com/ESGF/esgf.github.io/wiki/|OpenidRelyingParty|home.htm.md)

    * The [ AuthorizationFilter ](https://github.com/ESGF/esgf.github.io/wiki/AuthorizationFilter.md) is configured to contact the local ESGF Authorization Service (AZS): authorizationServiceUrl= [ http://<HOSTNAME>/esg-orp/saml/soap/secure/authorizationService.htm ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-security|saml|soap|secure|authorizationService.htm.md)

  * ** Identity Provider ** . The ESGF IdP is by default configured to connect to the ESGF Node database. The connection parameters (database url, username and password) are contained in the file  /esg/config/esgf.properties  . 

    *         During installation the esg-node script presents you with a menu of known IDPs, you should select the IDP for your organization or enter your IDP ("admin-peer's") hostname and shortname.  After installation you may decide to change the host that runs the IDP service by using the;
        
        --set-idp-peer (or --set-admin-peer) flag
        
        Example:
          %> esg-node --set-idp-peer
        
        The IDP software stack (service, database, myproxy, security) are setup when installing with the --type idp setting.  A server with the IDP software stack installed is called an "admin peer" - hence the use of the nomenclature of the flag.

  * ** Attribute Service ** . The ESGF Attribute Service is responsible for reporting the user access control attributes for the attribute types it manages (and some basic user information). By default, it is configured to lookup user attributes in the ESGF Node database, and the connection parameters are specified in the file  /esg/config/esgf.properties  . 

  * ** [ Openid Relying Party ](https://github.com/ESGF/esgf.github.io/wiki/ESGF_Openid_Relying_Party.md) ** . The ESGF ORP (now _ esgf-orp _ previously at _ [ OpenRelyingParty ](https://github.com/ESGF/esgf.github.io/wiki/OpenRelyingParty.md) _ ) is used for redirecting the user while accessing via OpenID and is configured to use these files: ||/esg/config/esgf_idp.xml || _ white list _ of trusted identity providers that is automatically generated by the ESGF Node Manager || ||/esg/config/esgf_idp_static ||this file should contain all the gateways IdP, plus any other you really trust || 

  * ** Solr ** . Following the recommended guidelines, the master Solr running on port 8984 should only be accessible from inside your institution firewall, and the slave Solr running on port 8983 should be accessible from the outside. Access to the slave Solr web URLs is controlled by the file  /usr/local/esgf-solr-3.1.0-slave/etc/webdefault.xml  , which by default is configured to allow access to the _ /admin/ _ URLs only to users with the _ admin _ role, and to allow nobody access to _ /update/ _ URLs. The default credentials that are set up (in the file  realm.properties  in the same directory) are those of the node installer (username and password) set in the beginning of the installation script. 

Additionally, the following manual configuration is currently necessary (these
steps will not be required any longer as ESGF evolves):

  * ** Policy Service ** . The ESGF Policy Service determines the access control policies on local datasets. It is currently configured via XML files. This is done by associating URL regular expressions to the required access control attributes, where each attribute has a type and a value. Note that if a dataset URL matches more than one access control policy, the logical -OR- of the policies will be used in formulating an authorization decision. 

    * Example: all datasets matching _ /cmip5/ _ require the access control attribute _ CMIP5 Research _ with value _ user _ for reading, and value _ publisher _ for writing: 

      * <policy resource=".*\/cmip5\/.*" attribute_type="CMIP5 Research" attribute_value="user" action="Read"/>

      * <policy resource=".*\/cmip5\/.*" attribute_type="CMIP5 Research" attribute_value="publisher" action="Write"/>

    * Example: all dataset matching _ /esg_dataroot/ _ are freely accessible for reading by all users without any authorization (the special attribute type _ ANY _ is used for this purpose - the attribute value doesn't matter). At this time, this is the default configuration for an ESGF Node when it is installed. 

      * <policy resource=".*\/esg_dataroot\/.*" attribute_type="ANY" attribute_value="" action="Read"/>

/esg/config/esgf_policies_common.xml

common access control statements - for example, for access to the dashboard

/esg/config/esgf_policies_local.xml

your local policy files, specific to your data

For more information on configuring the Policy Service please see [ ESGF
Access Control
](https://github.com/ESGF/esgf.github.io/wiki/ESGF_Access_Control.md) .

  * ** Registry Service ** . The ESGF Registry Service maps a given attribute type to the URL of the Attribute Service that manages that attribute. 

    * Example: the attribute type "CMIP5 Research" is managed by the PCMDI Attribute Service: 
      * <attribute type="CMIP5 Research" service=" [ https://esgf-node1.llnl.gov/esgf-security/saml/soap/secure/attributeService.htm"/> ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-security|saml|soap|secure|attributeService.htm"|>.md)

    * Example: the attribute type "MY OWN" is managed by the local Attribute Service just installed: 
      * <attribute type="MY OWN" service=" [ https://<HOSTNAME>/esgf-security/saml/soap/secure/attributeService.htm"/> ](https://github.com/ESGF/esgf.github.io/wiki/|esgf-security|saml|soap|secure|attributeService.htm"|>.md)

/esg/config/esgf_ats.xml

XML file automatically produced by the ESGF Node Manager

/esg/config/esgf_ats_static.xml

used for attribute service endpoints that should always be there. None is
really required, but having CMIP5 Research/Commercial is a good idea, in case
there is something bad happening with the dynamically generated file

###  The ESGF Shell

Once your installation is complete you can administer the system using the
esgf shell by running ** esgf-sh ** . The shell provides you with the ability
to perform administrative and other tasks important to the maintenance of the
node. To list the commands you may tab complete at the prompt or enter "?". To
get the usage for each command type in the command with the "--help" argument.
More details on the shell will be posted to the esgf.org website ( - coming
soon)

###  The ESGF Web Front End Configuration

There are a variety of configuration options for the web front end.

  * ** Home Page ** . 

The ESGF web front index page end is by default configured to present the _
ORNL _ look and feel. To change the logo and the content of the front page,
copy the file  <WEBDIR>/esgf-web-fe/WEB-INF/classes/messages.properties  to
$ESGF_HOME/config, then edit that file substituting the approriate values with
with your institution specific name, message, and logo file (which must be
located under  images/  ).

  * ** Globus Online ** . 

The admin has an option to disable. Note: the default behavior is

