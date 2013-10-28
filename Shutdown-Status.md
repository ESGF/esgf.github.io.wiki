###[Shutdown Instructions](https://github.com/ESGF/esgf.github.io/wiki/Shutdown-Instructions)

###[Peer Node Status Chart](https://github.com/ESGF/esgf.github.io/wiki/Peer-Node-Status)

###Node Down?
If you are here because your normal node (e.g. pcmdi9) is down, any node below should have replicas of the data.

1. Owners of a non-pcmdi9 OpenID should be able to download any data that is replicated or served directly from another node.
2. Owners of a pcmdi9 OpenID will have to create a new account at another node and re-register for the group required to download the data.  We are recommending the [NASA JPL node](http://esg-datanode.jpl.nasa.gov) for US users.
3. When searching for data be sure to click "Show All Replicas".
4. If you have have previously generated a wget script you may need to create a new one before downloading.

###Questions ([question-forum](http://askbot.esgf.org/questions/))
question | answer
--- | ---
Is rainbow.llnl.gov likely to be affected? The last time I checked, nodes could NOT successfully restart if rainbow was down as the federation trust certs are pulled from there. | Do this and you will be safe to restart your node at will `esg-node --set-auto-fetch-certs false`