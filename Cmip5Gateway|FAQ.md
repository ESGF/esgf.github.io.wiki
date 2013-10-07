  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

Contents

  1. [ Gateway ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    1. [ Servlet does not start: Could not resolve placeholder 'x.y.z' ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    2. [ Servlet does not start: No bean named 'statefulQuerySynchController' ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    3. [ After trying to join a group the user is redirected to a non existing page (probably at a non existing server) ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    4. [ Logs show exception: User-specified log class 'org.apache.commons.logging.impl.Log4JLogger' cannot be found or is not useable. ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    5. [ How do I update the project name given you know the old project name? ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    6. [ How do I update the collection (dataset) given you know the UUID? ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    7. [ The search does not reflect the latest DB changes I've made ](https://github.com/ESGF/esgf.github.io/wiki/.md)

#  Gateway

##  Servlet does not start: Could not resolve placeholder 'x.y.z'

This variables are hold in ` webapps/esgcet/WEB-
INF/classes/eske/gateway.properties ` look there if x.y.z is defined, if not
then look for the missing property in ` esgcet/WEB-
INF/classes/eske/applications/gateway/esg_<type>/standard/gateway.properties `
(i.e. esg_<type> := esg_cet)

A typical here was: events.groupMembership.groupName which I left empty in the
property file.

##  Servlet does not start: No bean named 'statefulQuerySynchController'

Similar like the previous case, but here a variable points to an undefined
bean, the variable is deprecated or there is a new bean replacing this old
one. Check again in other properties as mentioned above.

##  After trying to join a group the user is redirected to a non existing page
(probably at a non existing server)

Check if the data in ` esgcet/Liquibase/install/staticdata/static-registry.sql
` corresponds to the installed Gateway. If not, the database should be updated
(probably only manually). Check the table ` metadata.gateway ` .

##  Logs show exception: User-specified log class
'org.apache.commons.logging.impl.Log4JLogger' cannot be found or is not
useable.

Delete the commons-logging library from tomcat endorsed dir

##  How do I update the project name given you know the old project name?

    
    
    UPDATE metadata.activity SET "name"='new-name' WHERE "name"='old-name';
    

##  How do I update the collection (dataset) given you know the UUID?

    
    
    UPDATE metadata.resource SET "name"='new-name' WHERE id='uuid'::uuid;
    

##  The search does not reflect the latest DB changes I've made

You have to manually trigger the 3store harvesting. Loging as root and go to
Admin->"Gateway Scheduled Tasks"->"Run tasks" and restart the job named _
RDFSynchronizationJobDetail _

