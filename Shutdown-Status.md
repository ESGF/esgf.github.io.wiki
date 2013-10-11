###[Shutdown Instructions](https://github.com/ESGF/esgf.github.io/wiki/Shutdown-Instructions)

###Node Down?
If you are here because your normal node (e.g. pcmdi9) is down, any node below should have replicas of the data.

1. Owners of a non-pcmdi9 OpenID should be able to download any data that is replicated or served directly from another node.
2. Owners of a pcmdi9 OpenID will have to create a new account at another node and re-register for the group required to download the data.  We are recommending the [NASA JPL node](http://esg-datanode.jpl.nasa.gov) for US users.
3. When searching for data be sure to click "Show All Replicas".
4. If you have have previously generated a wget script you may need to create a new one before downloading.

###Node Status
Node | URL | Admin | Status 
--- | --- | --- | ---
ANL | http://dev.esg.anl.gov| Eric Blau | up
BADC | http://esgf-index1.ceda.ac.uk| Stephen Pascoe | up
BADC | http://cmip-dn1.badc.rl.ac.uk| Stephen Pascoe | up
BADC | http://esgf-data1.ceda.ac.uk| Stephen Pascoe | up
BCC | | Min Wei | 
BNU | http://esg.bnu.edu.cn| Qizhong Wu | up
CCCma | http://dapp2p.cccma.ec.gc.ca | Mike Berkley | up
CEA (IPSL) | http://dods1.extra.cea.fr | Sebastien Denvil | up
CMCC| http://adm07.cmcc.it | | up
CNRM | http://esg.cnrm-game-meteo.fr| Eric Gerbier | up
DKRZ | http://euclipse1.dkrz.de | Hans Ramthun | up
DKRZ (replica) | http://albedo2.dkrz.de| Stephan Kindermann | up
DKRZ (MPI)| http://bmbf-ipcc-ar5.dkrz.de | Stephan Kindermann | up
DKRZ (replica)| http://cmip3.dkrz.de | Stephan Kindermann | up
DKRZ CMIP5 | http://esgf-data.dkrz.de | Stephan Kindermann | up
DMI | http://cordexesg.dmi.dk| |
EC-EARTH | | Alastair McKinstry | 
FIO | http://cmip5.fio.org.cn| Zhenya Song | up
GCESS | | Qizhong Wu | 
IPSL | http://esgf-node.ipsl.fr | Sebastien Denvil | up
IPSL | http://vesg.ipsl.fr| Sebastien Denvil | up
IPSL | http://vesg.ipsl.polytechnique.fr | Sebastien Denvil | up
LASG-CESS | | Kangjun Chen |
LASG-IAP | | Kangjun Chen |
LIU | http://esg-dn1.nsc.liu.se | |
LLNL | http://pcmdi9.llnl.gov| Gavin Bell | up
LLNL | http://pcmdi11.llnl.gov| Gavin Bell | up
MIROC | | Toshihiro Nemoto | 
NASA-GISS | | Laura Carriere | down
NASA-GMAO-COLA | | Laura Carriere | down
NASA-GSFC | http://esgdata1.nccs.nasa.gov| Zed Pobre | down
NASA-JPL | http://esg-datanode.jpl.nasa.gov| Luca Cinquini | up
NCC | | Ingo Bethke | 
NCEP | | Laura Carriere | 
NCDC/NOMADS | | | down
NCI | http://esg2.nci.org.au| Ben Evans | up
NERSC | http://sg01.nersc.gov | | up
NIMR/KMA | | Young Hwa Byun | 
NOAA-ESRL | http://hydra.fsl.noaa.gov | Luca Cinquini | down
NOAA-GFDL | http://esgdata.gfdl.noaa.gov| Serguei Nikonov | down
NSF-DOE-NCAR | | Shreyas Cholia | 
ORNL | http://esg.ccs.ornl.gov| John Harney | up
PIK | http://esg.pik-potsdam.de | Matthias Büchner | up
SMHI-LIU-NSC | http://esg-dn1.nsc.liu.se | Prashanth Dwarakanath | up
UIO | http://noresg.norstore.uio.no | |
ASKBOT | http://askbot.esgf.org/questions/ | Matthew Harris | up
SITE | http://esgf.org | Matthew Harris | up
WIKI | https://github.com/ESGF/esgf.github.io/wiki | Matthew Harris | up

###Questions ([question-forum](http://askbot.esgf.org/questions/))
question | answer
 --- | ---
Is rainbow.llnl.gov likely to be affected? The last time I checked, nodes could NOT successfully restart if rainbow was down as the federation trust certs are pulled from there. | Do this and you will be safe to restart your node at will `esg-node --set-auto-fetch-certs false`
