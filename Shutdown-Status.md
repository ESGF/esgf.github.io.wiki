###[Shutdown Instructions](https://github.com/ESGF/esgf.github.io/wiki/Shutdown-Instructions)

###Node Down?
If you are here because your normal node (pcmdi9) is down, any node below should have replicas of the data.

1. We are recommending [nasa-jpl](http://esg-datanode.jpl.nasa.gov)
2. Create an account (you must have a nasa-jpl account)
3. Once on the Search page be sure to click "Show All Replicas" 

###Node Status
Node | URL | Admin | Status 
--- | --- | --- | ---
ANL | [http://dev.esg.anl.gov][anl] | Eric Blau | up
BADC | [http://esgf-index1.ceda.ac.uk][badc] | Stephen Pascoe | up
BADC | [http://cmip-dn1.badc.rl.ac.uk][badc1] | Stephen Pascoe | up
BADC | [http://esgf-data1.ceda.ac.uk][badc2] | Stephen Pascoe | up
BCC | [][bcc] | Min Wei | 
BNU | [http://esg.bnu.edu.cn][bnu] | Qizhong Wu | up
CCCma | [http://dapp2p.cccma.ec.gc.ca][cccma]| John Scinocca |
CEA (IPSL) | [http://dods1.extra.cea.fr][cea] | Sebastien Denvil | up
CMCC| [http://adm07.cmcc.it/esgf-web-fe/][cmcc] | | up
CNRM | [http://esg.cnrm-game-meteo.fr][cnrm]| Eric Gerbier | up
DKRZ | [http://euclipse1.dkrz.de/esgf-web-fe/][dkrz] | Hans Ramthun | up
DKRZ (replica) | [http://albedo2.dkrz.de][dkrz1] | Stephan Kindermann | up
DKRZ (MPI)| [http://bmbf-ipcc-ar5.dkrz.de][dkrz2] | Stephan Kindermann | up
DKRZ (replica)| [http://cmip3.dkrz.de][dkrz3] | Stephan Kindermann | up
DKRZ CMIP5 | [http://esgf-data.dkrz.de/esgf-web-fe/][dkrz-cmip5] | Stephan Kindermann | up
DMI | [http://cordexesg.dmi.dk][dmi] | |
EC-EARTH | [][ec-earth]| Alastair McKinstry | 
FIO | [http://cmip5.fio.org.cn][fio]| Zhenya Song | up
GCESS | [][gcess]| Qizhong Wu | 
IPSL | [http://esgf-node.ipsl.fr/esgf-web-fe/][ipsl] | Sebastien Denvil | up
IPSL | [http://vesg.ipsl.fr][ipsl1] | Sebastien Denvil | up
IPSL | http://vesg.ipsl.polytechnique.fr | Sebastien Denvil | up
LASG-CESS | [][lasg-cess]| Kangjun Chen |
LASG-IAP | [][lasg-iap]| Kangjun Chen |
LIU | [http://esg-dn1.nsc.liu.se][liu] | |
LLNL | [http://pcmdi9.llnl.gov][llnl9] | Gavin Bell | up
LLNL | [http://pcmdi11.llnl.gov][llnl11] | Gavin Bell | up
MIROC | [][miroc]| Toshihiro Nemoto | 
NASA-GISS | [][nasa-giss]| Laura Carriere | down
NASA-GMAO-COLA | [][nasa-gmao-cola]| Laura Carriere | down
NASA-GSFC | [http://esgdata1.nccs.nasa.gov][nasa-gsfc]| Zed Pobre | down
NASA-JPL | [http://esg-datanode.jpl.nasa.gov][nasa-jpl]| Luca Cinquini | up
NCC | [][ncc]| Ingo Bethke | 
NCEP | [][ncep]| Laura Carriere | 
NCDC/NOMADS | [][ncdc/nomads]| | down
NCI | [http://esg2.nci.org.au/esgf-web-fe/][nci] | Ben Evans | up
NERSC | [http://sg01.nersc.gov/esgf-web-fe/][nersc] | | up
NIMR/KMA | [][nimr/kma]| Young Hwa Byun | 
NOAA-ESRL | [http://hydra.fsl.noaa.gov][noaa-esrl]| Luca Cinquini | down
NOAA-GFDL | [http://esgdata.gfdl.noaa.gov][noaa-gfdl]| Serguei Nikonov | down
NSF-DOE-NCAR | [][nsf-doe-ncar]| Shreyas Cholia | 
ORNL | [http:esg.ccs.ornl.gov/esgf-web-fe/][ornl] | John Harney | up
PIK | [http://esg.pik-potsdam.de][pik] | Matthias Büchner | up
SMHI-LIU-NSC | [http://esg-dn1.nsc.liu.se/esgf-web-fe/][smhi-liu-nsc] | Prashanth Dwarakanath | up
UIO | [http://noresg.norstore.uio.no][uio] | |
ASKBOT | [http://askbot.esgf.org/questions/][askbot] | Matthew Harris | up
SITE | [http://esgf.org][site] | Matthew Harris | up
WIKI | [https://github.com/ESGF/esgf.github.io/wiki][wiki] | Matthew Harris | up

###Questions ([question-forum][askbot])
question | answer
 --- | ---
Is rainbow.llnl.gov likely to be affected? The last time I checked, nodes could NOT successfully restart if rainbow was down as the federation trust certs are pulled from there. | Do this and you will be safe to restart your node at will `esg-node --set-auto-fetch-certs false`

[anl]:          http://dev.esg.anl.gov
[badc]:         http://esgf-index1.ceda.ac.uk
[badc1]:        http://cmip-dn1.badc.rl.ac.uk
[badc2]:        http://esgf-data1.ceda.ac.uk
[bcc]:          http://
[bnu]:          http://esg.bnu.edu.cn
[cccma]:        http://dapp2p.cccma.ec.gc.ca
[cea]:          http://dods1.extra.cea.fr
[cmcc]:         http://adm07.cmcc.it/esgf-web-fe/ 
[cnrm]:         http://esg.cnrm-game-meteo.fr
[dkrz]:         http://euclipse1.dkrz.de/esgf-web-fe/
[dkrz1]:        http://albedo2.dkrz.de 
[dkrz2]:        http://bmbf-ipcc-ar5.dkrz.de 
[dkrz3]:        http://cmip3.dkrz.de 
[dkrz-cmip5]:   http://esgf-data.dkrz.de/esgf-web-fe/
[dmi]:          http://cordexesg.dmi.dk
[ec-earth]:     http://
[fio]:          http://
[gcess]:        http://
[ipsl]:         http://esgf-node.ipsl.fr/esgf-web-fe/ 
[ipsl1]:        http://vesg.ipsl.fr
[lasg-cess]:    http://
[lasg-iap]:     http://
[liu]:          http://esg-dn1.nsc.liu.se  
[llnl9]:        http://pcmdi9.llnl.gov    
[llnl11]:       http://pcmdi11.llnl.gov
[miroc]:        http://
[mpi/dkrz]:     http://
[nasa-giss]:    http://
[nasa-gmao-cola]: http://
[nasa-gsfc]:    http://esgdata1.nccs.nasa.gov   
[nasa-jpl]:     http://esg-datanode.jpl.nasa.gov
[ncc]:          http://
[ncep]:         http://
[ncdc/nomads]:  http://
[nci]:          http://esg2.nci.org.au/esgf-web-fe/         
[nersc]:        http://sg01.nersc.gov/esgf-web-fe/      
[nimr/kma]:     http://
[noaa-esrl]:    http://hydra.fsl.noaa.gov
[noaa-gfdl]:    http://esgdata.gfdl.noaa.gov 
[nsf-doe-ncar]: http:// 
[ornl]:         http://esg.ccs.ornl.gov/esgf-web-fe/         
[pik]:          http://esg.pik-potsdam.de         
[smhi-liu-nsc]: http://esg-dn1.nsc.liu.se/esgf-web-fe/
[uio]:          http://noresg.norstore.uio.no  
[askbot]:       http://askbot.esgf.org/questions/       
[site]:         http://esgf.org        
[wiki]:         https://github.com/ESGF/esgf.github.io/wiki
