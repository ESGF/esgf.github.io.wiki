  * [ Info ](https://github.com/ESGF/esgf.github.io/wiki/Cmip5Status|Tests|InterfaceTests|MyProxyTests.md)
  * [ Attachments ](https://github.com/ESGF/esgf.github.io/wiki/Cmip5Status|Tests|InterfaceTests|MyProxyTests.md)
  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

#  MyProxy Automated Tests

Download the following java package:

  * [ http://www.mcs.anl.gov/~neillm/esg/myproxy-java-test-12-06-2010.tar.gz ](https://github.com/ESGF/esgf.github.io/wiki/|~neillm|esg|myproxy-java-test-12-06-2010.tar.gz.md)

Untar the package and edit the myproxytester.properties file to contain values
appropriate to the MyProxy server that you wish to test against. Default
values are provided, but for a useful test, you should modify the parameters
(at least the host/port/username/password fields).

#  Example test output

First I use the default parameters and run the test script:

    
    
    neillm@boiler:~/working/myproxy-java-test$ sh run-test.sh
    Initializing test framework ... DONE
    Running test with incorrect username ... PASSED
    Running test with non-existent username ... PASSED
    Running test with correct username, incorrect password ... PASSED
    Running test with correct username, null password ... PASSED
    Running test with correct username, empty password ... PASSED
    Running test with correct username, correct password ... PASSED
            Proxy subject name: /O=Grid/OU=GlobusTest2/OU=simpleCA-vm-125-66.ci.uchicago.edu/CN=https://esg.ucar.edu/myopenid/rootAdmin

Now, I edit the myproxytester.properties file to contain a different MyProxy
server, port and user information (where "PASSWORD" is the correct password
matching the user "testUser"):

    
    
    neillm@boiler:~/working/myproxy-java-test$ cat myproxytester.properties 
    MYPROXY_HOST=pcmdi3.llnl.gov
    MYPROXY_PORT=2119
    CORRECT_USERNAME=testUser
    CORRECT_PASSWORD=PASSWORD
    INCORRECT_USERNAME=testusername
    INCORRECT_PASSWORD=123456
    
    neillm@boiler:~/working/myproxy-java-test$ sh run-test.sh 
    Initializing test framework ... DONE
    Running test with incorrect username ... PASSED
    Running test with non-existent username ... PASSED
    Running test with correct username, incorrect password ... PASSED
    Running test with correct username, null password ... PASSED
    Running test with correct username, empty password ... PASSED
    Running test with correct username, correct password ... PASSED
            Proxy subject name: /O=Grid/OU=GlobusTest/OU=simpleCA-pcmdi3.llnl.gov/CN=https://pcmdi3.llnl.gov/esgcet/myopenid/testUser

ESGF_Wiki: Cmip5Status/Tests/InterfaceTests/MyProxyTests (last edited
