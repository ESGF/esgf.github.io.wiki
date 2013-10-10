Node | URL | Admin | Status 
--- | --- | --- | ---
ANL | dev.esg.anl.gov | | up
BADC | esgf-index1.ceda.ac.uk | Stephen Pascoe | up
BCC | | Min Wei | 
BNU | esg.bnu.edu.cn/esgf-web-fe | Qizhong Wu | up
CCCma | dapp2p.cccma.ec.gc.ca | John Scinocca |
CMCC| adm07.cmcc.it/esgf-web-fe | | up
CNRM | | Eric Gerbier | 
DKRZ | euclipse1.dkrz.de/esgf-web-fe | Stephan Kindermann | up
DKRZ CMIP5 | esgf-data.dkrz.de/esgf-web-fe | | up
EC-EARTH | | Alastair McKinstry | 
FIO | | Zhenya Song | 
GCESS | | Qizhong Wu | 
IPSL | esgf-node.ipsl.fr/esgf-web-fe | Sebastien Denvil | up
LASG-CESS | | Kangjun Chen |
LASG-IAP | | Kangjun Chen |
LLNL | pcmdi9.llnl.gov | Gavin Bell | up
MIROC | | Toshihiro Nemoto | 
MPI/DKRZ | | Stephan Kidermann | 
NASA-GISS | | Laura Carriere | down
NASA-GMAO-COLA | | Laura Carriere | down
NASA-GSFC | | Zed Pobre | down
NASA-JPL | | Luca Cinquini | up
NCC | | Ingo Bethke | 
NCEP | | Laura Carriere | 
NCDC/NOMADS | | | down
NCI | esg2.nci.org.au/esgf-web-fe | Ben Evans | up
NERSC | esg01.nersc.gov/esgf-web-fe | | up
NIMR/KMA | | Young Hwa Byun | 
NOAA-ESRL | | Luca Cinquini | down
NOAA-GFDL | | Serguei Nikonov | down
NSC-LIU | | Prashanth Dwarakanath | 
NSF-DOE-NCAR | | Shreyas Cholia | 
NSF-DOE-NCAR | | Gary Strand |
ORNL | esg.ccs.ornl.gov/esgf-web-fe | John Harney | up
PIK | esg.pik-potsdam.de | Matthias Büchner | up
SMHI-LIU-NSC | esg-dn1.nsc.liu.se/esgf-web-fe | | up
ASKBOT | ask.esgf.org | mattben | up
SITE | esgf.org | mattben | up
WIKI | github.com/ESGF/esgf.github.io/wiki | mattben | up

##Shutdown Issues

question | anwser
 --- | ---
Is rainbow.llnl.gov likely to be affected? The last time I checked, nodes could NOT successfully restart if rainbow was down as the federation trust certs are pulled from there. | Do this and you will be safe to restart your node at will `esg-node --set-auto-fetch-certs false`