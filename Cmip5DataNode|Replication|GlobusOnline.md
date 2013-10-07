  * [ Attachments ](https://github.com/ESGF/esgf.github.io/wiki/Cmip5DataNode|Replication|GlobusOnline.md)
  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

##  Replication with Globus Online

If you have used the Replication client to emit an output file for use with
Globus Online, this document covers what to do with the file from there.

The basic steps to using Globus Online are:

1\. Visit [ http://www.globusonline.org
](https://github.com/ESGF/esgf.github.io/wiki/.md) and create an account, or
sign-on using your existing account ( [
https://www.globusonline.org/signon/signon
](https://github.com/ESGF/esgf.github.io/wiki/|signon|signon.md) ). When you
have an account, you must first add your SSH key using the online interface.
Once that is configured, you are granted access to the CLI (command line
interface).

2\. Activate the endpoints by specifying your ESG [ MyProxy
](https://github.com/ESGF/esgf.github.io/wiki/MyProxy.md) server. You can do
it using the CLI interface like this:

    
    
    ssh -t USER@cli.globusonline.org endpoint-activate -m ESGF-MyProxyServer -U MyProxyUserName

3\. Use the CLI to initiate the transfer. An example session might looks like
this:

    
    
    # Assuming the emitted replication client output file is called "replication-output",
    # start the transfer using the CLI like this.
    
    cat replication-output | ssh USER@cli.globusonline.org transfer -d 360

4a. You can then check the status of your transfers using the CLI using a
command of this form:

    
    
    ssh USER@cli.globusonline.org status

4b. Or you can monitor your transfers on the web using the Globus Online
monitoring page. To see this, first logon, and then visit:

[ https://www.globusonline.org/xfer/manageTasks
](https://github.com/ESGF/esgf.github.io/wiki/|xfer|manageTasks.md)

###  References:

[ http://esgf.org/wiki/Cmip5DataNode/Replication
](https://github.com/ESGF/esgf.github.io/wiki/Cmip5DataNode|Replication.md)

[ http://www.globusonline.org
](https://github.com/ESGF/esgf.github.io/wiki/.md)

ESGF_Wiki: Cmip5DataNode/Replication/GlobusOnline (last edited 2011-02-01
