
| Wiki Reorganisation |
|:-------------------:|
| This page has been classified for reorganisation.  It has been given the category **DEPR**. |
| This page will be removed by May 1st 2014 unless we receive a specific request to keep it.  The content will be archived for recovery if necessary. |


##  Replication with Globus Online

If you have used the Replication client to emit an output file for use with
Globus Online, this document covers what to do with the file from there.

The basic steps to using Globus Online are:

1. Visit [ http://www.globusonline.org ](http://www.globusonline.org) and create an account, or sign-on using your existing account ( [https://www.globusonline.org/signon/signon](https://www.globusonline.org/signon/signon) ). When you have an account, you must first add your SSH key using the online interface. Once that is configured, you are granted access to the CLI (command line interface).

2. Activate the endpoints by specifying your ESG MyProxy server. You can do it using the CLI interface like this:    
    
        ssh -t USER@cli.globusonline.org endpoint-activate -m ESGF-MyProxyServer -U MyProxyUserName

3. Use the CLI to initiate the transfer. An example session might looks like this:
    
    
        # Assuming the emitted replication client output file is called "replication-output",
        # start the transfer using the CLI like this.
    
        cat replication-output | ssh USER@cli.globusonline.org transfer -d 360

4. You can then check the status of your transfers using the CLI using a command of this form:    
    
        ssh USER@cli.globusonline.org status

5. Or you can monitor your transfers on the web using the Globus Online monitoring page. To see this, first logon, and then visit:

[https://www.globusonline.org/xfer/manageTasks](https://www.globusonline.org/xfer/manageTasks)

###  References:

[https://github.com/ESGF/esgf.github.io/wiki/ESGFNode|Replication](https://github.com/ESGF/esgf.github.io/wiki/Cmip5DataNode|Replication)

[http://www.globusonline.org](http://www.globusonline.org)
