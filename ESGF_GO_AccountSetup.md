
Contents

  1. [ Setup Globus Online Account For Use With ESGF ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    1. [ Watch Account Setup On YouTube ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    2. [ Detailed Description of Account Setup ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      1. [ Connecting Globus Online and ESG Identities ](https://github.com/ESGF/esgf.github.io/wiki/.md)

##  Setup Globus Online Account For Use With ESGF

###  Watch Account Setup On YouTube

A quick (optional) video is provided for your reference that covers all of the
detailed descriptive steps outlined below.

[ http://youtu.be/1ZgKF_zLsvE
](https://github.com/ESGF/esgf.github.io/wiki/|1ZgKF_zLsvE.md)

_ NOTE: This video is a little outdated now, but is provided as a reference.
The instructions on this page below are now much easier than the steps shown
in the video. _

###  Detailed Description of Account Setup

Prior to using Globus Online from ESG Gateway, a Globus Online account must be
set up and linked with your ESG account. This is a one time setup that only
needs to be completed once.

  1. [ Sign up for a Globus Online account ](https://github.com/ESGF/esgf.github.io/wiki/|signup.md) if you do not have an account already. 

  2. [ Sign in ](https://github.com/ESGF/esgf.github.io/wiki/|signin.md) to Globus Online (using your Globus Online username and password) 

  3. Click the "My Profile" option from the page or from the drop down menu in the top bar. 
  4. Select "Manage Identities" from the menu options on the left. 
  5. The next step walks you through determining what your ESG public key is (which is needed to link your Globus Online account to your ESG identity). It is broken up into several smaller steps to help simplify it. 

####  Connecting Globus Online and ESG Identities

  * Open a terminal/command line session, but keep the Globus Online website loaded in another window. 
  * Download and Launch [ MyProxyLogon ](https://github.com/ESGF/esgf.github.io/wiki/MyProxyLogon.md) in order to retrieve a credential as follows: 
    
    
    wget http://www.mcs.anl.gov/~neillm/esg/esg-myproxy-logon.sh
    
    # NOTE: If wget is not available, please try using curl (such as on OS X):
    curl -O http://www.mcs.anl.gov/~neillm/esg/esg-myproxy-logon.sh
    
    sh esg-myproxy-logon.sh <My-ESG-OpenID-Here>

  * Provide your P2P node password when prompted 
  * Now we need to inspect the retrieved credential to find your Public Key. At the command line still, type the following 
    
    
    cat ~/.esg/credentials.pem
    
    -----BEGIN CERTIFICATE-----
    ... DATA ...
    -----END CERTIFICATE-------
    ---BEGIN RSA PRIVATE KEY-----
    ... DATA ...
    -----END RSA PRIVATE KEY-----

  * In particular, we're ONLY interested in the first section starting with "BEGIN CERTIFICATE" and ending with "END CERTIFICATE". Copy that entire block (including the "END CERTIFICATE" line). Be careful NOT to copy any of the section start with the "BEGIN RSA PRIVATE KEY" line. 
  * Now, switch back to the Globus Online website and Select "Add X.509 Certificate" near the middle of the screen. 

![http://www.mcs.anl.gov/~neillm/esg/go-esg-
ss3.jpg](http://esgf.org/media/images/wiki/go-esg-ss3.jpg)

  * Type any name you'd like to refer to this key, and paste the copied certificate into the section asking for it. 

Congratulations, the Globus Online account is now set up for transfer via the
ESG Gateway!

