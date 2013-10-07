
##  Configuring Globus Online on your ESGF Portal (for Administrators)

If you are an ESGF Node Administrator and you would like to configure your
node for use with Globus Online, the below documentation is for you.

_ NOTE: your data must already be accessible by way of one (or more) GridFTP
servers in order to be transferrable using the ESGF Portal Globus Online
integration. For more information about preparing your data, please read the
documentation on _ [ Data Publishing
](https://github.com/ESGF/esgf.github.io/wiki/ESGF_Data_Publishing.md) .

There are a few prerequisites to enabling the Globus Online transfer method
within the ESGF portal.

1) You must install mkproxy on the portal node:

In order to properly delegate the user's credential to Globus Online to
activate the source endpoint, the ESGF portal needs mkproxy to be installed in
/usr/local/bin/mkproxy. Here's an install script that downloads it, builds it,
then installs and erases the working dir. Run this as root for proper install
access:

[ http://www.mcs.anl.gov/~neillm/esg/install_mkproxy.sh ](https://github.com/E
SGF/esgf.github.io/wiki/|~neillm|esg|install_mkproxy.sh.md)

An example of how this can be installed in 2 steps is shown below:

    
    
    [root@sempai bin]# wget http://www.mcs.anl.gov/~neillm/esg/install_mkproxy.sh
    --2012-11-08 10:37:38--  http://www.mcs.anl.gov/~neillm/esg/install_mkproxy.sh
    Resolving www.mcs.anl.gov... 140.221.6.95
    Connecting to www.mcs.anl.gov|140.221.6.95|:80... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: 378 [text/x-sh]
    Saving to: `install_mkproxy.sh'
    
    100%[=======================================================================================================================================================================>] 378         --.-K/s   in 0s
    
    2012-11-08 10:37:39 (40.1 MB/s) - `install_mkproxy.sh' saved [378/378]
    
    [root@sempai ~]# sh install_mkproxy.sh
    --2012-11-08 10:38:01--  http://www.mcs.anl.gov/~neillm/esg/mkproxy-10-15-2012.tar.gz
    Resolving www.mcs.anl.gov... 140.221.6.95
    Connecting to www.mcs.anl.gov|140.221.6.95|:80... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: 7876 (7.7K) [application/x-gzip]
    Saving to: `mkproxy-10-15-2012.tar.gz'
    
    100%[=======================================================================================================================================================================>] 7,876       --.-K/s   in 0.02s
    
    2012-11-08 10:38:02 (461 KB/s) - `mkproxy-10-15-2012.tar.gz' saved [7876/7876]
    
    gcc -o mkproxy mkproxy.c -lcrypto
    [root@sempai ~]#

2) You must create a Globus Online account for your portal node:

In order for oAuth to work correctly such that the user does not have to link
their ESG credential with their Globus Online account, the portal must have
its own account.

  * [ https://www.globusonline.org/SignUp ](https://github.com/ESGF/esgf.github.io/wiki/|SignUp.md)

3) You must create the /esg/config/globusonline.properties file to configure
the portal to use the Globus Online account and password you created above. It
should be readable by the tomcat user (but not by everyone) and contain the
following:

    
    
    GOesgfPortalID=username
    GOesgfPortalPassword=password

4) You must create the /esg/config/searchconfig.properties file to enable the
Globus Online functionality in the portal. It must contain:

    
    
    enableGlobusOnline=true

