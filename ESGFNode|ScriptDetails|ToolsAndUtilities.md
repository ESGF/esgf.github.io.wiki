  * [ Attachments ](https://github.com/ESGF/esgf.github.io/wiki/ESGFNode|ScriptDetails|ToolsAndUtilities.md)
  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

#  ScriptDetails: Tools and Utilties

The goal of of this section is to install prerequisites for other ESGF
components

Curl

     Required to download distribution tarballs and ESGF subsystem install scripts 
Git

     The CDAT component must be downloaded from it's Git repository 
Java

     Required to run the Tomcat servlet container in which is installed THREDDS Data Server and other ESGF components. E.g. esg-node-manager and the OpenID Relying Party 
Ant

     Used to build some Globus utility code (for "data" and "idp" configuration types) and LAS web service (for "compute" configuration type) 

The setup function of each package detects whether an installation exists and
if necessary installs it from either the project's download site (e.g. curl is
downloaded from [ http://curl.haxx.se/download/
](https://github.com/ESGF/esgf.github.io/wiki/|download|.md) ) or from the [
esgf distribution site ](https://github.com/ESGF/esgf.github.io/wiki/|dist.md)
. They are installed into ` /usr/local/$PACKAGE ` . You can see the full list
of tools and libraries used in the ESGF P2P Node application stack on the [
release page ](https://github.com/ESGF/esgf.github.io/wiki/|releases|.md) .

The script contains configuration variables for the version of each package so
that it will install only that version.

##  BASH Functions

  * setup_curl 
  * setup_git 
  * setup_ant 
  * setup_java 

##  Questions asked of user

No prompting should occur during this installation step.  (unless this action
is taken upon subsequent execution of the install script using the ** \--force
** flag)

