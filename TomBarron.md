
#  TomBarron

Email: ` <tbarron&#160;AT&#160;SPAMFREE&#160;ornl&#160;DOT&#160;gov> `

#  Troubleshooting Notes

###  ISSUE: '''esg-node start''' hangs at "Fetching federation truststore"

  * This can happen if the machine that serves the federation truststore is not available. To avoid fetching the federation truststore at node startup, set "node.auto.fetch.certs" to false in /esg/config/esgf.properties. 
  * Per Gavin, another way to update esgf.properties is 
    * %> esg-node --set-auto-fetch-certs [off|false|on|true]   

* * *

[ CategoryHomepage
](https://github.com/ESGF/esgf.github.io/wiki/CategoryHomepage.md)

